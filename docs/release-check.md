# Release Check

Refuses, before anything deploys, a GitHub release that isn't a versioned build. Call it first from a workflow triggered by `release`, and make every deploy job need it. It reads the calling workflow's event, so it needs no checkout, token or inputs.

#### **Features**
- **Pre-releases**: a published Pre-release must be tagged `vX.Y.Z-rc.N`, such as `v1.4.0-rc.2`
- **Releases**: a published Release must be tagged `vX.Y.Z`, such as `v1.4.0`
- **Promoted Pre-releases refused**: unticking "Set as a pre-release" on an rc fires `released` with the rc tag. Publish a new Release, tagged `vX.Y.Z`, from the same commit instead
- **Other events refused**: anything but a `prereleased` or `released` release event fails the check
- **No leading zeros**: in any number, as in semver
- **Injection-safe**: the event reaches the script only through `env`, never interpolated into it, so a tag can't inject shell
- **No permissions**: runs with `permissions: {}`

#### **Inputs**
None.

#### **Secrets**
None.

#### **Outputs**
None. The job fails with an error annotation when the release is refused.

#### **Accepted and refused releases**
| Event | Tag | Result | Why |
|-------|-----|--------|-----|
| `release` (`prereleased`) | `v1.4.0-rc.2` | ✅ Deploys | |
| `release` (`prereleased`) | `v0.0.0-rc.0` | ✅ Deploys | Zero is a valid number |
| `release` (`prereleased`) | `v10.20.30-rc.11` | ✅ Deploys | Multi-digit numbers |
| `release` (`released`) | `v1.4.0` | ✅ Deploys | |
| `release` (`released`) | `v0.1.0` | ✅ Deploys | Zero is a valid number |
| `release` (`released`) | `v10.0.0` | ✅ Deploys | Multi-digit numbers |
| `release` (`prereleased`) | `v1.4.0` | ❌ Refused | A Pre-release needs an `-rc.N` suffix |
| `release` (`prereleased`) | `v1.4.0-rc.01` | ❌ Refused | Leading zero |
| `release` (`prereleased`) | `v1.04.0-rc.1` | ❌ Refused | Leading zero |
| `release` (`prereleased`) | `v1.4.0-beta.1` | ❌ Refused | Only `rc` Pre-releases |
| `release` (`released`) | `v1.4.0-rc.2` | ❌ Refused | A Pre-release promoted to a Release |
| `release` (`released`) | `v01.4.0` | ❌ Refused | Leading zero |
| `release` (`released`) | `1.4.0` | ❌ Refused | Missing `v` |
| `release` (`released`) | `v1.4` | ❌ Refused | Missing patch number |
| `release` (`released`) | `"v1.4.0 "` | ❌ Refused | Trailing space |
| `release` (`published`) | any | ❌ Refused | Fires for Pre-releases too: use `prereleased` or `released` |
| `release` (`edited`) | any | ❌ Refused | Not a published release |
| `push` | any | ❌ Refused | Not a release event |
| `workflow_dispatch` | any | ❌ Refused | Not a release event |

#### **Errors**
Each refusal is one `::error::` annotation:

| Refused | Message |
|---------|---------|
| Pre-release tag | `A Pre-release deploys only when tagged vX.Y.Z-rc.N, such as v1.4.0-rc.2, not <tag>.` |
| Release tag | `A Release deploys only when tagged vX.Y.Z, such as v1.4.0, not <tag>.` |
| Promoted Pre-release | `<tag> is a Pre-release promoted to a Release, which never deploys: publish a new Release, tagged vX.Y.Z, from the same commit.` |
| Other event | `Only a published Pre-release or Release deploys, not a <event> (<action>) event.` `(<action>)` is left out for an event without one, such as `push` |

#### **Example Usage**

**Staging, from a Pre-release:**
```yaml
# .github/workflows/deploy-stg.yml
name: Staging deployment

on:
  release:
    types: [prereleased]

permissions: {}

jobs:
  release-check:
    uses: aligent/workflows/.github/workflows/release-check.yml@main
    permissions: {}

  deploy:
    needs: release-check
    uses: ./.github/workflows/deploy.yml
    with:
      environment: stg
```

**Production, from a Release:**

Trigger on `released`, not `published`: `published` also fires for every Pre-release, which would deploy each release candidate to production.

```yaml
# .github/workflows/release-prd.yml
name: Production release

on:
  release:
    types: [released]

permissions: {}

jobs:
  release-check:
    uses: aligent/workflows/.github/workflows/release-check.yml@main
    permissions: {}

  deploy:
    needs: release-check
    uses: ./.github/workflows/deploy.yml
    with:
      environment: prd
```
