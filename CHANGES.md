# Fixes applied to this project

This copy of the repo had several bugs that prevented it from building or
working correctly. Here's everything that was fixed:

## Build-breaking bugs
1. **`tsconfig.node.json` was corrupted** — it contained literal `\n` and
   `\"` escape sequences instead of real newlines/quotes (i.e. the file was
   not valid JSON at all). Rewritten with correct JSON.
2. **`src/main.tsx` had the same corruption** — the entire file was one line
   with literal `\n` sequences instead of real line breaks, which made the
   TypeScript/JSX parser fail immediately. Rewritten correctly.

## TypeScript strict-mode errors (project would not `tsc --noEmit` clean)
3. Removed several unused imports/variables (`profile` in Dashboard was
   fixed by actually using it — see below — rather than deleting it).
4. `ImageClassifier.dispose()` called `this.model.dispose()`, but the public
   `MobileNet` type from `@tensorflow-models/mobilenet` doesn't expose a
   `dispose` method — this would have failed at compile time. Changed to
   just drop the reference (no explicit tensor cleanup available via the
   public API).
5. `AnalyticsData.wasteByMaterial` was initialized as `{}`, which doesn't
   satisfy `Record<MaterialType, number>` (needs all 9 material keys).
   Fixed to initialize every key to 0.
6. Fixed a null-narrowing issue in `updateAnalytics` by using
   `existing ?? { ...defaults }` instead of a reassigned `let`.

## Functional bugs (compiled fine, but didn't actually work)
7. **Eco points / level never updated.** `Dashboard` called `addItem()` from
   `useWasteHistory` (updates the history/analytics store) but never called
   `addWasteItem()` from `useUserProfile` (the hook that actually holds
   `totalEcoPoints`). The header's Level/Eco Points/CO2 stats were reading
   from a value that never changed after the initial load. Fixed by calling
   both on save.
8. **Badges were never unlocked.** `EcoPointsEngine.checkBadges()` and
   `useUserProfile.addBadge()` both existed and worked, but nothing in the
   UI ever called them. Wired `checkBadges()` into the save flow, and added
   a "Badges Earned" section to the Stats tab so unlocked badges are
   actually visible.
9. **Object classification almost always fell back to generic advice.**
   `getWasteClassification()` did an *exact string match* between the
   MobileNet-returned label and the database keys (e.g. `'plastic bottle'`).
   But MobileNet returns specific ImageNet-1000 labels like `"water bottle"`,
   `"cellular telephone"`, `"laptop"`, `"beer bottle"` — none of which equal
   the database keys exactly. In practice this meant nearly every real photo
   would hit the generic "dispose" fallback rather than real guidance. Added
   an alias map (~60 common ImageNet label variants → the closest database
   key) plus a fuzzy substring fallback, so realistic photos actually
   resolve to the right category. Also broadened `getMaterialType()`'s
   keyword matching for the same reason (e.g. `"laptop"` didn't match
   `"computer"` before).
10. Upload button could be clicked before the MobileNet model finished
    loading, silently failing. Added a "Loading vision model…" state that
    disables upload until the model is ready.

## Verified after fixes
- `npm run type-check` → clean, no errors
- `npm run build` → succeeds, produces a working `dist/` bundle
