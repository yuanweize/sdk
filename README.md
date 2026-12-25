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
