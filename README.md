# renovate-preset

Shared [Renovate](https://docs.renovatebot.com/) config for my personal repos. home-cluster keeps its own.

## Use it

Add a `renovate.json` to the repo:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>Jdavid77/renovate-preset"
  ]
}
```

Renovate only runs on repos that have this file, so adding it is how a repo opts in. Rules that apply to one repo only go in that repo's file, after `extends`.

## What it sets

`default.json`:

- `config:recommended`, with the Europe/Lisbon timezone
- GitHub Actions pinned to digests
- No limit on how many PRs are open at once
- Major updates of Docker images are enabled
- PRs are rebased whenever they fall behind the base branch
- `go mod tidy` after each Go update

`groups.json`, which the default preset extends: one PR each for the minor and patch updates of Node, Python and Go dependencies. Major updates still get their own PR, and a repo without one of those languages is unaffected by its rule.

`automerge.json`, which the default preset also extends: minor, patch and digest updates of GitHub Actions merge automatically once the release is 3 days old. Automerged updates go straight to the branch, without a PR.

`semantic-commits.json`, which the default preset also extends: conventional commit messages for every update.

| Update | Commit |
|---|---|
| Major | `feat(deps)!: update express to v5` |
| Minor | `feat(deps): update express to v4.21` |
| Patch or digest | `fix(deps): update express to v4.21.2` |
| GitHub Actions | `ci(github-actions): …`, with `!` on majors |
| Docker images | `…(container): …`, with the type from the update's size |

`labels.json`, which the default preset also extends: labels on each PR, the same as home-cluster's.

| Label | On |
|---|---|
| `type/major`, `type/minor`, `type/patch`, `type/digest` | The update's size |
| `renovate/container` | Docker images |
| `renovate/github-action` | GitHub Actions |
| `renovate/node`, `renovate/python`, `renovate/go` | Node, Python and Go dependencies |

## Validation

CI runs `renovate-config-validator --strict` on every JSON file, on each PR and push to `main`. It runs in Renovate's own image, which Renovate keeps updated because this repo's `renovate.json` extends the default preset, so the check knows about newly renamed or removed options.
