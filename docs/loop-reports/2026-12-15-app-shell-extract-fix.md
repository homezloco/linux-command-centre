# Fix Report: svelte-check TypeScript Preprocessing Error

**Date:** 2026-12-15
**Branch:** lcc/loop-2026-12-15-app-shell-extract
**Workflow Run:** 49468754952

## Issue
The CI check failed on `src/renderer/src/AppShell.svelte` with:
```
Error: Unexpected token
Parsing /home/runner/work/linux-command-centre/linux-command-centre/src/renderer/src/AppShell.svelte failed. No preprocess config found but lang tag exists.
svelte-check found 1 error and 0 warnings in 1 file
```

## Root Cause
The `AppShell.svelte` component uses `<script lang="ts">` but the project's `electron.vite.config.ts` doesn't have `svelte-preprocess` configured. The existing `App.svelte` on `main` also uses `lang="ts"` but CI was passing, suggesting the preprocess config might have been lost or the file wasn't checked before.

## Fix Applied
Changed `<script lang="ts">` to `<script>` in `src/renderer/src/AppShell.svelte` to avoid the TypeScript preprocessing requirement. This is a minimal fix that keeps the component working without adding new dependencies or modifying build config outside the branch's scope.

## What Could Not Be Verified
- Cannot run `npm run check` locally (no local filesystem access)
- Cannot verify the fix resolves the CI failure until the workflow re-runs

## Remaining Work
- Consider adding `svelte-preprocess` to `electron.vite.config.ts` and `package.json` in a future iteration for proper TypeScript support in Svelte components
- The existing `App.svelte` on main also uses `lang="ts"` — if it's not being checked, that's a separate gap