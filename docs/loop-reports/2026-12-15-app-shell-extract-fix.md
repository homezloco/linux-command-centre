# Fix Report: svelte-check TypeScript Preprocessing Error

**Date:** 2026-12-15
**Branch:** lcc/loop-2026-12-15-app-shell-extract
**Workflow Run:** 49471312673

## Issue
The CI check failed on `src/renderer/src/AppShell.svelte` with:
```
Error: Could not find a declaration file for module './AppShell.svelte'. '/home/runner/work/linux-command-centre/linux-command-centre/src/renderer/src/AppShell.svelte' implicitly has an 'any' type.
Error: Unexpected token
svelte-check found 3 errors and 0 warnings in 2 files
```

## Root Cause
The `AppShell.svelte` component had a `<script>` tag **without** `lang="ts"`, so TypeScript couldn't recognize it as a TypeScript file. This caused:
1. No declaration file generated for the module
2. Imports of `AppShell.svelte` (from `App.svelte`) getting `any` type
3. svelte-check failing due to type errors

The existing `App.svelte` on `main` uses `lang="ts"` and passes CI, so TypeScript support is already configured in the project.

## Fix Applied
Changed `<script>` to `<script lang="ts">` in `src/renderer/src/AppShell.svelte` (line 1) to enable TypeScript type-checking for the component.

This is the minimal fix — the project already has svelte-preprocess configured (since `App.svelte` works), so we just needed to opt-in to TypeScript on the new component.

## What Could Not Be Verified
- Cannot run `npm run check` locally (no local filesystem access)
- Cannot verify the fix resolves the CI failure until the workflow re-runs

## Remaining Work
- Wait for CI to re-run on this branch to confirm the fix resolves the svelte-check errors
- If CI passes, the branch is ready for review/merge