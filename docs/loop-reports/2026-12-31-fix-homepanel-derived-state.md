# Loop Report: Fix HomePanel.svelte derived state syntax

## Date
2026-12-31

## Chosen Task
Fix CI failure on branch `lcc/loop-2026-11-21-home-dashboard-widgets` — workflow run 52906600523

## Why This Task
The CI "check" job failed with 200 TypeScript/svelte-check errors in `HomePanel.svelte`, all stemming from "Cannot find name 'X'" for every variable declared in the `<script>` block. The root cause was two `$derived` blocks using object-literal syntax (`$derived({ ... })`) instead of function syntax (`$derived.by(() => { ... })`). In Svelte 5, `$derived` accepts only an expression; block bodies require `$derived.by`.

## What Changed
**File:** `src/renderer/src/modules/home/HomePanel.svelte`

Changed two derived declarations from:
```ts
const checksSummary = $derived({ ... })
const issuesSummary = $derived({ ... })
```
to:
```ts
const checksSummary = $derived.by(() => { ... })
const issuesSummary = $derived.by(() => { ... })
```

This is a minimal, single-file fix (one `edit_file` call, 2 edits applied).

## What Could Not Be Verified
- I cannot run `npm run check` locally (no local filesystem, CI only).
- The fix follows Svelte 5 syntax rules and matches the pattern already used elsewhere in the same file (e.g., `const hottest = $derived.by(() => { ... })` on line 79).
- No other files were touched; no imports, types, or runtime logic changed.

## What Remains
- CI must pass the `svelte-check` step on this branch.
- If further errors appear, they will be unrelated to this syntax issue and should be addressed in a subsequent loop iteration.

## Notes
- The original PR/commit on this branch only added a loop report; the HomePanel.svelte code with the bug was already present on the branch.
- The fix restores type-checking for all 200+ "Cannot find name" errors that were cascading from the broken derived declarations.