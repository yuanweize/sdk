# Sport theme – review evidence

Original independent implementation responding to growcivic’s NBTFoundry SDK #5 and Manager #22 proposals; no attached patch reused.

Before/after images are real SDK gallery renders of the same scenes at 1280×480 (resized with captions only), not mockups or real-vehicle photos.

SDK base: 6bf712aba4cfa9f89ef8bca97689252efa778aff; patch: 2e28211f98a9a75e34391b8062b70b222c6aaaf0.

- 18 SDK UI test suites and focused UI performance checks passed.
- 1152 legacy BMW/MINI/Supra gallery digests unchanged; 624 Sport frames rendered across 13 SDK languages, three display sizes and 16 pages.
- SDK UI and SDK static target libraries built for armle-v7 and x86 with NBT toolchain 1.6.0.
- Full SDK test blocked on arm64 host by existing fake_kd.c MAP_32BIT requirement. No full QNX Manager or real-car testing.
- Manager focused theme-test, ui-test, redraw-test passed. Manager SDK pin must be advanced only after SDK acceptance.
- Mobile 61 suites / 641 tests passed; typecheck completed.

Manager and mobile integration patches are review-only; their independent commits do not change the pinned SDK until its upstream revision exists.

Actual Manager desktop simulator start screen (mock app fixture; no real-car data): [BMW](manager-bmw.png) / [Sport](manager-sport.png).

## Revised Sport cockpit (v2)

- [BMW vs current Sport](sport-theme-v2-before-after.png) and [Sport v1 vs v2](sport-v1-v2-grid.png). The original first-pass comparison is retained.
- [Actual Manager simulator v2](manager-sport-v2.png): recognizable pictograms for apps without artwork, independently drawn and generated from source, with existing packaged app artwork preserved.
- The new header signature uses light blue, deep blue and red; focus gradient, card spacing, restrained outlines and tab shape refined. No official marks.
- Revalidated: 18 UI suites, UI perf within budgets, 1,152 unchanged legacy digests, 624 Sport renders (13 locales, 3 display sizes, 16 pages), armle-v7 and x86 SDK static target libraries, Manager three focused tests, mobile 61 suites / 641 tests and typecheck. Full SDK test still blocked by ARM64 host MAP_32BIT; no physical validation.

## Final visual polish (v3)

- [BMW vs current Sport](sport-theme-v3-before-after.png), [Sport v2 vs v3](sport-v2-v3.png), [actual Manager desktop simulator v3](manager-sport-v3.png).
- Aligned tiles with the title and right-side controls; removed redundant inactive tile and segment outlines; softened list rules and reserved strong outlines for the focused dialog answer. Kept the original pictograms, three-colour signature, visible focus, running status and existing behaviour.
- Revalidated 18 SDK UI suites, 1,152 unchanged legacy digests, 624 Sport renders (13 locales, 3 display sizes, 16 pages), UI performance, armle-v7 and x86 target libraries, Manager theme/UI/redraw tests. Mobile palette/protocol unchanged from v2; its previous 61 suites / 641 tests and typecheck remain applicable. Full SDK test still blocked by ARM64 host MAP_32BIT; no real-car or QNX runtime claim.
