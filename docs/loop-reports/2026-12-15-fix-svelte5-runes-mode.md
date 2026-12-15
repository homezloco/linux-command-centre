# Fix Report: Svelte 5 Runes Mode Error in AppShell.svelte

**Date:** 2026-12-15  
**Branch:** lcc/loop-2026-11-21-app-shell-extract  
**Workflow Run:** 49467829424 (CI failure)

## What Was Chosen and Why

The CI failure reported: `Error: $: is not allowed in runes mode, use $derived or $effect instead` from svelte-check on `src/renderer/src/components/AppShell.svelte`.

This was the first (and only) unchecked item from the in-flight work on the `lcc/loop-2026-11-21-app-shell-extract` branch. The branch had already extracted an AppShell component but used the deprecated Svelte 4 reactive statement syntax (`$:`) which is not compatible with Svelte 5's runes mode.

## What Changed

**File:** `src/renderer/src/components/AppShell.svelte`

**Before:**
```svelte
$: effectiveSidebarWidth = sidebarCollapsed ? sidebarCollapsedWidth : sidebarWidth
```

**After:**
```svelte
let effectiveSidebarWidth = $derived(sidebarCollapsed ? sidebarCollapsedWidth : sidebarWidth)
```

This follows Svelte 5's runes mode where `$derived` is the correct replacement for reactive statements (`$:`) that compute values from other state.

## What Could Not Be Verified

- **CI verification:** Cannot run svelte-check locally — the GitHub Actions CI pipeline will verify this fix on the next push.
- **Runtime behavior:** The component should render identically since `$derived` provides the same reactive semantics as the old `$:` syntax for pure computations.

## What Remains

- Wait for CI to pass on the branch after this fix.
- If CI passes, the branch can be merged to main.
- No other files in the branch appear to use the deprecated `$:` syntax (verified by searching the codebase).