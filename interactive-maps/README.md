# interactive-maps — embeddable interactive maps (any city)

**English** | [繁體中文](README.zh-TW.md)

**Embeddable interactive maps** in the style of the Environmental Information Center (e-info) (a single self-contained HTML file, no map tiles = no roads, only administrative boundaries plus water).
In an instance folder you write "places plus descriptions", and one command produces the map: boundaries are fetched automatically and labels placed automatically.

> **Which one is the delivery version**: for publishing use **`tokyo-map-stable/`** (labels placed by hand, and article node/243698 is this version).
> `tokyo-autolayout-test/` is the auto-layout test; its positions differ from the hand-tuned version, and **it should not be used for publishing yet**
> (decided 2026-08-25).

## Structure
```
interactive-maps/
  template/               engine (reusable)
    gen_map.py            generator: reads {instance}/spots.py → fills in coordinates → fetches boundaries → places labels automatically → produces the map plus the article preview
    fetch_boundaries.py   boundary fetching for any city (Nominatim for locating + Overpass for administrative boundaries + osm2geojson to assemble polygons)
    article_preview.tpl.html  article preview template (map embedded as base64, copy button decodes locally)
    build_*.py / verify_map.py / render_labels.py   old tools (Tokyo boundary sources / Python self-checks)
  tokyo-map-stable/       ★ delivery version: hand-tuned labels, cannot be regenerated (labels are written into the output HTML, not in spots.py)
  tokyo-autolayout-test/  auto-layout test = an instance of the generator (hand-tuned three-level boundaries plus a hand-listed set of place names, with BOUNDARIES set so nothing is fetched automatically); not listed on the home page (taken out 09-30)
    spots.py             ★ edit only this: TITLE/MARK + CAT categories + SPOTS (place names / descriptions; coordinates optional → geocoded automatically)
    boundaries/          cached here after automatic fetching (land/subdiv.geojson + places.json + geocode.json)
    <MAP_FILE> + article-preview.html   ← generated
  tuvalu/                 Tuvalu, Funafuti: tall, atoll base map, uses the optional settings below
    coast/                coastline change: satellite images of five dates with caption cards (a standalone page, not via gen_map, see that folder's README)
  assets/                 shared image files (e-info logo)
    wide/                 the wide version of the same content (the whole map rotated 90 degrees), instance name `tuvalu/wide`
  video/                  map → vertical short video (see the parent README for why it is not moved to data-shorts)
```

## Starting a map for a new city (for colleagues / a future MCP)
1. Create a `<yourcity>/` folder containing only one `spots.py`: `TITLE`, `MAP_FILE`, `CAT`, `SPOTS`
   (each spot gives a `zh` name plus `desc` plus `cat`; `lat`/`lng` can be omitted → geocoded automatically, or give `geo` as a query string).
   **Do not** set `BOUNDARIES` (only when it is left empty are the administrative boundaries of the area fetched automatically).
   > A ready-made template: there used to be a `demo-kaohsiung/` (no `BOUNDARIES`, boundaries fetched automatically, proving that any city works),
   > removed from this public repo on 2026-08-25. To copy it, it is still in git history
   > (`git log --diff-filter=D -- interactive-maps/demo-kaohsiung`), and also in the git history of `gassao1998/einfo-scratch` (private),
   > where `tokyo-bousai-map/` was deleted on 2026-11-07.
   > Note: **do not** copy `tokyo-autolayout-test/` as a template; that instance sets `BOUNDARIES` and does not fetch boundaries automatically.
2. `python template/gen_map.py <yourcity>` → the first run fetches boundaries (needs network, cached into boundaries/), and afterwards it can be rerun offline.
3. Get the embed code from <https://tnf-einfo.github.io/einfo-widgets/> with "copy embed code" (the size rules are fixed; do not change them yourself).
> ⚠ If all the sights in a city are **crowded into a very small area**, the popup may cover a few pins at the phone and tablet breakpoints (desktop is unaffected); where the sights are spread across the whole city (like Tokyo), every breakpoint is clean.

### Optional settings (in `spots.py`; if unset, the Tokyo defaults apply)
- `HEIGHT`: a fixed frame height (px), with the width following the article column width. For tall maps: on a phone it is just as tall and readers scroll down to see it, and the whole map does not shrink.
  When it is set, the embed code's frame must use `height:<HEIGHT>px` and not `aspect-ratio` (see `tuvalu/README.md`).
- `ASPECT`: a fixed ratio, default `720/476`.
- `UNDERLAY`: a fill layer drawn under the land (a geojson in `boundaries/`), for example the reef flat of an atoll.
- `TILES`: `{"url", "attribution", "maxNativeZoom"}`, to use a tile base map (for example satellite imagery). An optional `filter` (a CSS filter string, for colour grading the imagery).
  The page works out which tile level to fetch: one tile pixel maps to 1 to 2 physical screen pixels, with Retina counted up to 2x (since 09-29; before that `zoomOffset`, `tileSize` and
  `detectRetina` fixed the fetch at one or two levels higher, and Tuvalu on a Retina screen loaded 247 tiles, now 70). The page head first connects to the tile host (preconnect).
- `IMAGE`: `{"url", "bounds": [[south, west], [north, east]], "attribution"}`, to use a single geo-aligned static image as the base map (Web Mercator projection,
  stretching to the four corners lines it up), loaded in one request. When it is set `TILES` is not used, and the rest switches to the satellite theme the same way as `TILES`.
  In the satellite theme the title box is stacked above the legend, both aligned right.
  When it is set the vector land is not drawn, boundaries are not fetched, the paper texture is removed, and it switches to the "satellite theme" (the CSS is all under `.frame.tiles`, so illustrated-style maps are unaffected):
  the colours are taken from the e-info typhoon short video (dark green plus yellow `#f0b429`); every outline that can be removed is removed: pins are only a 20px solid dot plus a light shadow,
  place names are white text with a dark outline and no backing, and info cards and title boxes are separated only by shadow; the point being introduced is enlarged and its name turns yellow;
  the info card's photo is full width and the title uses Source Han Serif (Google Fonts with `text=` loads only the characters used). The tile licence must be checked by yourself (see `tuvalu/README.md`).
  The satellite theme also has "zoom" (touch only; desktop does not zoom): a two-finger pinch up to 4x, zooming in place (the pinched point stays between the two fingers);
  while zoomed, a one-finger drag moves the view, and cannot drag past the map's edge; after release it waits 0.5 seconds before springing back, and pinching or dragging again before the spring-back continues from the current state.
  On spring-back the page scrolls along (`scrollIntoView`, which can scroll the outer page even from within an iframe), so the piece of map in the middle of the screen is still in the middle after springing back, and a tall map does not jump back to the section where it was first zoomed.
  While zoomed, the inset map (`INSET`) fades out and does not take touch, and reappears after the spring-back (otherwise the enlarged place names would overlap it and could not be dragged over it).
  The desktop press-and-hold zoom is kept in git history `8ebbddb`.
  Only the base map (tiles, image) is enlarged with CSS scale, while pins and names are not enlarged and only move to follow the enlarged positions (so the text does not blur); Leaflet's zoom level is not touched, so labels need not be rearranged after springing back.
  Whether the satellite theme applies is always decided by `TILES` or `IMAGE` (`SAT` in JS); looking at `TILES` alone would put the pin anchors of an `IMAGE` base map out of place.
  Phone and tablet breakpoints also show the title (one size smaller) with the legend still hidden; the phone info card is half the width.

One more rule for pin names: a name that is closer to another pin than to its own is heavily penalised (the reader would misread whose name it is), so it is placed on the other side.
Adding `"label": "right"` / `"up"` / `"left"` / `"down"` to a spot fixes it to that side and also keeps it from being hidden (for names that need a manually specified position, for example the Friendship Garden in Tuvalu);
adding `"label_dy"` (px, negative = up) as well allows a fine adjustment up or down on that side.
- `POPUP_SIDE`: `"left"` / `"right"`, fixes the info card at the middle of that side; if unset, the corner with the fewest pins is picked automatically.
- `POPUP_FLOAT`: when `True` the info card can be dragged by pressing and holding (on the photo too), and when the article scrolls down it stays at the exact middle of the "visible section" of the map (once dragged, the offset is kept);
  the title box plus legend also stay at the top edge of the visible section but cannot be dragged. On the phone breakpoint (≤527.98px) the info card instead sticks to the bottom edge of the visible section, and never covers the attribution;
  if it would cover a pin or name it moves up to where it does not (the point being introduced heavily penalised), and if the reader has dragged it, it stays where they put it.
  The page scrolling along to the point being introduced during the carousel was settled on 09-30 as unnecessary and has been removed (how it worked is in git history `7c17240`, `followSpot`).
  On spring-back after zooming the page still scrolls, always using a probe placed under the body with `scrollIntoView`: a probe placed in the overflow:hidden map scrolls the map container itself away along with it.
  How it works: 108 invisible thin strips are laid along the map height and an IntersectionObserver checks which are on screen; this can be read even in a cross-domain iframe, without the outer page's cooperation.
  The floating card is not an obstacle for place names; the title box plus legend always use their position when back at the top as the obstacle, so rearranging halfway through a scroll does not avoid the wrong place.
  Setting `"top"`: still draggable and following the scroll, but the card defaults to the top edge of the visible section instead of the middle (the wide version puts the card over the upper lagoon strip, and centring it would cover the island).
- `INSET`: `{"title", "layers": {geojson: fill}}`, the small map at the lower right (stacked above the attribution). The geojson files are drawn in order, in the same projection as the main map,
  and the page frames the main map's current extent (when the main map is wider than the inset, the window is enlarged so the frame is not cut off).
- `FIT_PAD`: `{"desk": [left, top, right, bottom], "small": [...]}`, custom padding on the four sides when fitting the zoom (px; small = width under 720). If unset, the original padding is used.
- `CARD = "row"`: in the satellite theme the info card becomes photo on the left, text on the right, which is lower (for banner maps). The whole card is scaled proportionally to 4/5 (frame 352px, tablet 49.6%,
  scaled inside with zoom while the layout stays as laid out for 440px; changed 09-30). On the wide version's tablet breakpoint (528 to 719px) place names stay at 14px and are not enlarged to 16px.
- `LOGO`: put a logo image above the title (path relative to the map file) instead of the `MARK` text; the page title still uses `MARK`. e-info's white logo is at `assets/eic-logo.png`
  (taken from data-shorts's `EIC_logo.png`, scaled to 84px high). The short video uses this setting too, with the logo enlarged to 58px high and left-aligned like the title.
- `NORTH`: the angle the north arrow points at (clockwise, 90 = north to the right), drawn at the lower left. Needed only when the map is rotated.
  The rotation itself is not in the generator: the instance converts the coordinates and base map into "rotated longitude and latitude" itself, as shown in `tuvalu/wide/spots.py`.
- Adding `"offmap": 1` to a spot: this point does not take part in the zoom extent and is not drawn on the main map but on the inset, and clicking it still opens the info card. Use it when a point is too far from the others and framing it would crowd the others into a clump;
  it must be paired with `INSET`, and an error is raised if that is not set.

How pin names are placed: going outside the frame costs more than overlapping others, so names stay inside the frame first (2026-09-29). The candidate positions are right, up, left and down of the pin, plus upper right and upper left;
for the diagonal ones the name box's corner sits close to the pin (about 10px from the pin's edge, about the same as up, down, left and right), so it does not float in mid-air (2026-09-30).
When all six positions overlap others by more than 10%, after all the other names are placed it looks along 24 directions, from near to far, for a piece of free space that overlaps no pin and no other name (`openSpot`),
and puts the name there, shown normally; the free space must be closer to its own pin than to others, otherwise it would read as someone else's name (only when no such free space is found is the nearest free space used).
Only when even free space cannot be found is the name hidden, leaving only the number (`.crowd`), appearing only during the carousel, when that point is clicked, or when the mouse moves over the pin, with the names it overlaps fading out first (`unveil`);
touch devices do not take mouse-over, and tapping a pin takes you to that point anyway.
What happened on 09-30: first, pulling a thin line back to the pin was tried (`07c5951`), but lines are not wanted on the map; then it was changed to appearing only on its turn, but the farm's name still vanished, and the place names should be placed farther out,
so it was changed to what it is now, shown normally in free space a little farther away.
After changing the placement, check: `node interactive-maps/video/check_labels.mjs <map html> 720:480,672:448` (width:height, comma-separated),
which lists, for each width, the names that are normally hidden, the ones that would be misread (closer to another pin than to their own; this item is only listed and does not count as a failure), and the names that overlap others or leave the frame, and takes each hidden name in turn to confirm that it is not overlapped when it appears;
overlaps, being overlapped and leaving the frame count as problems, and if there are any it returns 1 (puppeteer is installed in `video/`, so it lives there).

## Short video (`video/make_video.mjs`)
Takes any map produced by `gen_map.py`, captures frame by frame and feeds ffmpeg to make a vertical video: 1080×1920, or the 4:5 version with `--height 1305`.
The social-media safe zone is 12% top, 15% bottom (8.5% for 4:5) and 9% left and right. See the file header for usage; for a map with a small extent you give `--zoom` yourself (the close-up zoom, 12.2 for Tokyo)
and `--estab-out` (how much farther the wide establishing shot pulls out beyond the fit, default 0.55).
Maps with the satellite theme (`TILES` / `IMAGE`) additionally follow the satellite theme's card and place-name style; place names are laid out in two sets, wide shot and close-up, sliding between the two sets while zooming (when points are dense the best positions at the two zooms differ).
For offmap points the video version also draws them on the main map and the camera flies straight to them, so the base map has to reach them: `--image <webp>` replaces the map's `IMAGE`, and the extent is read from the `.json` of the same name.
A leg between two points more than 2000px apart (measured at the midpoint of the two end zooms) first pulls out and then pushes in midway, with the info card put away first, for any map (no leg in Tokyo reaches it).
For an example see "Short video" in `tuvalu/README.md`.

The coastline-change page is not produced by `gen_map`, and uses `video/make_coast_video.mjs` instead: cloud-free time-lapse frames are inserted between the five stages, the card changes when its time comes, and the camera is fixed, with the same safe zone; see `tuvalu/coast/README.md`, section "Video version".

## Regenerating (the auto-layout test version)
```
python template/gen_map.py tokyo-autolayout-test    # reads that folder's spots.py → regenerates its tokyo-bousai-map.html
```
`tokyo-map-stable/` **cannot** be regenerated this way (the labels are hand-placed on the output file).

## Embedding (delivery = no file upload)
Open `article-preview.html` (or the review app `/tokyo-map/article`) → press "📋 Copy full embed code" → paste it into the e-info article HTML.
The button turns the whole map into a self-contained `<iframe srcdoc>` (styles isolated, no hosting needed).

## Tech stack
Leaflet + inline GeoJSON. Breakpoints are aligned to e-info's three embed widths (desktop 720 / tablet 528 / phone 352.8, using the iframe's own width);
a rotating info card plus pulsing highlight on pins; starts at 720×476, rounded corners with no border, washi paper in fixed colours.
Tokyo instance boundary sources: prefecture boundaries from dataofjapan/land, the 23 wards of Tokyo plus neighbouring cities, towns and villages from smartnews-smri/japan-topography.
**Do not switch to MapLibre** (it was tried, and rendering was abnormal when opened on real devices).

## Serving routes (local review app, `scripts/review_app.py`)
`/tokyo-map` (view), `/tokyo-map/download` (download the map file), `/tokyo-map/article` (three-breakpoint preview plus copy button).

## Templating roadmap
- **Stage 1 (done)**: split into `template/` + instance folders, with places and descriptions pulled out into `spots.py`; the Tokyo output matches the hand-tuned version.
- **Stage 2 (done)**: any city → administrative boundaries fetched automatically from the extent of the SPOTS coordinates (Nominatim + Overpass + osm2geojson),
  cached into the instance; spots missing coordinates are geocoded automatically. demo-kaohsiung proved it works (0 overlaps on desktop, coastline automatic).
- **Stage 3 (done)**: **automatic label avoidance**: a collision engine using measurement (`getBoundingClientRect`); candidates for a pin name go right-middle → up/down → switch sides,
  taking a fully clear one first and otherwise the one with the least overlap; the popup automatically picks the corner with the fewest pins; it avoids pin icons + the popup + each other. Labels are never moved by hand.
- Dependency: `pip install osm2geojson` (for fetching boundaries). Validator: puppeteer-core headless (see the development notes).
- **Not done**: packaging as an MCP (colleagues enter places plus descriptions and a map is generated), deferred to another time; the features work well and the command line is usable.
