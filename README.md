# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) defaults for Podverse repositories. A repository
opts in from its own `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>podverse/renovate-config"]
}
```

Renovate opens pull requests. It does not merge them. Every pull request is reviewed and merged by
a person.

## What `default.json` enforces

| Rule | Effect |
| --- | --- |
| `automerge: false`, `platformAutomerge: false` | No update merges itself. |
| `ignoreUnstable: true` | Prereleases are not proposed. |
| `minimumReleaseAge: "3 days"` | A release waits three days before it is proposed. |
| `minimumReleaseAgeBehaviour: "timestamp-optional"` | An update with no publish timestamp, such as many Docker tags, is not held back forever. |
| `major.dependencyDashboardApproval` | A major update is listed on the Dependency Dashboard issue and opens a pull request only after someone checks its box. |
| `major.addLabels` | That pull request is labeled `major`, next to `dependencies`. |
| Node `allowedVersions` | `node` (`.nvmrc`, Dockerfiles, `node-version`) and `@types/node` move only to even majors. Odd majors never become LTS. |
| `node` group | A Node update is one pull request across `.nvmrc`, Dockerfiles, CI, and manifests, so the files never disagree. |
| `nodejs_<major>` regex manager | The Node major in a `flake.nix` devShell moves with the rest of the Node LTS change. |
| `nix.enabled: false` | `flake.lock` updates are off. The flakes follow `nixos-unstable`, so a lock update is a moving channel and not a stable release. |
| `ghcr.io/podverse/**` disabled | Podverse image tags belong to the publish and deploy flow. |
| `osvVulnerabilityAlerts: true` | `osv.dev` advisories feed Renovate next to GitHub's Dependabot alerts. The option is experimental in Renovate. |
| `vulnerabilityAlerts` | A security fix opens at any time, labeled `security`, and still needs a person to merge it. |
| npm and GitHub Actions groups | Minor and patch updates for each of those managers share one pull request. Container images stay one pull request each, so a database image never travels with another service. |
| Schedule | Before 8am on Monday, America/Chicago. At most 5 open pull requests and 2 new ones per hour. |

## Settings a repository needs

- Issues turned on. The Dependency Dashboard is an issue.
- Dependabot alerts turned on. Renovate reads them for security fixes. Leave Dependabot security
  updates off, because they open pull requests that duplicate Renovate's.

## Changing a rule

Edit `default.json` and open a pull request here. A merge changes every repository that extends
this preset on its next run.
