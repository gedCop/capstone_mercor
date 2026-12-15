# Open questions, assumptions and judgement calls

Items where documentation was missing, truncated, or not conclusive and a judgement call was made.
Each has a proposed way to resolve it. "Pilot" = test on 3-5 repos before rollout.

## A. Needs your input
| # | Question | Why it matters |
|---|---|---|
| A1 | Is `gedCop` on GitHub Enterprise Cloud or Team/Free? | Sets per-installation quota (15k vs 5k-12.5k/hr) and pool size; also runner concurrency limits |
| A2 | GitHub-hosted or self-hosted runners? | Docker availability, 6h job limit, concurrency |
| A3 | Are the ~400 repos all in `gedCop`? | A token is scoped to one org; other orgs need separate runs |
| A4 | Should security-alert updates be folded into the single PR (current default) or allowed a separate PR? | Folding delays a security fix if an unrelated bump fails |
| A5 | Should cleanup skip PRs already in a merge queue / auto-merging? | Avoid racing an in-flight merge |
| A6 | Private registries (Maven, npm, NuGet, etc.) needing credentials? | Needs `hostRules` secrets |
| A7 | Overall run red or green when some repos fail? | Current default: green, failures in summary/issue |

## B. Unverified technical assumptions
1. **Custom property listing**: assumed `GET /orgs/{org}/properties/values` with filtering and an installation token with custom-properties read. Docs retrieved covered other endpoints. Fallback: per-repo `GET /repos/{o}/{r}/properties/values`.
2. **Secondary limit scope**: not documented whether per installation, app or IP. Scaling `max-parallel` with pool size is a guess.
3. **Stable-hash App assignment**: assumed a different bot's branches/PRs are treated as foreign. Not confirmed. Changing pool size reshuffles repos (one-time churn).
4. **Dynamic secret lookup** like `secrets[format('..._{0}', matrix.app)]`: believed to work, unverified. Alternatives: one JSON secret, or one reusable workflow per App.
5. **`recreateWhen: "always"`**: behaviour when branch deleted and PR closed in the same run; whether the stable grouped title/branch yields a clean recreate. Pilot.
6. **`vulnerabilityAlerts`, `osvVulnerabilityAlerts`, `transitiveRemediation`**: option names and behaviour recalled, not fully re-read (docs page truncated). Validate with `renovate-config-validator`.
7. **Lockfiles per ecosystem**: `lockFileMaintenance`, `rangeStrategy`, `postUpdateOptions` for npm, bundler, pip/poetry, go, nuget, gradle, terraform not verified. Maven has no lockfile. Image choice (full vs `binarySource: install`) and `renovatebot/github-action` input names unverified.
8. **Dependabot overlap**: assumed Renovate does not dedupe against existing Dependabot PRs; we only warn.
9. **Token lifetime**: installation tokens last 1h; per-repo jobs must finish within that or re-mint. Unverified for large repos with lockfile maintenance.
10. **`GITHUB_COM_TOKEN`**: likely only relevant to GitHub Enterprise Server; dropped for github.com.
11. **Package registry credentials from platform token** (`RENOVATE_X_GITHUB_HOST_RULES`): experimental and reported broken with App tokens; not used.
12. **Grouped PR vs automerge**: a single PR automerges only if everything is green; `platformAutomerge` needs "Allow auto-merge" and branch protection with required checks per repo. Coverage unknown.
13. **Runtime**: weekly duration for ~400 repos (cleanup + lockfile maintenance) not estimated; matrix 256-job cap handled by batching via reusable workflows (documented workaround, untested here).
14. **Max Apps per org / private App policy**: not checked.
15. **Branch prefix migration**: changing from default `renovate/` leaves old branches; one-time cleanup needed.
16. **Human commits on Renovate branches**: detection via commit authors is a design choice, not tested.

## C. Risks
- Closing healthy PRs weekly resets review state and may annoy teams.
- Content-creation secondary limit (~500/hr) could throttle PR creation across 400 repos even with a pool.
- A cleanup bug is destructive (deletes branches); mitigated by prefix + author match, dry-run, and pilot.
- Repo-level `renovate.json` can override grouping/limits and break "one PR"; needs docs and optional validation.
