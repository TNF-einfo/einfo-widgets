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
- `build_video_basemap.py`: the video-only base map (the whole atoll), written to `basemap/video/`, not in the repo (see "Short video").
- `tuvalu-map.html` (the generated map), `article-preview.html` (a comparison of the desktop, tablet and phone widths).

## Description text
From 2026-09-30 the captions follow the hand-edited text in the "行銷討論" (marketing discussion) tab of the Google document with the location table, used word for word; where the table splits one into two paragraphs, they are merged into one paragraph on the card.
The version before that came from the six reports of the 〈吐瓦魯：海浪帶不走的家〉 feature (<https://www.e-info.org.tw/feature/36>) and wrote only what the reports had written;
the end-of-line comment on each point in `spots.py` is the node number of the source at that time. The main island Fongafale is rendered "豐阿法萊" following the reports.
The same day, the category of ⑦ TTCAP was changed from climate adaptation to Taiwan aid (the original words were "TCAP 改成台灣援助", understood as the TTCAP for Taiwan's assistance; the captions for TCap 1 and 2 say they are supported by the UN).

## Coordinate recheck (2026-09-30)
- The 12 coordinates match, digit for digit, the Google Map links in the location table (the "行銷討論" tab exported on 09-29). After the short links are expanded, ⑦⑧⑨⑫ are hand-placed points,
  and the rest are Google places; the link for ④ TCap 1 carries two sets of coordinates, the first being the country "Tuvalu" itself (-7.11, 177.65), and the map uses the second, TCap 1 itself.
- Confirmed against independent checks (OpenStreetMap plus satellite imagery): ① is on the runway, ② is 21 metres from OSM's Tuvalu Friendship Garden, ③ is 7 metres from Government of Tuvalu,
  ④⑤ are on the new land in the 2026 Sentinel-2 base map (on the 2024 Esri imagery ⑤ is still water; the new land was completed in 2025), ⑨ is within the landfill area marked in OSM,
  ⑩ is on a very narrow strip of land, ⑪ is in the shallows at the north end, ⑫ is 55 metres from Funafala village.
- Could not be confirmed independently, taken from the table: ⑥ the embassy (not marked in OSM), ⑦ TTCAP (the point is around the harbour wharf).
- ⑧ Assembly hall: the table's point is next to the Fakaifou Town Council; OSM also has a Vaiaku Falekaupule next to the government building, about 1 kilometre away.
  The reporters confirmed that the table's point (the Fakaifou one) is correct, so it is not changed.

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

## Loading speed (09-29)
The tile level was changed to pick, according to the view's zoom and the screen density, the level that is "just clear enough" (for how the generator does this, see `TILES` in `interactive-maps/README.md`),
and to connect to the tile host in advance. Measured (no cache, from Taiwan):

| View | Before | After |
|---|---|---|
| Desktop 720, ordinary screen | 70 tiles, 5.3 s | 20 tiles, 1.3 s |
| Desktop 720, Retina | 247 tiles, 15.6 s | 70 tiles, 2.6 s |
| Phone 353, 3x screen | 192 tiles, 12.0 s | 52 tiles, 1.9 s |

Before the change, each tile of the 2022-06 version also redirected first to the version it actually lives in (301), so the number of requests was twice the number of tiles.
Esri tiles cannot be stitched into one static image to speed things up (the licence does not allow it, see the previous section). The current Sentinel-2 static image takes only one request (280 KB).

## Pin and info card design (two rounds of changes on 09-29)
- Round one: the white backing of the text did not fit; the Tokyo illustrated style's white capsules and white cards looked like stickers on realistic imagery. Changed to a satellite theme,
  with the direction following the typhoon short video (dark green plus yellow), and Reuters's "Concrete and coral", which uses white-text annotations on satellite imagery.
- Round two: removed the coordinates and the line from the card to the pin, and the icons had too many outlines. Following the two guides distill and quieter in pbakaus/impeccable
  (remove outlines, shadows and glows wherever possible and keep just one effect), pins are only a solid dot plus a light shadow,
  and the point being introduced is enlarged with its place name turning yellow; the info card and title box also lost their thin borders.
- Round three: photos should not be cropped so flat (changed to 3:2, the camera's original ratio); the title box moved to the right and stacked above the legend;
  the info card can be dragged by pressing and holding, and follows when scrolling down to stay within the screen (`POPUP_FLOAT`).
- Round four: pressing the photo should also drag the card (photos get `draggable="false"`, so iOS long-press does not bring up a menu); the title box and legend also follow scrolling but cannot be dragged;
  Funafala is too far, so it is drawn in the inset map at the lower right (see the next section). Also fixed the problem where, when opening the URL directly with a window shorter than 1080, the top edge of the map was cut off.
- Round five: added zoom, pressing and holding on desktop and a two-finger pinch on a phone, and after release it waits 1.5 seconds and then springs back to the original size
  (only the base map is enlarged, with pins and names staying at their size and following by position; the first version enlarged the text too, and the text blurred);
  phones and tablets also show the title (one size smaller, with the legend still hidden); the phone info card was enlarged from 40% to 50% width. The inset map is left for now, staying at the lower right.
  Also fixed the problem of pins being drawn off after switching to the Sentinel-2 static image (the icon anchor looked only at `TILES`, fell back to the anchor of the illustrated-style water-drop pin, and the whole row was 13px too high).
- Dragging to move after zooming (09-29): on a phone, one finger drags after zooming; it cannot be dragged beyond the map boundary, and on release it still waits 1.5 seconds before springing back. Without zoom, one finger still scrolls the article.
- Later the desktop zoom was removed, leaving only the touch (phone, tablet) pinch zoom; the desktop press-and-hold version is at `8ebbddb`. The phone title was enlarged by one size (16 to 19px).
- On release or manual zoom-out the view jumped back to where it had been zoomed, so it was changed to zoom in place: the map under the pinched point stays between the two fingers
  (before the change the zoom centre was fixed at the position of the first pinch); the wait after release was changed from 1.5 seconds to 0.5 seconds.
- After zooming and dragging to somewhere off screen, releasing and springing back returned to the original section (the page had not scrolled, so what you see after the spring-back is naturally the original section).
  First changed to "while zoomed you can only move within the visible section", which went the wrong way round (`707cdd0`); changed to scrolling the page along when springing back:
  the piece of map in the middle of the screen is still in the middle after springing back, stopping where it was moved. It uses `scrollIntoView`, which can scroll the outer page even from an iframe embedded in an article.
- The name of the Friendship Garden (②) is fixed to the left of the pin (09-29: on the right it was blocked), using the spot's `"label": "left"`.
- The inset map fades out during zoom (found on 09-29: after zooming and moving, place names ran onto the inset map, pins were covered by it, and dragging on it did not work), and reappears after the spring-back.
- During the carousel the page scrolls along to the point being introduced (09-29): it does not scroll while the reader is pressing, scrolling or zooming, and scrolls only 0.5 seconds after release; when the map shows less than 60% of the screen
  (embedded in an article, with the reader reading text) it does not scroll. When the URL is opened directly, it settles on the first point (the southern cluster) as soon as it loads, without first resting at the north end and then sliding down;
  embedded in an article, it does not jump on load but follows only after the reader scrolls to the map and stops. The phone info card defaults to the bottom edge, and when it would cover a pin or name it moves up,
  with the point being introduced heavily penalised and almost never covered; if the reader has dragged the card it stays where they put it.
- 09-30 (after looking at the test site's feature page): the page scrolling along during the carousel was removed (no need to scroll automatically to find a position); the name of the Friendship Garden was moved up 8px (`label_dy`),
  because at phone width it overlapped TCap 2 by about 7px.
- The phone info card now defaults to the lower left of the visible section (09-29), and when scrolled to the bottom it stops above the attribution; desktop and tablet stay in the middle as before.
  When scrolled to the very bottom it covers the names of TCap 1, Government Building and TCap 2, and the card can be dragged away.
- Category colours: yellow, coral red, off-white and sky blue, which stand out against the blue sea, the teal-green lagoon and the green vegetation; pin numbers are always dark green text (contrast all above 6:1).
- Design reference list: the parent folder's `logs/tuvalu-design-refs/design-refs-20260929.md` (local).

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

## Short video (2026-09-30)
Shot with the Tokyo video's safe zone: 1080×1920, with 12% top, 15% bottom and 9% left and right left empty (the social platforms' interface covers them), and no outlines drawn.
The camera is the same as Tokyo's: wide establishing shot → close in on ① → each point in turn up to ⑫ → pull back to the wide shot, 2 seconds per point, about 50 seconds in all.
```
python interactive-maps/tuvalu/build_video_basemap.py   # video-only base map (the whole atoll), skipped if it exists; needs network
cd interactive-maps/video        # run npm ci first time; needs Chrome and ffmpeg
node make_video.mjs --map ../tuvalu/tuvalu-map.html --zoom 16 --estab-out 0.65 --height 1920 \
  --image ../tuvalu/basemap/video/s2_20260105_atoll_2x.webp
```
The result is in `video/out/tuvalu_1080x1920.mp4`, not in the repo. Add `--preview` to output only the wide shot, each point's close-up and the midpoint of each fly-over as PNGs, to check the composition first.
How it differs from the Tokyo video:
- The cards, title and place names follow this map's satellite theme: dark borderless cards, full-width photos, white text with outlines, the point being introduced enlarged and its name turning yellow.
- The eight points at the south end are too dense, so the place names are laid out in two sets, wide shot and close-up, sliding between the two sets while zooming: laid out for the wide shot only, "Government Building" sticks right next to ① in the close-up.
  The wide-shot set stacks the south-end names into two columns, left and right, and the penalty for being mistaken for the wrong point is the heaviest; the Friendship Garden on the left of the wide shot sticks to ⑤ or ③ however it is placed, so it is placed lower right, and in the close-up stays on the left as before.
  The second version hid the names that did not fit in the wide shot first, and as a result some place names disappeared, so it was changed to what it is now.
- ⑧→⑨ are about 6.5 kilometres apart (2897px at close-up zoom, against 1344px for Tokyo's longest leg), and mid-pan the camera first pulls out and then pushes in, so it does not feel like a whip pan.
- ⑫ Funafala: the camera flies straight to it (from 09-30, video version only), while the interactive map still draws it in the inset at the lower right.
  The video version also draws its pin on the main map, with the base map replaced by the whole atoll cut by `build_video_basemap.py` (the same scene, 2026-01-05, upscaled by two and sharpened the same way,
  differing from the main map by only 2 to 3 levels on average where they overlap), not in the repo. ⑪→⑫ is about 22 kilometres, and midway it pulls out until the whole atoll can be seen and then pushes in, 3.1 seconds;
  the final pull back from ⑫ to the wide shot is the same, 2.5 seconds. During the fly-over the info card and place names are first put away. The inset does not appear in the video.
- In this scene there is a cumulus cloud over the southern half of the atoll: it enters the frame during the fly-over, and above and to the right of the Funafala close-up there is also cloud, though the island itself is not covered.
- The close-up is zoom 16, and one 10-metre pixel is enlarged to about 4 screen pixels, so the blur shows, about the same as pinch-zooming to the maximum on the map.
- The Copernicus attribution is enlarged to 17px and kept at the lower right (the licence condition requires it to be readable); that is outside the lower safe zone and may be covered by the platform's interface.

## Data sources and licences
- Satellite imagery: Contains modified Copernicus Sentinel data 2026 (Sentinel-2, 2026-01-05; cropped, reprojected, upscaled and sharpened, attributed per the Copernicus legal notice).
  When switching back to Esri: Imagery © Esri, Vantor, Earthstar Geographics, and the GIS User Community (the conditions for use on a news site are in the "Base map" section).
- Islands and reef (inset map and illustrated base map): © OpenStreetMap contributors (ODbL).
- Description text: adapted from the Environmental Information Center's feature reports 〈吐瓦魯：海浪帶不走的家〉.
- Location coordinates: Google Maps links compiled by the reporting team, taking each place's own coordinates.
- Photos: Environmental Information Center, all rights reserved; do not reuse without consent.
