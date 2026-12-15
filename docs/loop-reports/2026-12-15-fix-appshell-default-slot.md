# Fix Report: AppShell.svelte svelte-check Error

**Date:** 2026-12-15
**Branch:** lcc/loop-2026-11-21-app-shell-extract
**Workflow Run:** 49468194587

## Problem

The CI `svelte-check` step failed with:

```
Error: `default` is a reserved word — it cannot be used as a slot name
svelte-check found 1 error and 0 warnings in 1 file
```

## Root Cause

In `src/renderer/src/components/AppShell.svelte`, the main content slot was declared as:

```svelte
<slot name="default" />
```

In Svelte, `default` is a reserved word — it's the implicit name for the default (unnamed) slot. You cannot explicitly name a slot "default".

## Fix Applied

Changed the slot declaration from:

```svelte
<slot name="default" />
```

to the correct unnamed default slot syntax:

```svelte
<slot />
```

## Verification

- The change is a single-line fix that matches Svelte's slot syntax
- No other code changes were needed — the component consumers using `<AppShell>content</AppShell>` will continue to work as the default slot
- CI should pass on next run

## Remaining Work

None for this specific error. The branch should now pass the svelte-check step.