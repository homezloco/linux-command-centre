# Loop Report: Fix HomePanel.svelte CI Errors

**Date:** 2026-11-21
**Branch:** lcc/loop-2026-11-21-home-dashboard-widgets
**Workflow Run:** #52905683637

## Chosen Task
Fix CI failures from workflow run #52905683637 on branch `lcc/loop-2026-11-21-home-dashboard-widgets`. The failing check was `svelte-check` with 13 TypeScript errors.

## Root Causes Found

### 1. Incorrect `$derived` syntax (8 errors)
The code used `$derived(() => { ... })` with an arrow function, but in Svelte 5, `$derived` expects an expression or block directly, not a function. This made TypeScript infer function types instead of object types, causing:
- `Property 'closed' does not exist on type '() => { open: number; closed: number; other: number; }'`
- `Property 'fail' does not exist on type '() => { ok: number; warn: number; fail: number; info: number; }'`
- `Property 'info' does not exist on type '() => { ok: number; warn: number; fail: number; info: number; }'`
- `Property 'ok' does not exist on type '() => { ok: number; warn: number; fail: number; info: number; }'`
- `Property 'open' does not exist on type '() => { open: number; closed: number; other: number; }'`
- `Property 'other' does not exist on type '() => { open: number; closed: number; other: number; }'`
- `Property 'warn' does not exist on type '() => { ok: number; warn: number; fail: number; info: number; }'`

**Fix:** Changed `$derived(() => { ... })` to `$derived({ ... })` for both `checksSummary` and `issuesSummary`.

### 2. Invalid Button variant "outline" (4 errors)
The Button component in `src/renderer/src/components/ui/Button.svelte` only supports variants: `'primary' | 'secondary' | 'destructive' | 'ghost' | 'icon'`. The code used `variant="outline"` which doesn't exist.

**Fix:** Changed all `variant="outline"` to `variant="secondary"` (the closest visual match).

### 3. Invalid Alert variant "destructive" (1 error)
The Alert component in `src/renderer/src/lib/Alert.svelte` only supports variants: `'error' | 'warn' | 'info' | 'ok'`. The code used `variant="destructive"` which doesn't exist.

**Fix:** Changed `variant="destructive"` to `variant="error"`.

## Changes Made

Modified `src/renderer/src/modules/home/HomePanel.svelte`:
- Line ~92: Fixed `checksSummary` $derived syntax
- Line ~105: Fixed `issuesSummary` $derived syntax  
- Lines ~445-448: Changed 4 Button components from `variant="outline"` to `variant="secondary"`
- Line ~565: Changed Button from `variant="outline"` to `variant="secondary"`
- Line ~520: Changed Alert from `variant="destructive"` to `variant="error"`

## What Could Not Be Verified
- Cannot run `svelte-check` locally - CI will verify the fix on next push
- Visual appearance of changed button variants (secondary vs outline) - should be reviewed

## Remaining Work
- Wait for CI to pass on this branch
- Once CI passes, consider merging if this was the intended fix for the phase 4 dashboard widgets
- The original branch appears to have been for documentation only (commit message: "docs: add loop report for home dashboard widgets (Phase 4)"), but the HomePanel.svelte file had these TypeScript errors that need fixing regardless
