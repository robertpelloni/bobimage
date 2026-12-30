# bobimage

**BDK category library — image formats.** One category library per domain: the domain's major libraries, held as pinned reference submodules, to be combined into a unified library under the BDK program.

## Status — Dec 29, 2026

**Staging: COMPLETE** (Dec 18, 2026). This repository is a pinned reference collection — the domain's major libraries held as git submodules at live-verified pins (table below). Combining them into a unified library is the long-term BDK program; no combining work has been run.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the pinned-submodule structure is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), the library family of United Beats Technology Company (United Beats LLC). In the boblibs architecture spec (Dec 22, 2026), this collection is a Stratum-1 reference shelf. Program record: the BDK split registry, held by the BDK hub lane.

## Scope

Image format libraries: PNG, JPEG, WebP, TIFF, and OpenEXR (the HDR/EXR member the photorealistic pipeline depends on).

Boundaries: formats live here; rendering in bobgfx; processing pipelines in bobmedia. No pin appears in two of the three.

## Reference submodules (5)

| Path | Source | Pin |
|---|---|---|
| libs/libjpeg-turbo | https://github.com/libjpeg-turbo/libjpeg-turbo.git | 1c00544ba99ec151c3f4aa3c93c099f9079950cc |
| libs/libpng | https://github.com/glennrp/libpng.git | b24360e72c5de99eadd3fe9907367758682d4b83 |
| libs/libtiff | https://gitlab.com/libtiff/libtiff.git | 07327673e2ebbcdf9b23386e42c65f3fdfc316de |
| libs/libwebp | https://github.com/webmproject/libwebp.git | dafc00a56a83dccd9cb692fcfeb46b8a0165011c |
| libs/openexr | https://github.com/AcademySoftwareFoundation/openexr.git | 830a1ed207b76e76ddd9355790bf44d1f1ef2534 |

Pins were live-verified at staging (Dec 18, 2026) and are read back from this repository's live tree for this rewrite. A pin is the version: a bump is a pin change, verified the same way.

## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
