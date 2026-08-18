# Local Chromium HTTP/2 Build Design

## Goal

Create a local Cypress 16 build that uses Chromium's browser-side network path by default, includes the active upstream rollout work, and retains the page-target CDP reconnect fix from PR #34638. Install it where the existing Cypress 15.19.0 project launcher already looks, so the JetBrains run configuration needs no changes.

## Integration

Use `upstream/release/16.0.0` as the base because the active HTTP/2 rollout PRs target that release line. Apply the commits from PR #34633 first, then the independent follow-up commits from PRs #34635 and #34636. Apply commit `b9f7747be` last for page-target CDP reconnect support.

Keep the combined work on the local `local/http2-chromium` branch in an isolated worktree. Do not push this integration branch or modify the existing `fix/reconnect-page-cdp` branch.

## Runtime Behavior

For Chrome, Chromium, and Edge, the default `forceHttp1: false` setting selects the CDP Fetch network path. Chromium negotiates HTTP/2 directly with the application origin while Cypress continues to run its interception middleware through the synthetic CDP codec.

Firefox, WebKit, and Electron continue using the legacy HTTP/1 MITM path. Setting `forceHttp1: true` provides the same fallback for Chromium if a compatibility problem is found.

## Verification

Verify the combined source with:

- server TypeScript checks;
- CRI client unit and CDP reconnect integration tests;
- HTTP/2 dual-stack or proxy performance coverage that proves Chromium negotiated `h2`;
- focused server tests changed by the three rollout PRs;
- a production binary build and `cypress version`/`cypress verify` checks.

After installation, launch the user's existing project without adding environment variables. Confirm that Chromium starts on the CDP path and that `forceHttp1: true` remains available as a fallback.

## Installation and Recovery

Before replacing `~/.cache/Cypress/15.19.0/Cypress`, preserve the currently installed reconnect build under a clearly named sibling directory. Install the combined production build at the original path so `npm exec cypress open --e2e --browser firefox` and equivalent Chromium commands continue resolving through the existing project dependency.

If the HTTP/2 build is unusable, restore the saved reconnect build by moving it back to the `15.19.0` cache path. No application project files or JetBrains run configurations are changed.
