# tokyo-map-stable — Tokyo disaster-prevention and ecology alternative travel map (**current delivery version**)

**English** | [繁體中文](README.zh-TW.md)

**The place-name labels are placed by hand and do not overlap.** This is the version actually used in the Environmental Information Center (e-info) article
[node/243698](https://e-info.org.tw/node/243698).
Origin: retrieved unchanged from commit `8fcb50e`.

- `tokyo-bousai-map.html`: the map itself. **Use this file to embed in an article** (get the embed code from
  <https://tnf-einfo.github.io/einfo-widgets/> with the "copy embed code" button).
- `article-preview.html`: a preview page for the three breakpoints (720, 528, 352.8).
  ⚠️ The "copy full embed code" button on this page is the old approach: it uses `fetch` to get the map file and only works when opened under the local review app;
  **use the copy button on the home page above instead**, not the one here.

## Why this version is kept as the delivery version

The auto-layout in `template/gen_map.py` can already handle any city, but label positions are computed by the program and
**differ** from this hand-placed version; see `../tokyo-autolayout-test/`. Decided on 2026-08-25:
**publish the hand-tuned version**, and mark the auto-layout copy as a test, not yet for publishing.

The price of the hand-tuned version is that it **cannot be regenerated** (the label positions are not in `spots.py`; they are written directly into the output HTML),
so changing the content means editing this file by hand, or switching to the auto-layout route.

## What was changed

- **2026-08-25**: removed `loading="lazy"` from the photos on the info cards (this one attribute only).
  The cards rotate, and each round inserts a new `<img>`; the lazy-loading intersection observer
  could not tell that it was visible, so the photo flashed in and out and measured `naturalWidth 0`.
  This file cannot be regenerated, so the edit was made in place by hand; the same fix was made in `gen_map.py`.
