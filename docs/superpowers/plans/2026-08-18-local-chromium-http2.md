# Local Chromium HTTP/2 Build Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Produce and install a local Cypress 16 binary that combines the active Chromium HTTP/2 rollout PRs with the page-target CDP reconnect fix while preserving the user's unchanged Cypress 15.19.0 launcher path.

**Architecture:** Start from `upstream/release/16.0.0`, apply the exact commits from PRs #34633, #34635, and #34636, then apply the reconnect commit from PR #34638. Verify both the CDP interception path and its HTTP/1 fallback before building the Electron distribution and installing it into the existing cache slot with a recoverable backup.

**Tech Stack:** TypeScript, Node.js 24.15.0, Yarn 1 workspaces, Chrome DevTools Protocol Fetch, Electron, Mocha, Cypress system tests.

---

### Task 1: Integrate the upstream rollout stack

**Files:**
- Modify: the files carried by upstream PR #34633 (`8d4754734`, `6fe9f4d5`)
- Modify: `packages/server/lib/server-base.ts`
- Modify: `packages/server/test/unit/server-base_spec.ts`
- Modify: CircleCI and system-test files carried by upstream PR #34636 (`b513bf1d`, `b9713d5`)

- [ ] **Step 1: Apply the productization PR**

Run:

```bash
git cherry-pick 8d4754734210630fbc20a695ac6585b139672f7f 6fe9f4d5c25480ac1e1fc68e49c279b65923a57d
```

Expected: two commits apply cleanly and add the `forceHttp1` configuration path.

- [ ] **Step 2: Apply the ServerBase cleanup PR**

Run:

```bash
git cherry-pick f11c052b97c6c5f40d667b51d94beb52df1906ec
```

Expected: one commit applies cleanly.

- [ ] **Step 3: Apply the CI and fallback-coverage PR**

Run:

```bash
git cherry-pick b513bf1d284246198664a9cb4e88d8b10134ed02 b9713d561f0ed69ff584866d0532c93cfb06ab13
```

Expected: two commits apply cleanly.

- [ ] **Step 4: Confirm the stack**

Run:

```bash
git log --oneline --decorate -8
git status --short
```

Expected: the five upstream commits are above the design commit and the worktree is clean.

### Task 2: Integrate page-target CDP reconnection

**Files:**
- Modify: `packages/server/lib/browsers/cdp-protocol/cri-client.ts`
- Modify: `packages/server/test/integration/cdp_spec.ts`

- [ ] **Step 1: Apply the reconnect fix**

Run:

```bash
git cherry-pick b9f7747be
```

Expected: the reconnect commit applies; if upstream changed the same constructor, preserve `automaticallyReconnect: !process.env.CYPRESS_INTERNAL_E2E_TESTING_SELF` and the Runtime-binding regression test.

- [ ] **Step 2: Verify the resulting source**

Run:

```bash
git show --check --stat HEAD
git status --short
```

Expected: no whitespace errors and a clean worktree.

### Task 3: Verify source behavior

**Files:**
- Test: `packages/server/test/unit/browsers/cri-client_spec.ts`
- Test: `packages/server/test/integration/cdp_spec.ts`
- Test: `packages/server/test/unit/util/is-proxy-disabled_spec.ts`
- Test: `packages/server/test/unit/browsers/chrome_spec.ts`
- Test: `packages/server/test/unit/browsers/electron_spec.ts`
- Test: `packages/server/test/unit/open_project_spec.ts`
- Test: `packages/server/test/unit/server-base_spec.ts`

- [ ] **Step 1: Run server TypeScript validation**

Run:

```bash
source /home/ws-38/.nvm/nvm.sh
nvm use 24.15.0
corepack yarn workspace @packages/server check-ts
```

Expected: exit code 0.

- [ ] **Step 2: Run focused server unit tests**

Run:

```bash
corepack yarn workspace @packages/server test-unit cri-client_spec.ts is-proxy-disabled_spec.ts chrome_spec.ts electron_spec.ts open_project_spec.ts server-base_spec.ts
```

Expected: all selected tests pass with zero failures.

- [ ] **Step 3: Run the CDP reconnect integration tests**

Run:

```bash
corepack yarn workspace @packages/server test-integration cdp_spec.ts
```

Expected: the page-target reconnect test passes and confirms that Runtime bindings are restored.

### Task 4: Prove native HTTP/2 and fallback behavior

**Files:**
- Test: `system-tests/projects/http2-dual-stack/server.mjs`
- Test: `system-tests/projects/http2-dual-stack/cypress/e2e/http2.cy.js`

- [ ] **Step 1: Start the dual-stack fixture origin**

Run in a retained terminal session:

```bash
source /home/ws-38/.nvm/nvm.sh
nvm use 24.15.0
node system-tests/projects/http2-dual-stack/server.mjs
```

Expected: the fixture announces its HTTPS listening address.

- [ ] **Step 2: Run Chromium on its default browser network path**

Run:

```bash
corepack yarn cypress:run --project system-tests/projects/http2-dual-stack --browser chrome
```

Expected: the spec passes and in-page browser requests report HTTP/2.0.

- [ ] **Step 3: Run the explicit HTTP/1 fallback**

Run:

```bash
corepack yarn cypress:run --project system-tests/projects/http2-dual-stack --browser chrome --config forceHttp1=true --expose expectedBrowserProtocol=1.1
```

Expected: the same spec passes through the legacy MITM path and reports HTTP/1.1.

- [ ] **Step 4: Stop the retained fixture process**

Send `Ctrl-C` to the fixture terminal and confirm it exits.

### Task 5: Build and package the production binary

**Files:**
- Generate: `build/linux/Cypress/`
- Generate: `cypress.zip`

- [ ] **Step 1: Build the Electron distribution**

Run:

```bash
source /home/ws-38/.nvm/nvm.sh
nvm use 24.15.0
corepack yarn binary-build
```

Expected: `build/linux/Cypress/Cypress` exists and the build exits 0.

- [ ] **Step 2: Create the installation archive**

Run:

```bash
corepack yarn binary-zip
unzip -t cypress.zip
```

Expected: archive verification exits 0 and contains a top-level `Cypress/` directory.

### Task 6: Install without changing the project launcher

**Files:**
- Move: `/home/ws-38/.cache/Cypress/15.19.0/`
- Create: `/home/ws-38/.cache/Cypress/15.19.0/Cypress/`

- [ ] **Step 1: Preserve the current reconnect build**

Run after confirming the backup target does not already exist:

```bash
mv /home/ws-38/.cache/Cypress/15.19.0 /home/ws-38/.cache/Cypress/15.19.0-reconnect-page-cdp-2026-08-18
```

Expected: the old custom binary remains recoverable at the dated backup path.

- [ ] **Step 2: Install the HTTP/2 archive**

Run:

```bash
mkdir -p /home/ws-38/.cache/Cypress/15.19.0
unzip -q cypress.zip -d /home/ws-38/.cache/Cypress/15.19.0
```

Expected: `/home/ws-38/.cache/Cypress/15.19.0/Cypress/Cypress` is executable.

- [ ] **Step 3: Verify the unchanged npm resolution path**

Run:

```bash
cd /home/ws-38/Projects/xyz/saas-test
npm exec cypress version
npm exec cypress verify
```

Expected: the project CLI finds the binary in the existing `15.19.0` cache slot and verification exits 0.

- [ ] **Step 4: Record final state and rollback path**

Run:

```bash
git -C /home/ws-38/.config/superpowers/worktrees/cypress/http2-local status --short --branch
```

Expected: the integration worktree is clean. Rollback consists of moving the installed `15.19.0` directory aside and restoring `15.19.0-reconnect-page-cdp-2026-08-18` to `15.19.0`.
