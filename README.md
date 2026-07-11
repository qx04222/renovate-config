# renovate-config

> **⚠️ RETIRED 2026-07-10.** Renovate never produced a single PR across the fleet
> (the central preset was never wired into consumer repos), while Dependabot +
> the Fleet Medic hourly heal pipeline did all the real work. The fleet is now
> standardized on **Dependabot** (see `~/automation/dependabot-rollout/`).
> This repo is archived for reference only.

Central [Renovate](https://docs.renovatebot.com/) preset for `qx04222/*` production repos.

## How consumer repos use it

Each consumer repo has a minimal `.github/renovate.json`:
```json
{ "extends": ["github>qx04222/renovate-config"] }
```

That's it. They inherit everything from `default.json` here.

## Policy summary

| Update type | Action |
|---|---|
| **patch** | Grouped into one PR per ecosystem · auto-merged on CI green |
| **minor** | Individual PRs · label `minor` · manual review |
| **major** | Individual PRs · label `major` · manual review |
| **github-actions** | Auto-merged monthly |
| **security (vulnerabilityAlerts)** | Auto-merged immediately, labeled `security` |

## Schedule

PRs open **Mon before 9am Toronto** (`schedule: ["before 9am on Monday"]`).

## Adding a new consumer

1. Drop `.github/renovate.json` (3-line file above) into the new repo
2. Make sure the Renovate App is installed on that repo
3. Done — next Monday it'll start opening PRs

## Editing the policy

Edit `default.json` here, push to `main`. Next time Renovate runs (within an hour
for each consumer), the new rules apply. **No need to update individual repos.**

## Verify rules parse correctly

[Use the Renovate config validator](https://docs.renovatebot.com/configuration-options/) or:
```bash
npx -p renovate renovate-config-validator default.json
```

## Related

- Replaces the per-repo Dependabot setup that used to live in
  `~/Desktop/automation/dependabot-rollout/`
- Auto-merge here works on free private repos because Renovate's App merges
  directly via its installation token (not GitHub's `allow_auto_merge` flag,
  which is paywalled for private repos on Free)
