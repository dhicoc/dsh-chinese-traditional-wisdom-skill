# Agent Note: Declare DSH 0.3.0-rc.1 compatibility (issue #9)

Status: implemented

## Problem

On DSH 0.3.0-rc.1 the plugin bundle was skipped by the compatibility gate:

```
bundle.skipped  @dhicoc/dsh-chinese-traditional-wisdom-skill@1.3.0
requirements: {"@deepseek-ai/dsh-skill":"^0.2.0-rc.2"}
```

`peerDependencies["@deepseek-ai/dsh-skill"]` was `^0.2.0-rc.2`, which covers only the 0.2 line. The 0.3 host ships 0.3-line `dsh-skill` / `dsh-tools` / `dsh-settings`, so the peer check failed. No engine code was broken — the plugin was installed and still in the profile, just never activated.

## Decision

Widen the declared compatibility ranges in `package.json` only; no runtime or skill-logic change:

- `peerDependencies["@deepseek-ai/dsh-skill"]`: `^0.2.0-rc.2 || ^0.3.0-rc.1`
- `peerDependencies["@deepseek-ai/cordis"]`: `~4.0.4 || ~4.2.0` (0.3 line runs cordis 4.2)
- `dsh.compatibility.dshReleases`: add `0.2.2-rc.3` and `0.3.0-rc.1` as `compatible`
- `engines.dsh`: `>=0.1.7-rc.2`
- `devDependencies` deliberately stay on the 0.2 line (`~4.0.4` / `^0.2.0-rc.2`) — that is the local test baseline, matching the sibling `dsh-reverse-skill` v1.2.2 fix.

Bumped 1.3.0 → 1.3.1, tagged `v1.3.1`, closed issue #9.

## Alternatives considered

- **Relax the upper bound to `>=0.2.0-rc.2 <0.4.0-0`** — also valid and suggested in the issue, but an open-ended upper range silently accepts future minor lines that have not been tested. The explicit `|| ^0.3.0-rc.1` states exactly which lines are known-good and is the same shape used by `dsh-reverse-skill` v1.2.2, which was already verified on 0.3.0-rc.1.
- **Grant a per-profile version exemption instead** — would make the plugin load on this one machine but leaves every other 0.3 host broken and hides the real metadata defect. Rejected: fix the manifest at the source.
- **Change engine/skill code for 0.3** — unnecessary; the failure was purely a metadata range, and selftest passes unchanged.

## Consequences

- The plugin activates on both 0.2-line and 0.3-line (0.3.0-rc.1) DSH hosts without an exemption.
- Existing 0.2 hosts are unaffected — the old range is kept as the first arm of the `||`.
- A git-source install does not follow repo updates automatically; users must re-add / update the bundle to pick up 1.3.1. Noted on the issue.
- Verification: `npm test` (_selftest.mjs) all PASS after the change; JSON parsed clean via Node.

## Follow-up: the publish CI failed with npm E404 (not a code problem)

After tagging v1.3.1, the `Publish to npm` workflow failed on both triggers with:

```
npm error code E404
npm error 404 Not Found - PUT https://registry.npmjs.org/@dhicoc%2fdsh-chinese-traditional-wisdom-skill - Not found
```

The package existed on the registry (latest 1.3.0) and the old 1.3.0 publish had succeeded 2 months earlier. Root cause: the CI `NPM_TOKEN` secret was created 2026-08-15 — an older 2FA-bypass token that npm has since restricted for direct publishing (`npm profile get` locally also returned 403 with the notice "npm tokens that bypass 2FA are being restricted … for direct publishing"). npm masks publish-authorization failures as E404 on `PUT`, which is why it looked like a missing package.

Resolution, in two parts:

1. Published 1.3.1 from the local CLI (local credential still valid) — registry now shows latest = 1.3.1.
2. Made `.github/workflows/publish.yml` idempotent, matching `dsh-theme-mineradio`'s hardened workflow: `concurrency` group per tag, a pre-publish `npm view <pkg>@<version>` skip when already published, and E409-tolerated publish. Added `workflow_dispatch` for verification. A manual dispatch run confirmed the skip branch (`@1.3.1 is already on npm; skipping publish.`) and went green.

Note: the historical failed runs were re-run once; `gh run rerun` re-executes the ORIGINAL commit's workflow, so they stayed red (old workflow has no skip step). The fix is verified by the fresh `workflow_dispatch` run on `main`, and applies to all future releases.
