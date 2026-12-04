# Automated snap releases and weekly builds

Routine upstream releases should need no maintainer action. `main` ships the
latest Connected Home over IP release that passes this repository's tests.
`dev` tests upstream development early; it is not a staging branch that must
be merged before every release.

| Repository branch | `connectedhomeip` source in `snap/snapcraft.yaml` | When to build | Store channels |
| --- | --- | --- | --- |
| `main` | `source-tag:` pinned to a four-part release tag | Release PR, then push to `main` | `latest/candidate` → `latest/stable` |
| `dev` | `source-branch: master` (upstream's development branch) | Weekly, or manually to verify a fix | `latest/edge` → `latest/beta` |

The amd64 and arm64 snaps follow the same path. Each architecture gets its own
Store revision, so a promotion releases the tested revision of each
architecture. `snapcraft promote` is never used: it would release whatever a
channel holds at that moment instead of the revision that was tested.

## Release path: automatic unless the update breaks something

1. Renovate opens a PR against `main` for the latest non-prerelease
   `project-chip/connectedhomeip` release matching `vX.Y.Z.W`. Keep this update
   rule off `dev`.
2. `snap-pr.yml` checks that the release pin is still a tag, builds the amd64
   and arm64 snaps, and runs `.github/actions/test-snap` on the local artifacts
   without Store credentials. Make `PR build and test (amd64)` and
   `PR build and test (arm64)` required checks on `main`. Renovate may
   auto-merge a passing pin update; a failed one stays open.
3. After merge, `snap-publish.yml` builds the pinned `main` commit for both
   architectures, publishes them to `latest/candidate`, and runs the shared
   suite on each Store install. Verify that each installed revision is the one
   just uploaded for that architecture, then release **those revisions** to
   `latest/stable`. A failed build, upload, or test leaves stable unchanged.

## Weekly build: early warning, independent of stable

1. Create `dev` from `main` and commit `source-branch: master` in place of the
   release tag. The weekly schedule on `main` dispatches `snap-publish.yml`
   on `dev`. The build and tests run in the `dev` branch context at the event
   SHA, just as for a manual dispatch on `dev`.
2. If both builds succeed, publish them to `latest/edge` and run the shared
   suite on each revision. If a build fails, edge stays unchanged. If tests
   fail, the build stays on edge for diagnosis. Surface failures through
   GitHub Actions notifications; include the local and upstream commit SHAs
   when available and retain build/test logs.
3. **Recommendation: keep `latest/beta` on the last passing weekly build.** On
   success, release the tested edge revisions to beta; on failure, leave beta
   alone. If nobody uses beta, drop just this promotion step. The weekly test
   and failure notification still give maintainers early warning. The
   `chip-tool-snap` Thread tests install this snap from `latest/beta`.

A failed weekly build does not block a release PR: upstream may fix the problem
before tagging a release, or the release may not contain the breaking change.
A passing weekly build likewise does not replace testing the pinned release.

## When a compatibility fix is needed

Land a focused fix and, where possible, a regression test on `dev`. Keep the
fix separate from the branch's upstream-ref change so it can be cherry-picked.
Trigger the weekly build manually to verify the fix.

- **Works with the current release too:** cherry-pick the fix into a normal PR
  against `main`. Let Renovate handle the next pin bump as usual.
- **Only works with the new release:** leave it on `dev` until the release is
  tagged. Open a PR from `main` with the new pin and the cherry-picked fix;
  have it supersede the Renovate PR and pass the same required checks.
- **The release doesn't need it:** leave the fix on `dev`. Don't merge the
  entire branch or infer which fixes to ship from build history.

Bring relevant changes from `main` back to `dev` as needed so the weekly build still
exercises the shipping code. Preserve `source-branch: master` when doing so.
No branch-sync bot, green-build tags, or integration App is needed.

## Rollout

1. Start with the existing release, PR, and weekly workflow files and shared
   test action. Confirm Store access for the intended snap and both
   architectures' channels. Restrict Store credentials to trusted publishing
   steps, and serialize publishing runs per track so overlapping runs cannot
   promote out of order. Do not promote stale reruns.
2. Set up `dev` and exercise the weekly path with a manual dispatch. Confirm
   it reports the two intended commits and a failed run is visible to maintainers.
3. Prove the candidate test and exact-revision promotion with a supervised
   release. Record the previous stable revisions so they can be re-released if
   needed. Enable repository auto-merge and Renovate auto-merge for the pin
   rule only after the required PR checks and promotion gate are in place.

### Repository settings and first run

- Open the rollout PR normally. Once its `PR build and test` checks appear,
  require both from **GitHub Actions** in the `main` branch protection
  rule before merging. Keep the PR requirement and force-push protection.
  Protect `dev` similarly after creating it. Leave Actions workflow permissions
  read-only by default; only the checkout-free scheduler requests `actions: write`
  to dispatch the weekly build.
- Confirm the Renovate GitHub App has repository access. Under **Settings →
  General → Pull Requests**, enable **Allow auto-merge** after the gate is
  working. If branch protection requires one approving review, Renovate must
  wait for that review too. For unattended updates, set required approvals to
  zero while keeping PRs and the build checks required, if repository policy
  permits. This changes review requirements for *all* PRs into `main`.
- Under **Settings → Secrets and variables → Actions**, verify `STORE_LOGIN_MAIN`
  can upload this snap to `latest/candidate`, `STORE_LOGIN_STABLE` can release
  revisions to `latest/stable`, and `STORE_LOGIN_DEV` can upload to
  `latest/edge` and release to `latest/beta`. Store tests use ordinary
  `snap install`, so the runner must be able to install the snap without a
  publisher login.
- Leave the repository **variable** `SNAP_PROMOTE_STABLE` unset during rollout.
  The first merge can publish to candidate, **not stable**. After a successful
  candidate run for the intended release, record the current stable revisions
  (`snapcraft status matter-all-clusters-app --track latest`). To promote a
  tested revision without rebuilding, run
  `snapcraft release matter-all-clusters-app <tested-revision> latest/stable`
  for the amd64 and the arm64 revision. Set `SNAP_PROMOTE_STABLE=true` for
  subsequent automatic promotions. To roll back, unset it, stop any in-flight
  stable promotion, and use the same release command with the previous
  known-good revisions.
- After `dev` exists, dispatch **Publish snap** with **Use workflow
  from: dev**. Use a new dispatch rather than retrying an old weekly
  run. Enable personal GitHub Actions failure notifications for whoever monitors
  the weekly build. No schedule or Store publication is triggered by a push to `dev`.
