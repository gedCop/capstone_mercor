# Org-wide Renovate: end-to-end process

Repo: `gedCop/capstone_mercor`. Org: `gedCop`. Status: **design only, no implementation yet.**
See `PLAN.md` for the detailed design notes and `OPEN-QUESTIONS.md` for everything unverified.

## 1. Goal
One DevOps team manages dependency updates for ~400 repos without per-repo Dependabot config.
A scheduled GitHub Actions workflow in this repo runs self-hosted Renovate with a global baseline.
Repos may add their own `renovate.json` for extra rules.

## 2. Decisions made
| Topic | Decision |
|---|---|
| Auth | GitHub App(s), installation tokens, one token per repo job |
| Opt-in | Org custom property (default `disabled`); repo sets `enabled` |
| Onboarding PRs | Off; baseline applies silently, repo config optional |
| Schedule | Weekly cron + manual `workflow_dispatch` |
| Ecosystems | java, maven, npm, ruby/gem, pip, docker, github-actions, terraform, go, nuget |
| Automerge | Minor/patch and dev dependencies, only when CI passes |
| Majors | Never in scheduled runs; only via manual run on a single named repo |
| PRs per repo | Exactly one Renovate PR/branch per repo per run |
| Stale PRs | Before each run, close and delete ALL open Renovate PRs/branches for the repo |
| Failures | One repo failing must not affect any other repo |
| Dependabot | Ingest Dependabot security alerts; update lockfiles too |

## 3. Workflow flow
1. **Trigger**: weekly cron, or manual dispatch with inputs `repository` (single repo), `allow_major`, `dry_run`.
2. **Job `discover`**: list org repos whose custom property is `enabled` (skip archived). Assign each repo an App from the pool by stable hash. Emit matrix JSON, batched to stay under the 256-jobs-per-matrix limit. A manual `repository` input narrows the matrix to that repo.
3. **Job `renovate`** (matrix, `fail-fast: false`, capped `max-parallel`, per-job timeout):
   1. Mint an installation token from the repo's assigned App, scoped to that one repo (`actions/create-github-app-token`).
   2. **Cleanup**: close and delete all open PRs/branches with the Renovate branch prefix (and orphan branches). Skip and warn if a human pushed commits. Dry-run only lists actions. If cleanup fails, skip Renovate for this repo.
   3. Run Renovate (`RENOVATE_REPOSITORIES=gedCop/<repo>`, no autodiscover) with the global `config.js` and baseline preset.
4. **Job `report`** (`if: always()`): summary table of succeeded/failed repos, overlap with Dependabot config, optional tracking issue. Failed repos can be re-run via manual dispatch.

## 4. Single PR per repo
- Baseline preset groups all non-major updates, lockfile maintenance and security updates into one group.
- `prConcurrentLimit`, `branchConcurrentLimit`, `prHourlyLimit` all 1.
- `recreateWhen: "always"` so PRs closed by cleanup are recreated (Renovate otherwise ignores PRs closed unmerged).
- Dedicated `branchPrefix` so cleanup never touches human branches.
- Trade-off: one failing bump fails the whole PR; a failing unrelated update can delay a security fix.
- Trade-off: weekly closing of healthy PRs resets reviews/approvals.

## 5. Rate limiting
- Limits apply per App **installation**, not per token. Per-repo tokens give least privilege and 1h expiry, not extra quota.
- Baseline 5,000 req/hr; +50 per repo and per user beyond 20, capped at 12,500; 15,000 on Enterprise Cloud.
- Secondary limits: 100 concurrent requests, ~80 content-creating requests/min and ~500/hr. PR and branch creation counts.
- Mitigations: pool of N identical Apps (stable hash of repo name, so one bot always owns a repo's branches), low `max-parallel`, batches run sequentially, quota check before each repo, PR limits, grouped updates, datasource cache.

## 6. Dependabot and lockfiles
- Renovate cannot read `dependabot.yml`. It ingests Dependabot security **alerts** (`vulnerabilityAlerts`); App needs `Dependabot alerts: read` and alerts enabled on repos.
- Repos having both `dependabot.yml` and Renovate are flagged in the report to avoid duplicate PRs.
- `lockFileMaintenance` weekly, folded into the single PR; `postUpdateOptions` per ecosystem; full Renovate image so lockfiles can be regenerated.

## 7. GitHub App setup
Repository permissions: Administration read; Checks rw; Commit statuses rw; Contents rw; Dependabot alerts read; Issues rw; Merge queues rw; Metadata read; Pull requests rw; Workflows rw. Organization: Members read. Discover job additionally needs custom properties read.
Store `client-id` as variables and private keys as secrets per pool member.

## 8. Planned deliverables
`.github/workflows/renovate.yml`, `config.js`, discover script, cleanup script, `default.json` baseline preset, `.github/workflows/validate.yml` (renovate-config-validator), `README.md` runbook.

## 9. Rollout
1. Admin: create org custom property, create App(s), install on `gedCop`, set secrets/variables.
2. Pilot on 3-5 repos with `dry_run` and debug logging.
3. Verify the open questions that pilots can answer (see `OPEN-QUESTIONS.md`).
4. Enable gradually, tune `max-parallel`, pool size, batch size.
