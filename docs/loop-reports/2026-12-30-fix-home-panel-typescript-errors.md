# Loop Report: 2026-12-30 — Fix HomePanel.svelte TypeScript Errors

## Chosen Task
Fix CI failure on branch `lcc/loop-2026-12-30-home-view-dashboard-widgets` (workflow run 52684748568). The CI job `svelte-check` found 51 TypeScript errors in `src/renderer/src/modules/home/HomePanel.svelte`.

## Root Cause
The `stateIcon` and `issueIcon` functions were returning JSX elements (`<Component />`) directly, but their return types were declared as `ReturnType<typeof Component>`. This caused TypeScript conversion errors because the actual component constructors (`CheckCircle2`, `AlertTriangle`, `XCircle`, `Info`, `GitBranch`, `Cpu`, `Package`) don't satisfy the constraint of returning a JSX element — they are component classes, not rendered elements.

Additionally, the template used `class:active={...}` on a regular `<div>` which is invalid Svelte syntax — `class:directive` only works on components.

A subsequent CI run revealed a duplicate `class` attribute issue: `<div class="..." class={...}>` which is invalid HTML/Svelte syntax.

## Changes Made

### 1. Fixed `stateIcon` function (lines 268-275)
- Changed return type from `ReturnType<typeof CheckCircle2> | ...` to `typeof CheckCircle2 | typeof AlertTriangle | typeof XCircle | typeof Info`
- Now returns component constructors instead of JSX elements

### 2. Added `stateIconClass` function (lines 287-294)
- Returns the appropriate CSS class string based on state
- Used in template with `<svelte:component class={...} />`

### 3. Fixed `issueIcon` function (lines 300-307)
- Changed return type from `ReturnType<typeof GitBranch> | ...` to `typeof GitBranch | typeof Cpu | typeof Package | typeof Info`
- Now returns component constructors instead of JSX elements

### 4. Added `issueIconClass` function (lines 296-298)
- Returns CSS class string for issue icons

### 5. Fixed template usage at line 512
- Before: `{stateIcon(check.state)}` (rendering JSX directly)
- After: `<svelte:component this={stateIcon(check.state)} class={stateIconClass(check.state)} />`

### 6. Fixed template usage at line 609
- Before: `<div class="flex-shrink-0 mt-0.5" class:active={issueStateClass(issue.state)}>{issueIcon(issue.type)}</div>`
- After (first fix): `<div class="flex-shrink-0 mt-0.5" class={issueStateClass(issue.state)}><svelte:component this={issueIcon(issue.type)} class={issueIconClass(issue.type)} size={12} /></div>`
- After (duplicate class fix): `<div class="flex-shrink-0 mt-0.5 {issueStateClass(issue.state)}"><svelte:component this={issueIcon(issue.type)} class={issueIconClass(issue.type)} size={12} /></div>`
  - Fixed invalid `class:active` on div → now uses combined class string
  - Fixed duplicate `class` attribute by combining static and dynamic classes
  - Uses `<svelte:component>` for dynamic component rendering

## Pattern Reference
The fix follows the pattern used in `src/renderer/src/modules/printers/PrintersPanel.svelte` where `stateIcon` returns component constructors (e.g., `CheckCircle2`, `AlertCircle`, `Loader2`) rather than JSX elements.

## Could Not Verify
- Cannot run `svelte-check` locally — CI will verify the fix on the next push
- Visual rendering of icons not verified — assumes `svelte:component` with `class` and `size` props works correctly with lucide-svelte icons

## Remaining
- CI re-run needed to confirm all errors are resolved
- If any remaining errors appear, they'll need separate fixes
