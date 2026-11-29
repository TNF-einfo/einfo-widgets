# tuvalu — Tuvalu, Funafuti interactive map

**English** | [繁體中文](README.zh-TW.md)

A tall interactive map for the Environmental Information Center (e-info) reporting on Tuvalu, with a wide version (`wide/`). Made on 2026-09-29 and finalised on 09-30, both versions:
the home page dropped "under testing" and gained copyable embed codes for both. The same day it went onto the live site in the feature 〈吐瓦魯：海浪帶不走的家〉 ("Tuvalu: the home the waves cannot take away") <https://www.e-info.org.tw/feature/36>:
the wide version's block is embedded (switching to the tall version at 700px and narrower), and the credits list was moved into the same embed code, above the map (for how, and how to restore it, see HANDOFF §0 of einfo-cms-mcp).
On 09-30 the description text was replaced with hand-edited captions; only one category was changed, TTCAP.

On 09-30 the title was changed from "吐瓦魯・富納富提" to "吐瓦魯，富納富提" (the middle dot has no clear meaning, and a country name followed by its capital usually takes a comma, as in "義大利，米蘭"),
and the yellow text "環境資訊中心" above the title was replaced with e-info's white logo (`LOGO`; e-info uses the logo throughout); the tall version, the wide version and the short video were all changed.

## Files
- `spots.py`: 12 locations, categories, photos, description text. To change content, change only this file.
- `build_land.py`: fetches the islands and reef of Funafuti atoll and writes them to `boundaries/land.geojson` and `boundaries/reef.geojson` (for the illustrated base map).
- `photos/`: 12 photos, scaled to 800px wide, without EXIF.
- `basemap/`: the static Sentinel-2 base map (see "Base map").
- `build_video_basemap.py`: the video-only base map (the whole atoll), written to `basemap/video/`, not in the repo.
- `tuvalu-map.html` (the generated map), `article-preview.html` (a comparison of the desktop, tablet and phone widths).

## Base map
- **Current: the single Sentinel-2 scene of 2026-01-05 (`basemap/s2_20260105_2x.webp`)**, the 10-metre imagery upscaled by two and sharpened into a static Web Mercator image,
  covering lon 179.14–179.24, lat -8.575 to -8.415, laid on with the `IMAGE` setting (one request, 280 KB). The TCAP new land is visible and the colour tone is consistent across the image;
  it is softer than Esri when zoomed in. The imagery is output by Planetary Computer's rendering API, and the scene selection and comparison images are in the parent folder's `logs/tuvalu-design-refs/s2/`.
  After looking at the comparison images the sharpened version was tried, and after trying it was settled on (09-29 20:43).
- Removing `IMAGE` from `spots.py` goes back to the Esri Wayback 2024-11-18 version (#49849): high resolution, and the TCAP 1 new land is visible,
  but there is cloud over the northern lagoon, and in the middle of the sea there is a large grey patch of mosaic seams (also in the 2024-12 and 2026 versions).
- The history (changed five times on the same day, 09-29):
  1. Latest Esri version: a grey band at the south end and dark patches left and right, which are seams in the imagery of this area itself, present at other zoom levels too.
  2. From four comparison images, the Sentinel-2 cloud-free mosaic 2024 (EOX) was chosen: uniform across the image, but at 10-metre resolution the base map is too blurry.
  3. Scanned 25 Wayback versions (10 different images, screenshots in the parent folder's `logs/tuvalu-design-refs/`) and used the cleanest, the 2022-06 version (#44710):
     no cloud, no grey band, but it was taken before TCAP 1 started (2022-12), so the new land cannot be seen. The 2024-03 version has cloud, and the 2024-12 and 2026 versions have large mosaic seams.
  4. Accepted cloud on the Esri imagery and used the 2024-11 version, in which the TCAP 1 new land is complete. To return to the 2022-06 version, change `49849` in the URL in `spots.py` back to `44710`
     and the attribution date back to 2022-06-08 (each tile in that version redirects once first, so it loads more slowly).
  5. After checking the licence (see the next point), from the Sentinel-2 and Esri comparison images the sharpened Sentinel-2 was chosen.
- ⚠ **Licence** (checked 09-29; the original text and sources are in the parent folder's `logs/tuvalu-design-refs/license/license-findings.md`): Esri tiles may not be saved as files by oneself,
  screenshots used in a press release need an application to Esri first, and there is no exemption for non-profits; streaming the tiles directly without logging in to an account, as is done now, is not clearly covered by the terms and needs a question to Esri.
  Sentinel-2 may be redistributed, with the attribution "Contains modified Copernicus Sentinel data [year]". To be settled before publishing.
- The attribution follows the current wording on the Esri layer (Maxar has been renamed Vantor).
- Earlier versions are in git history: the Sentinel-2 version (`800cae8`), the latest Esri version (`d6d7516`), the illustrated comparison file (`6fd3fdf`).
  Removing `TILES` goes back to the illustrated island outlines plus reef (administrative boundaries are not used, because Funafuti's administrative polygon encloses the whole lagoon).

## How it differs from the Tokyo map
- Fixed height of 1080px, with the width following the article column width (`HEIGHT`). On a phone it is taller than the screen, and readers scroll down to see it, so the scale does not shrink.
- The info card is fixed at the middle of the left side, which is the blank area of the lagoon (`POPUP_SIDE`), so it does not crowd the cluster of points at the south end.
- Funafala is about 16 kilometres from the main island, and framing it would shrink the main island until the points overlap, so it is set to `offmap` and drawn on the inset map (`INSET`) at the lower right:
  the reef and islands of the whole Funafuti atoll (those two geojson files in `boundaries/`), where the white frame is the main map's extent, and clicking ⑫ still opens its info card.
  It was originally drawn at the lower left of the main map with the text "↙ 富納法拉 16 公里" (Funafala, 16 km); on 09-29 this was changed because it was too far.

## Embedding
On the home page <https://tnf-einfo.github.io/einfo-widgets/> the tall and wide versions each have a "copy embed code" button (added 09-30), and what it copies is the two blocks here and in the "wide version" section.
The size differs from the Tokyo map: the frame uses a fixed height and not `aspect-ratio`. The outermost element keeps no top or bottom margin (09-30): e-info's embed frame has its own 32px,
and adding another layer would leave about 64px above and below the map.

```html
<div style="max-width:720px;margin:0 auto">
  <div style="position:relative;height:1080px">
    <iframe src="https://tnf-einfo.github.io/einfo-widgets/interactive-maps/tuvalu/tuvalu-map.html"
            title="吐瓦魯，富納富提" loading="lazy" allowfullscreen
            style="position:absolute;inset:0;width:100%;height:100%;border:0;border-radius:16px">
    </iframe>
  </div>
</div>
```

## Regenerating
```
python interactive-maps/tuvalu/build_land.py        # base map; needs network, skipped if it exists, add --force to fetch again
python interactive-maps/template/gen_map.py tuvalu   # reads spots.py and produces the map
```

## Wide version (`wide/`, 2026-09-30)
After looking at the test site's feature page, we wanted to try embedding a wide one in the feature, so this version was made. The main island is about 9 kilometres from north to south and under 3 kilometres from east to west,
and laid out with north up in a banner it shrinks to a strip, with the points at the south end crowded together, so the whole map was rotated 90 degrees clockwise: the island lies sideways, north points right (a north arrow is drawn at the lower left), the lagoon is at the top and the open sea at the bottom.
- Locations and descriptions are read from the tall version's `spots.py`, so changing the tall version changes this one too; the coordinates, base map and inset outline are converted by `rot()` in `wide/spots.py` into rotated longitude and latitude,
  and the generator does not know about the rotation. The tall version's hand-tuned name positions (`label`) do not apply once rotated, so they were removed and left to automatic placement; the lagoon's place name was moved separately (the converted position would be covered by the legend).
- Layout: 720×480, the info card changed to the horizontal form with the photo on the left (`CARD = "row"`) and placed at the upper left over the lagoon, the title and legend at the upper right, the inset map at the lower right.
  200px is left at the top for them (`FIT_PAD`), only 20 to 30px at the right; 76px at the left, so the Friendship Garden fits in the open sea to the left of ②.
  The info card can be dragged away by pressing and holding (09-30: the wide version's card could not be dragged at first; `POPUP_FLOAT = "top"`, still defaulting to the upper left),
  and the whole card was scaled to 4/5 (09-30), 352×184 on desktop and 333×146 on tablet (when it is the Friendship Garden's turn).
- Trade-off: the scale is only 67% of the tall version's, the seven points at the south end are crowded together, and the edges of the ⑧ and ⑥ pins touch. At phone width (350px) it would be crowded into a clump, so when embedding switch back to the tall version, see the embed code below.
- The names at the south end (changed four times on 09-30): in the first version, desktop hid Assembly Hall and Friendship Garden, and tablet hid Government Building and Friendship Garden (leaving only the numbers), and the hidden names needed to be shown.
  Shrinking the font size was tried (16px down to 11px still hid the same two), and did not help; the problem is that the four pins ②③④① are crowded into about 60×25px, so a name placed on any side of its pin overlaps someone else.
  1. Names that do not fit look for open space further out and pull a thin white line back to the pin (`07c5951`): the thin line was not adopted.
  2. Hidden normally, shown only on their turn (`63a859e`): when shown, the overlapped Government Building fades out, but once ② and ③ overlap, Government Building disappears.
  3. On their turn they find open space elsewhere to appear (`1008c59`): the Friendship Garden's name still vanishes, and the next step was to place the names farther out.
  4. Now: names that do not fit are shown normally in nearby open space a little further away (rules in `interactive-maps/README.md`), and diagonally placed names sit close to the pin;
     the 76px of left margin lets Friendship Garden sit to the left of ②. Desktop and tablet are laid out the same way: on the lagoon side from top to bottom TCap 2, Government Building, TCap 1, Assembly Hall,
     and on the open-sea side Friendship Garden, International Airport, Embassy, in the same order as the pins. Government Building is slightly farther from ③ (upper right of ③, above TCap 1).
  The tablet place-name size was changed from 16px back to 14px, the same as desktop (the tablet scale is smaller than desktop, so the text came out larger).
```
python interactive-maps/tuvalu/wide/build_wide.py        # the rotated base map and inset outline; skipped if they exist, add --force to redo
python interactive-maps/template/gen_map.py tuvalu/wide  # produces wide/tuvalu-map-wide.html
```
Embed code (switching back to the tall version at 700px and narrower; the hidden iframe has `loading="lazy"` and is not loaded):
```html
<style>.tv-wide{display:block}.tv-tall{display:none}@media (max-width:700px){.tv-wide{display:none}.tv-tall{display:block}}</style>
<div class="tv-wide">
<div style="max-width:720px;margin:0 auto">
  <div style="position:relative;aspect-ratio:720/480">
    <iframe src="https://tnf-einfo.github.io/einfo-widgets/interactive-maps/tuvalu/wide/tuvalu-map-wide.html"
            title="吐瓦魯，富納富提" loading="lazy" allowfullscreen
            style="position:absolute;inset:0;width:100%;height:100%;border:0;border-radius:16px">
    </iframe>
  </div>
</div>
</div>
<div class="tv-tall">
<div style="max-width:720px;margin:0 auto">
  <div style="position:relative;height:1080px">
    <iframe src="https://tnf-einfo.github.io/einfo-widgets/interactive-maps/tuvalu/tuvalu-map.html"
            title="吐瓦魯，富納富提" loading="lazy" allowfullscreen
            style="position:absolute;inset:0;width:100%;height:100%;border:0;border-radius:16px">
    </iframe>
  </div>
</div>
</div>
```

## Data sources and licences
- Satellite imagery: Contains modified Copernicus Sentinel data 2026 (Sentinel-2, 2026-01-05; cropped, reprojected, upscaled and sharpened, attributed per the Copernicus legal notice).
  When switching back to Esri: Imagery © Esri, Vantor, Earthstar Geographics, and the GIS User Community (the conditions for use on a news site are in the "Base map" section).
- Islands and reef (inset map and illustrated base map): © OpenStreetMap contributors (ODbL).
- Description text: adapted from the Environmental Information Center's feature reports 〈吐瓦魯：海浪帶不走的家〉.
- Location coordinates: Google Maps links compiled by the reporting team, taking each place's own coordinates.
- Photos: Environmental Information Center, all rights reserved; do not reuse without consent.
