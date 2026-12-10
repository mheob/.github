# Default community health files

This is the special [`.github` repository](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) of [mheob](https://github.com/mheob). GitHub uses its files in every repository that has no file of its own.

| File | Purpose |
| --- | --- |
| `.github/CONTRIBUTING.md` | How to contribute |
| `.github/CODE_OF_CONDUCT.md` | Contributor Covenant 2.1 |
| `.github/SECURITY.md` | How to report a vulnerability |
| `.github/FUNDING.yml` | Sponsor button |
| `.github/CODEOWNERS` | Code owner of this repository only |
| `.github/ISSUE_TEMPLATE/` | Bug report and feature request forms; blank issues are off |
| `.github/pull_request_template.md` | Pull request template |
| `.github/.kodiak.toml` | Shared [Kodiak](https://kodiakhq.com) config: squash merge, no label needed, blocks `major ⚠️` updates |
| `renovate-config.json` | Alias of the shared Renovate config, for repositories that still extend `local>mheob/.github:renovate-config` |

Repositories take the shared Renovate config from [`mheob/renovate-config`](https://github.com/mheob/renovate-config):

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>mheob/renovate-config"]
}
```

A repository's own file of the same name replaces the default; the files are not merged.
