# bobimage

**bobimage — the image format libraries category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/libpng | glennrp/libpng | b24360e72c5de99eadd3fe9907367758682d4b83 |
| libs/libjpeg-turbo | libjpeg-turbo/libjpeg-turbo | 1c00544ba99ec151c3f4aa3c93c099f9079950cc |
| libs/libwebp | webmproject/libwebp | dafc00a56a83dccd9cb692fcfeb46b8a0165011c |
| libs/libtiff | https://gitlab.com/libtiff/libtiff.git | 07327673e2ebbcdf9b23386e42c65f3fdfc316de |
| libs/openexr | AcademySoftwareFoundation/openexr | 830a1ed207b76e76ddd9355790bf44d1f1ef2534 |

Boundary (registry §8.5): image FORMAT libraries live here. Rendering belongs to bobgfx, processing pipelines to bobmedia, compression codecs to bobcodec — no duplicate pins across the four. libtiff has no GitHub home; pinned at its canonical GitLab (gitlab.com/libtiff).
