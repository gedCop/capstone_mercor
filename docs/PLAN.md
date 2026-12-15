# Org-wide Renovate (gekowdaniels/capstone_mercor)

## Problem
Manage dependency updates across ~400 repos without per-repo Dependabot config. This repo hosts a scheduled, self-hosted Renovate GitHub Action with a global baseline config; repos may add their own overrides.

## Decisions
- Auth: GitHub App (org-installed; secrets `RENOVATE_APP_ID`, `RENOVATE_APP_PRIVATE_KEY`; token via actions/create-github-app-token).
- Discovery: dedicated job queries org custom property (`renovate=enabled`, default `disabled`) -> opt-in per repo; output feeds matrix of a per-repo job with a per-repo scoped app token.
- Onboarding: off (`onboarding: false`, `requireConfig: optional`); baseline applies silently. Repo-level `renovate.json` / `.github/renovate.json` is honored for overrides.
- Schedule: weekly cron + `workflow_dispatch`.
- Ecosystems: java/maven/gradle, npm, ruby/bundler (gem), pip, docker, github-actions, terraform, go modules, nuget.
- Automerge: minor/patch and devDependencies only, when CI passes (`platformAutomerge`). Majors never automerge.
- Manual run input `repository` (single repo) + `allow_major` toggle to raise major-update PRs only on demand; otherwise majors are disabled in scheduled runs.

## Rate limiting
**Correction:** the rate limit belongs to the *installation* (App x org), not to each token. Minting one token per repo (scoped via `repositories:`) does NOT give each repo its own quota; all tokens from the same installation share one pool: 5,000 req/hr baseline, +50/hr per repo beyond 20 (max 12,500); 15,000/hr on GitHub Enterprise Cloud orgs. Per-repo tokens still help for least-privilege (a token can only touch that repo) and expire in 1 hour, but not for quota. Secondary limits (concurrent requests, ~80 content-creating requests/min) also apply across the installation.
Implications / mitigations:
- Budget: ~400 repos x (repo scan + PR/branch ops) can exceed 5k-12.5k/hr -> do not run all concurrently. `max-parallel` low (e.g. 5-10) and weekly runs spread over hours.
- To get genuinely separate quotas, would need multiple app installations/apps or a different org split; not planned (optional later, e.g. 2 apps sharding the repos).
- Renovate config: `prHourlyLimit`/`prConcurrentLimit`, grouped updates, `fetchChangeLogs: pr` to cut calls; Renovate backs off on secondary limits (Retry-After).
- Use separate `GITHUB_COM_TOKEN` for changelog/release-notes lookups (its own PAT quota, not the installation's).
- Actions cache for Renovate datasource cache to reduce lookups.
- Discovery: one paginated `properties/values` call (100/page) - negligible; uses the same installation pool.
- Between shards/batches: sequential, with a rate-limit check step (`gh api rate_limit`) that sleeps until reset if remaining is below a threshold before starting the next repo.
- `fail-fast: false`; failed/limited repos listed in job summary for manual re-dispatch; log remaining quota per job.

## Failure isolation (one repo failing must NOT affect the others)
- `fail-fast: false`; each repo is an independent matrix job with its own token, so a failure/timeout/rate-limit in one repo never cancels or blocks siblings.
- Per-job `timeout-minutes` and `continue-on-error` on the Renovate step, recording per-repo result (success/failed) as an artifact/output.
- Final `report` job (`if: always()`, `needs: renovate`) writes a summary table of failed repos and can open/update a tracking issue in this repo; list is reusable for manual re-dispatch (`repository` input).
- A bad repo-level `renovate.json` only fails that repo's run (config errors are reported there, not globally).
- Discover failure for one repo (e.g., property lookup) skips just that repo.
(Assumed you meant "should NOT affect the run"; tell me if you wanted the overall run marked red when any repo fails - default: overall run stays green, failures surfaced in summary/issue.)

## GitHub App pool (to multiply rate-limit quota)
Yes - rate limits are per installation, so N apps = N independent quotas (~N x 5-12.5k/hr; 400 repos with 4 apps ≈ 100 repos per pool member).
- Create N identical GitHub Apps (e.g. `renovate-pool-1..N`), same permissions, each installed on the org (All repositories). Secrets: `RENOVATE_APP_ID_1..N`, `RENOVATE_APP_PRIVATE_KEY_1..N` (or one JSON secret `RENOVATE_APP_POOL`). Pool size configurable via repo variable `RENOVATE_APP_POOL_SIZE`.
- `discover` assigns each repo an `app` index and puts it in the matrix (`{repo, app}`); the token step picks `secrets[format('RENOVATE_APP_ID_{0}', matrix.app)]`.
- Assignment must be STABLE per repo (hash of repo name mod N, not round-robin), so the same bot identity always owns a repo's Renovate branches/PRs; otherwise a different app would see another bot's PRs as foreign and recreate/close them. Changing pool size reshuffles repos - treat as a migration (set `gitAuthor`/`username` consistently, or rebalance with `hashmod` only when growing and accept one-time PR churn).
- Optional balancing: weight by repo size via a static override map `app-assignments.json` for heavy repos.
- Per-app PR author names differ (`renovate-pool-N[bot]`); set the same `gitAuthor` and `branchPrefix` across apps; automerge/`ignoreTests` unaffected. Add all pool bots to branch-protection bypass/CODEOWNERS ignore lists if needed.
- Secondary limits are per-installation too, so `max-parallel` can be raised proportionally; each pool member still throttled (e.g. 5 concurrent per app via matrix grouping / separate jobs per app: matrix `app` dimension x batches).
- Start with pool size 1 (works unchanged) and scale up after pilot metrics.

## Dependabot interop
- Renovate does not read `dependabot.yml`; it ingests Dependabot *alerts* (security) instead: baseline sets `vulnerabilityAlerts` (`enabled: true`, labels `security`, no schedule/limits so they bypass weekly window and PR limits, `prCreation: immediate`, `automerge` per policy). GitHub vulnerability alerts are fetched via GraphQL -> needs app permission **Dependabot alerts: read** (Security events) and Dependabot alerts enabled on the repo (org-wide enable). Optionally also `osvVulnerabilityAlerts: true` for repos without alerts enabled.
- Existing open Dependabot version-update PRs: Renovate leaves them alone; in discover, optionally detect `.github/dependabot.yml` and (a) log repos with both for cleanup, (b) emit a `dependabot_overlap` warning in the report job so repos can disable Dependabot version updates and avoid duplicate PRs. Dependabot security updates can stay on - Renovate dedupes by branch/package where possible, or set `ignoreDeps` per repo.
- Dependabot-requested manual updates ("@dependabot recreate"/security alerts) are covered by Renovate's alert path above; no command compatibility.

## Lockfile updates
- Baseline: `lockFileMaintenance: { enabled: true, schedule: ["before 6am on monday"], automerge: true }` (grouped, one PR/repo); `rangeStrategy: "auto"` + `update-lockfile` where supported so in-range bumps only touch lockfiles (npm/yarn/pnpm, bundler/Gemfile.lock, poetry/pipenv/pip-compile, cargo-like go.sum, nuget `packages.lock.json`, terraform `.terraform.lock.hcl` via `terraform` manager, gradle lockfiles, maven n/a).
- Transitive-only fixes for vulnerability alerts: `transitiveRemediation: true`.
- Runner needs the tooling to regenerate lockfiles: use `ghcr.io/renovatebot/renovate` full image (or `binarySource: "install"` with containerbase) in the action (`renovate-image`), `allowScripts: false`, `postUpdateOptions: ["npmDedupe", "gomodTidy", "gomodUpdateImportPaths"]`, `ignoreScripts`. Longer jobs -> raise `timeout-minutes`, cache tool installs.
- Registries/private feeds: `hostRules` from secrets (e.g. NuGet/Maven/npm) if present - ask at implementation.

## Workflow design (two jobs) - REVISED
**Job 1 `discover`**: app token (org-wide, owner-scoped) -> list org repos with custom property `renovate=enabled` (`GET /orgs/{org}/properties/values` paginated, filter, skip archived) -> output `matrix` JSON (`{"repo":[...]}`). If dispatch input `repository` is set, matrix = that single repo (validated against enabled list).
**Job 2 `renovate`**: `needs: discover`, `strategy.matrix` from `fromJSON(needs.discover.outputs.matrix)`, `fail-fast: false`, `max-parallel` capped. Per matrix item: `actions/create-github-app-token` with `repositories: <repo>` (token scoped to that single repo) -> `renovatebot/github-action` with `RENOVATE_REPOSITORIES=<org>/<repo>`, no autodiscover.
- Skip job 2 if matrix empty.
- GitHub matrix cap is 256 jobs/run; with ~400 repos discover must chunk (e.g. output shards; `shard` input / second run) - plan: discover splits into batches <=256 and the workflow processes via a reusable workflow called per batch, or a `shard` index input. Decide at implementation (default: two matrix jobs `renovate-a`/`renovate-b` via reusable workflow).

## Deliverables
1. `.github/workflows/renovate.yml` - weekly cron, dispatch inputs (`repository`, `allow_major`, `dry_run`, `log_level`), concurrency group, discover + matrix jobs, actions pinned by SHA.
2. `config.js` (global self-hosted config) - platform github, NO autodiscover (repo supplied per matrix job), onboarding off, `requireConfig: optional`, reads major toggle/dry-run from env.
3. `scripts/discover.js` (or inline github-script) - property-based discovery + matrix builder.
3. `default.json` / `renovate-baseline.json` (shared preset extended by repos, `local>gekowdaniels/capstone_mercor:default`) - baseline: `config:recommended`, grouping, minor/patch automerge, majors disabled unless env flag, schedule, PR limits (`prConcurrentLimit`, `prHourlyLimit`), `vulnerabilityAlerts`, labels, `dependencyDashboard` off by default.
4. `README.md` - architecture, GitHub App setup (permissions: contents, PRs, issues, workflows, metadata RW; org custom property read), creating the custom property, opt-in steps, repo override example, manual major-upgrade runbook, rollout plan.
5. `.github/workflows/validate.yml` - `renovate-config-validator` on PRs to this repo.
6. (Optional) `renovate.json` for this repo to self-update action pins.

## Rollout
Pilot on 3-5 repos (set property enabled) -> dry-run (`LOG_LEVEL=debug`, `dryRun=full`) -> enable gradually -> tune rate limits.

## Notes / risks
- Weekly runs across 400 repos may exceed one 6h job; opt-in naturally limits scope. Consider matrix sharding if needed.
- Org custom property must be created beforehand (admin task).
- Automerge needs branch protection with required status checks, else it merges untested.
- Terraform/nuget/gradle need no extra tooling for Renovate's own lookups, but lockfile maintenance for some ecosystems may require the full `renovate` image.

## Todos
- workflow, global config, baseline preset, validate workflow, README, pilot checklist

## Validation against docs (Renovate, GitHub Actions, GitHub App tokens)

### Verified and plan corrected
- Rate limits are per installation: 5,000/hr baseline; +50/repo over 20 and +50/user over 20 (cap 12,500); 15,000/hr on GitHub Enterprise Cloud orgs. Pool of apps = independent quotas (confirmed). Secondary limits (docs): max 100 concurrent requests, 900 pts/min per REST endpoint, and ~80 content-creating requests/min and ~500/hr. Opening PRs and pushing branches counts as content creation -> 400 repos x several PRs can hit the 500/hr cap, so throttling matters even with a pool.
- Matrix limit: 256 jobs per workflow run (Actions limits doc). Workarounds: reusable workflows invoked per batch (each call has its own 256-job matrix) - plan keeps batching.
- `actions/create-github-app-token` current major is v3; input is `client-id` (not `app-id`; store as repo variable), `private-key` secret; `owner` + `repositories` scope the token; `permission-*` can only narrow to permissions the installation already has; token expires in 1 hour (Renovate docs say the same) -> per-repo jobs must finish < 1h, or token must be re-minted. Output `app-slug` usable for bot identity.
- Renovate GitHub App permissions (Renovate docs) - plan UPDATED to match exactly: Repository: Administration read, Checks rw, Commit statuses rw, Contents rw, Dependabot alerts read, Issues rw, Merge queues rw, Metadata read, Pull requests rw, Workflows rw. Organization: Members read. (Earlier plan listed fewer.) Custom properties read is additionally needed by the discover job only (see below).
- Renovate: installation token is scoped to a single org; repos supplied via `RENOVATE_REPOSITORIES` as `org/repo`; `username`/`gitAuthor` optional (autodetected), but must be set explicitly if autodetect fails with app tokens.
- Renovate reads config from the default branch only, in a fixed file-location order (renovate.json, .github/renovate.json, .renovaterc, ...). Repo overrides work via those files.
- Dependabot alerts: Renovate does require the `Dependabot alerts: read` permission and alerts enabled on the repo (docs confirm).
- Package registry credentials from the platform token (`RENOVATE_X_GITHUB_HOST_RULES`) is EXPERIMENTAL and reported broken with app tokens -> do not rely on it; use explicit `hostRules`/secrets.

### Judgement calls (docs not read/not conclusive) - to verify during implementation
1. Org custom-property read endpoint: assumed `GET /orgs/{org}/properties/values` with a `repository_query`-style filter and org permission "Custom properties: read" works with an installation token. The docs I retrieved covered a different (external/org-level) properties API; exact path, pagination, filtering and permission name unverified. Fallback: list org repos and call `GET /repos/{o}/{r}/properties/values` (1 call per repo = ~400 calls, still fine).
2. Whether the secondary limits (100 concurrent, 80 content/min) are scoped per installation, per app, or per IP is not documented; I assumed per installation. So "scale max-parallel with pool size" is a guess; keep it conservative and tune from pilot.
3. Stable-hash app assignment: assumed Renovate treats branches/PRs by another bot as foreign (and may not update them). Not confirmed in docs; may be the same `renovate/` branch prefix with different author. Pilot test needed; may be OK to simply keep stable mapping anyway.
4. `secrets[format('RENOVATE_APP_PRIVATE_KEY_{0}', matrix.app)]` dynamic secret lookup in a matrix job: believed to work, not verified. Alternative: one JSON secret + `fromJSON`, or one reusable workflow per app.
5. `vulnerabilityAlerts` details: that it pulls GitHub Dependabot alerts via the app token, bypasses schedule/limits, plus option names `osvVulnerabilityAlerts` and `transitiveRemediation` - option names recalled, not re-read in docs (page truncated). Must check config-validator output.
6. Lockfile behaviour: `lockFileMaintenance`, `rangeStrategy`/`update-lockfile`, `postUpdateOptions` per ecosystem (npm, bundler, pip/poetry, go, nuget, gradle, terraform) - recalled, not verified per ecosystem; maven has no lockfile. Tooling choice (full image vs `binarySource: install`) and renovatebot/github-action input names (`renovate-image`, `configurationFile`) not verified.
7. Renovate dedupe vs existing Dependabot PRs unknown; assumption is no dedupe, so I only warn about overlap.
8. `GITHUB_COM_TOKEN` and `fetchChangeLogs: pr` effects on API usage: recalled, not verified. `GITHUB_COM_TOKEN` is only meaningful for GitHub Enterprise Server; on github.com the platform token is already used, so this item is probably unnecessary - REMOVE unless GHES.
9. Org plan unknown (GitHub Enterprise Cloud vs Team): determines 5k/12.5k vs 15k per installation and how big a pool is needed. Needs your confirmation. Also unknown: max number of GitHub Apps per org, whether org policy allows private apps, and whether runners are GitHub-hosted (time limits, Docker availability) or self-hosted.
10. Weekly run duration for ~400 repos with lockfile maintenance across 9 ecosystems under one workflow run (6h job max/35-day run max, matrix concurrency by plan, e.g. 20 for Free, 40 Pro, 60 Team, 500 Enterprise standard runners) not estimated; pilot metrics decide pool size and batch size.
11. Automerge: relies on branch protection + required checks; `platformAutomerge` requires "Allow auto-merge" enabled per repo - not verified how many repos have it.

## Single PR per repo + stale PR/branch cleanup (user decisions)
Decisions: (a) literally ONE Renovate PR/branch per repo per run; (b) before each run, close and delete ALL open Renovate PRs/branches for that repo (even healthy ones).

### Cleanup step (per-repo matrix job, BEFORE Renovate runs)
- Runs with that repo's app token. Identify Renovate-owned PRs by head-branch prefix + author: set a dedicated `branchPrefix` (e.g. `renovate-bot/`) so cleanup never touches human branches; also require PR author = the app's bot login (`<app-slug>[bot]`).
- For each open PR with that prefix: close it with an explanatory comment, then delete the head branch (`DELETE /repos/{o}/{r}/git/refs/heads/{branch}`; deleting the branch also auto-closes the PR). Also delete orphan branches with the prefix that have no PR (leftovers from failed runs). Include previous-run PRs from other pool apps (matters if the pool size changes) by matching the prefix + any pool bot login.
- Auto-merge enabled on a PR is dropped when closed. A PR already in a merge queue / mid-merge: skip if `merge_queue`/auto-merge currently queued (judgement: avoid racing a merge) - or accept; decide at implementation.
- Dry-run mode (`dry_run` input) lists what would be closed/deleted without acting.
- Cleanup failure for a repo -> that repo's job fails and skips Renovate (so we never end up with old + new PRs), other repos unaffected.

### Single PR/branch per repo
- Baseline preset: one group for all non-major updates: `packageRules: [{ matchUpdateTypes: ["minor","patch","pin","digest","lockFileMaintenance"], groupName: "all dependencies", groupSlug: "all" }]`; `separateMajorMinor`/majors disabled in scheduled runs (`major: { enabled: false }` unless `allow_major` env flag; manual single-repo majors run uses a second group `all-major` => still one PR for that manual run, branch `.../all-major`).
- `prConcurrentLimit: 1`, `branchConcurrentLimit: 1`, `prHourlyLimit: 1` as a hard backstop; `lockFileMaintenance` folded into the same group (not its own PR); vulnerability alert PRs: by default also folded into the single PR (security updates are not a separate PR) - tradeoff: a failing unrelated update in the group delays the security fix. Decision needed? Default = folded, since user wants one PR.
- Caveat: one grouped PR for all ecosystems means a single failing bump fails the whole PR, and automerge only fires if everything is green. Mitigation option: `packageRules` group per ecosystem (violates "one PR") - not default.
- Repo-level overrides must not raise concurrency/groups; document that and (optionally) validate in discover step by reading repo renovate config.

### Why cleanup-first works with Renovate (docs-checked)
- Renovate treats branch name + PR title as a cache key; if the same key exists and the PR was closed unmerged, it IGNORES it ("You ignored X by closing Renovate's PR"). So closing PRs normally means they would NOT come back for the same versions.
- Fix: set `recreateWhen: "always"` (docs: "Immortal" PRs are recreated if closed unmerged; `never` keeps them closed) so closed/deleted branches get recreated fresh on the next run. Without this, cleanup would permanently suppress an update until a newer version appears.
- Renovate itself already prunes: `pruneStaleBranches` (default true) deletes branches for updates no longer needed; it flags *modified* branches as "abandoned" and never touches them again - our cleanup removes those too, which Renovate won't.
- Judgement calls: `recreateWhen` exact semantics when the branch was deleted AND PR closed in the same run (should create new PR from scratch - verify in pilot); grouped PR title is stable (e.g. "Update dependencies") so branch+title key is the same every run, which is exactly what `recreateWhen: always` needs. Verify `branchPrefix` change on existing repos orphans old `renovate/` branches (one-time migration cleanup of old prefix).
- Because every run ends with exactly one fresh PR, failed/unmerged PRs from last week are replaced rather than accumulating; a PR that failed CI last week is simply recreated with newest versions (it may fail again - visible via report job; repeated failures per repo tracked in the summary/tracking issue).
- Trade-off to note in README: closing healthy-but-unmerged PRs weekly resets review state/comments, approvals and automerge progress; human commits on Renovate branches are lost (we only act on the Renovate prefix; if a human pushed to the branch, optionally skip deleting - detect non-bot commits and leave a comment instead; default: skip + warn, since deleting developer work is destructive).
- Grace timing: cleanup should run immediately before Renovate within the same job; if Renovate then fails, the repo is left with no PR until the next run (accepted; reported).
