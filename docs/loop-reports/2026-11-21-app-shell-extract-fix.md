# Fix Report: AppShell.svelte svelte-check Error

## Date: 2026-11-21

## Task
Fix CI failure on branch `lcc/loop-2026-11-21-app-shell-extract` (workflow run 49467175584).

## Error
```
Error: Cannot export state from a module if it is reassigned. Either export a function returning the state value or only mutate the state value's properties
svelte-check found 1 error and 0 warnings in 1 file
```

## Root Cause
In `src/renderer/src/components/AppShell.svelte`, three `$state()` reactive variables were declared with `export let`:
- `sidebarCollapsed`
- `sidebarWidth` 
- `sidebarCollapsedWidth`

Then `sidebarCollapsed` was reassigned inside the `toggleSidebar()` function:
```ts
function toggleSidebar(): void {
  sidebarCollapsed = !sidebarCollapsed
}
```

In Svelte 5, you cannot export a `$state()` value if it's reassigned anywhere in the component. These variables are **internal state** of the AppShell component (not props from a parent), so they should not have been exported.

## Fix Applied
Removed `export` keyword from the three `$state()` declarations in `AppShell.svelte`:
- `export let sidebarCollapsed = $state(false)` → `let sidebarCollapsed = $state(false)`
- `export let sidebarWidth = $state(280)` → `let sidebarWidth = $state(280)`
- `export let sidebarCollapsedWidth = $state(64)` → `let sidebarCollapsedWidth = $state(64)`

## What Was Verified
- The file syntax is correct after the edit
- The component still passes `sidebarCollapsed` and `toggleSidebar` to the sidebar slot (they're passed as slot props, not component props)

## What Could Not Be Verified
- Full CI pipeline (svelte-check, TypeScript, linting) — this requires the GitHub Actions workflow to run on the pushed branch

## Remaining Work
- Wait for CI to pass on the branch
- If CI passes, the PR can be merged to main