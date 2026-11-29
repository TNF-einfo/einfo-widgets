# coast — Tuvalu, Funafuti coastline change

**English** | [繁體中文](README.zh-TW.md)

Five Sentinel-2 satellite images from 2022 to 2026, of the area around Vaiaku village on Fongafale, the main island of Funafuti, are overlaid,
with caption cards describing how land reclamation has rewritten the coastline on the lagoon side. Work began on 2026-10-02; the design follows the Tuvalu interactive map with caption cards added, a video version may follow, and the first version is kept minimal.

**Published**: embedded in the Environmental Information Center (e-info) article 〈在一切沉沒之前——不願沉默的吐瓦魯〉 ("Before everything sinks: the Tuvalu that refuses to be silent") <https://www.e-info.org.tw/node/243890> (confirmed 2026-10-06;
the article went out on 09-29, and its embed code is identical, character for character, to the one under "Embedding" below). The iframe points directly at `tuvalu-coast.html` on GitHub Pages, so **changing this file changes the live article**;
check with the map's maintainer before touching the caption cards, place names or imagery.

## Files
- `tuvalu-coast.html`: the page itself, a single HTML file, without Leaflet. The caption text, place names and frame extent are written in the file as `STEPS`, `LABELS` and `WIN`.
- `build_images.py`: fetches the five images into `img/` (`--selftest` checks the colour-matching function).
- `img/s2_<date>.webp`: the five images, about 60 to 80 KB each; `img/bounds.json` is the image extent, and the page's `B` must match it.
- `build_timelapse.py`, `img/timelapse/`: monthly time-lapse frames used only for the video (see "Video version"); the images are not in the repo, `list.json` is.

## Display and interaction
- The style follows the satellite theme of the Tuvalu interactive map: borderless semi-transparent dark-green cards, yellow emphasis, place names in white with dark outlines, a Source Han Serif title, the e-info logo.
  There are no pins, lines or boxes on the map; the white sand of the new land shows by itself, and the place name of the part being discussed turns yellow.
- The top row of the card is the five dates; clicking one fades in that year's image. You can also swipe left and right or press the arrow keys. When at least 60% of the page is visible it advances to the next step every 7 seconds (and restarts from the beginning after the last),
  and after the reader clicks, swipes or presses a key it stops auto-advancing; it does not auto-advance when the system is set to reduce motion. The Tuvalu interactive map's carousel runs at 4.2 seconds; the cards here are longer, so it is slowed to 7 seconds.
- Images are stacked with the later ones on top, fading in going forward and fading out going back, so place names and images never fall out of step.
- The frame ratio changes with the column width of the embed: at 600px and wider it is square (720×720 on desktop), below that 2:3 (tablet 528×792, phone 353×529).
  The page checks the iframe's aspect ratio itself to lay out: when square, the title is at the upper left (lagoon) and the card at the lower right (open sea); when portrait, the card spans the bottom edge,
  and the looser portrait frame leaves the new land sandwiched between the title box and the card.

## Choosing the images (2026-10-02)
On Planetary Computer there are 349 Sentinel-2 L2A scenes of this area with cloud cover of 60% or less, the earliest from 2019-10-24. For every half year the three scenes with the lowest cloud cover were pulled as thumbnails,
and from those the ones with no cloud over the reclaimed area that show each stage were chosen:

| Step | Date | Scene ID | Why it was chosen |
|---|---|---|---|
| Before reclamation | 2022-08-09 | S2A_MSIL2A_20220809T222811_R072_T60LYR_20220811T084851 | the cleanest scene before work started |
| Phase 1 under construction | 2023-06-05 | S2A_MSIL2A_20230605T222801_R072_T60LYR_20230606T031347 | the new land is half filled |
| Phase 1 complete | 2024-08-28 | S2A_MSIL2A_20240828T222751_R072_T60LYR_20240829T015044 | before phase 2 (started 2024-10) |
| Phase 2 complete | 2026-01-05 | S2B_MSIL2A_20260105T222759_R072_T60LYR_20260106T011006 | the same scene as the interactive map's base image; the 2025-09-27 scene has haze and cloud |
| Filling further north | 2026-09-17 | S2C_MSIL2A_20260917T222801_R072_T60LYR_20260918T005311 | the latest scene, with two small patches of cloud on the west side of the lagoon |

- The new fill in the north: on the images of January and February 2026 it is still a pale green shoal, by 2026-04-15 it is filled with white sand, and in September it is more complete.
  ⚠ The caption card sets it alongside "phase 3 started in January 2026, filling another 4 to 7 hectares northwards", but **no source says directly that this patch on the image is phase 3**,
  so the reporters need to confirm (they were on site in August). Until that is confirmed, the card says only "a patch of white fill has appeared on the image", and the place name reads "北段新填地" (the newly filled land in the north).
- The scenes differ in atmosphere and sea state, so switching between them as they are makes the whole image flicker in brightness; every image is therefore histogram-matched to the 2026-01-05 scene (colour adjustment only).
- The upscale factor of two and the sharpening parameters are the same as for the interactive map's base image (UnsharpMask radius 1.6, 55%). The resolution is 10 metres, the new land is about 100 metres wide, so about 18px on desktop.

## Sources for the caption cards
Checked on 2026-10-02. The cards only rewrite facts and do not copy passages from the reports (repo inclusion rule: no mirrors of e-info article content).

1. **Before reclamation**: average elevation about 2 metres, and NASA's 2023 assessment that sea level is nearly 15 centimetres higher than 30 years ago:
   e-info 〈在一切沉沒之前——不願沉默的吐瓦魯〉 <https://www.e-info.org.tw/node/243890>,
   NASA, "NASA-UN Partnership Gauges Sea Level Threat to Tuvalu", 2023-08-15 <https://sealevel.nasa.gov/news/265/nasa-un-partnership-gauges-sea-level-threat-to-tuvalu>
   (Central News Agency, 2024-09-25, 〈吐瓦魯難抵海平面上升 聯大會議力爭國際支持保主權〉 ("Tuvalu cannot withstand rising seas; at the UN General Assembly it fights for international support for its sovereignty") cites the same figures <https://www.cna.com.tw/news/aopl/202409250208.aspx>).
   In the IPCC's worst-case scenario, nearly half of Funafuti's land would flood at monthly high tides between 2050 and 2060: UNDP TCAP project page <https://www.undp.org/pacific/tcap>.
2. **Phase 1 under construction**: began in 2017 (e-info node/243890; UN Pacific Resident Coordinator's Office, "From Ocean to Land", 2025-10-14
   <https://pacific.un.org/en/303495-ocean-land-tuvalu-reclaims-its-future-against-rising-seas>, which also gives the Green Climate Fund's USD 36 million);
   implemented by UNDP, lagoon sand, next to Vaiaku, the most densely populated village: e-info node/243890.
3. **Phase 1 complete**: finished at the end of 2023, about 730 metres long and about 100 metres wide, about 7.3 hectares, able to withstand sea-level rise up to 2100 under UNDP design standards: e-info node/243890;
   7.3 hectares is also in UNDP, "Official Handing Over of Reclaimed Land to the Government of Tuvalu" <https://www.undp.org/pacific/stories/official-handing-over-reclaimed-land-government-tuvalu>.
4. **Phase 2 complete**: started 2024-10-29, about 800 metres on the south lagoon side, 8 hectares, funded by Australia, New Zealand and the United States: UNDP, "Groundbreaking Ceremony Marks New Chapter in Tuvalu's Climate Resilience Journey"
   <https://www.undp.org/pacific/press-releases/groundbreaking-ceremony-marks-new-chapter-tuvalus-climate-resilience-journey>;
   completed in October 2025: UNDP press release of 2025-10-15 <https://www.undp.org/pacific/press-releases/tuvalu-and-partners-deliver-landmark-coastal-adaptation-project-creating-new-land-future>, e-info node/243890;
   about 15 hectares for the two phases together: e-info 〈老派智慧之必要 吐瓦魯如何維繫逐漸消失的傳統？〉 ("The need for old-fashioned wisdom: how does Tuvalu sustain a disappearing tradition?") <https://www.e-info.org.tw/node/243894>.
5. **Filling further north**: phase 3 started in January 2026, filling another 4 to 7 hectares northwards, to be completed in mid-2028: e-info node/243890;
   the UNDP press release of 2025-10-15 also describes the next phase (TCAP 1B) extending along the northern coast of the main island.
   Whether the fill on the image is phase 3 is covered in the previous section.

UNDP's pages block WebFetch, so they were fetched with crawl4ai rendering. The Central News Agency MCP could not connect that day (401), so web search was used instead.

## Embedding
The "copy embed code" button on this row of the home page <https://tnf-einfo.github.io/einfo-widgets/> outputs this block. The frame ratio uses a container query on the **column width**
(not the viewport width), so a 528 tablet column also switches to portrait; older browsers without container query support always get a square, and it still works.

```html
<style>.eic-tuvalu-coast{container-type:inline-size;max-width:720px;margin:0 auto}.eic-tuvalu-coast>div{position:relative;aspect-ratio:1/1}@container (max-width:600px){.eic-tuvalu-coast>div{aspect-ratio:2/3}}</style>
<div class="eic-tuvalu-coast">
  <div>
    <iframe src="https://tnf-einfo.github.io/einfo-widgets/interactive-maps/tuvalu/coast/tuvalu-coast.html"
            title="吐瓦魯，富納富提 海岸線變化" loading="lazy" allowfullscreen
            style="position:absolute;inset:0;width:100%;height:100%;border:0;border-radius:16px">
    </iframe>
  </div>
</div>
```

## To be confirmed
- Whether the new fill in the north is phase 3 (see "Choosing the images").
- The caption text and the title ("海岸線變化 2022–2026", "Coastline change 2022–2026"): written following the Chinese writing rules, not yet confirmed.
- Things to add or not (none done yet, ask first): TTCAP (the part Taiwan helped with is around the harbour, and no change can be seen on 10-metre imagery), outlining or colouring the new land,
  a left-right drag before-and-after comparison.
- Whether the video version's cards should keep only the title and date (undecided since 10-12, see the next section).

## Video version (2026-10-12)
A vertical 1080×1920 time-lapse of about 17 seconds, with the safe zone following `video/make_video.mjs`: 12% top, 15% bottom, 9% left and right.
Several versions were made on the same day: fixed camera, 7 seconds per step, 41 seconds (`b878d55`) → 5 seconds per step with a slow push-in (`e17204f`) →
one frame per month, 3 seconds per stage, year and month running at the lower left (`a8be750`) → the current version
(the year and month at the lower left removed, with the tabs along the top of the card jumping along instead; the time-lapse densified to five frames a second, the card never pausing and all the time given to the time-lapse; the colour-matching darkening and image quality fixed; camera fixed, no push-in).
```
python interactive-maps/tuvalu/coast/build_timelapse.py   # time-lapse images: fetches any missing ones per img/timelapse/list.json (needs network)
cd interactive-maps/video        # run npm ci first time; needs Chrome and ffmpeg
node make_coast_video.mjs --preview   # one PNG per each of the five stages, to check the composition
node make_coast_video.mjs             # → out/tuvalu-coast_v2_1080x1920.mp4 (not in the repo; the version number is VERSION at the top of the file, add one when regenerating a new version)
```
- It opens this page directly and injects CSS for the video (title box centred, card enlarged to the type size for a 1080-wide frame), **without changing the page file itself** (it is the live article).
- Time-lapse images (`build_timelapse.py`): between each pair of adjacent stages the span is cut into 16 slots, and for each slot the day nearest the midpoint with cloud cover of 3% or less and checked by eye to be cloud-free is chosen; if no day in a slot qualifies, it is left empty.
  Currently 14 images, 2, 2, 4 and 1 for the four spans, plus the five stage images (the 10-12 version used a threshold of 25% cloud cover and had 59 images; on 10-19 it was changed to drop the cloudy ones, see the next item).
  The upscaling and sharpening are the same as `build_images.py`; the colour matching is likewise aligned to the 2026-01-05 scene, but the distribution is computed only from pixels the SCL marks as cloud-free (`match_clear`).
  Computing over the whole image lets large clouds take over the highlights, and the land and sea get pressed dark, like night.
  The images for the video are stored as lossless PNG (the five stages are also made separately the same way, without using the interactive page's lossy WebP), 14 images of about 17 MB.
  The images, the original-resolution RGB and SCL (`raw/`), and the small SCL images used to compute cloud cover (`scl/`, 347 scenes, about 45 MB) are all kept out of the repo; the selection result `img/timelapse/list.json` is in the repo;
  to reselect add `--reselect` (small SCL images already fetched are not fetched again), and if the colour matching changed add `--force` to redo it.
- Dropping the cloudy frames (10-19, v2): the 10-12 list was cropped to the video frame and inspected, and 47 of the 59 images showed cloud, cloud shadow or haze. The fix:
  - Cloud cover is computed only over the part shown in the video frame (`VIEW`, which `make_coast_video.mjs` prints), minus pixels that other scenes within 90 days before and after also judged as cloud at 30% or more
    (surf, white sand and finished land, which do not move). A clear day originally showed 1 to 9% in the frame, and after subtracting mostly 0.1 to 0.7% remains. The threshold is set at 3%: freshly placed white sand and turbid water under construction change quickly and cannot be subtracted,
    and a clear day can reach 2.5% (2025-02-14). The whole-image cloud cover no longer pre-filters (on 2026-09-07 59% of the whole image was cloud, but this small piece was clear), and small SCL images were fetched for all 347 scenes in this period.
  - SCL misses small cumulus, cloud shadow and thin haze, so even one with only 0.2% left after subtraction may have cloud; the candidates within the threshold were therefore cropped to the video frame and inspected one by one, and the 53 days rejected are recorded in `REJECT` (the date and what was seen).
  - Result: of the original 59, 12 remain; two days in the same slot were swapped for clearer ones (2023-10-13 → 2023-09-28, 2025-01-15 → 2024-12-31), and the other cloudy slots had no clear day at all and are left empty.
  - Stage images: on 2026-09-17 there are two clouds over the lagoon, so the video uses 2026-09-07 of the same month (`SWAP`; 09-02 has more cloud, and the other September scenes are cloudy over the whole image), while the interactive page keeps 09-17.
    On 09-07 there is still a small, very faint grey shadow over the open sea on the right. On 2026-01-05 there is a very faint coloured streak (a suspected small cloud, under the card) over the open sea at the lower right, and the only replacement in the same month is 01-20, which has more cloud, so it stays.
  - The video script now identifies which stage an image belongs to by the `key` in `list.json` (the 09-07 filename does not match the page's 09-17), and the output filename gets a version number. The pace is unchanged, 3.5 seconds per span shared equally among that span's images,
    and a span has only 2 to 5 images left, so an image changes every 0.7 to 1.75 seconds, no longer 5 a second. The 10-12 version (`out/tuvalu-coast_1080x1920.mp4`, without a version number in its name) was kept and not overwritten.
- Quality: video compression uses CRF 17 and preset slow (the default CRF 23 smears into blocks in the time-lapse part); the 10-12 version of 16.5 seconds is about 13 MB, and v2 of 16.0 seconds is about 8 MB (fewer images compress smaller). The remaining softness is Sentinel-2's own 10-metre resolution,
  where on a 1080-wide frame one pixel has to be enlarged to three or four; to get clearer you would need high-resolution commercial imagery, but Esri's may not be screen-captured into a video and needs a written application to e-info (see "Base map" in `../README.md`).
- Playback: the first image holds for 0.5 seconds; each span is 3.5 seconds, shared equally among that span's time-lapse images and the next stage's image (17 images means 5 a second, each spending 60% of its time fading in and 40% held),
  and the card changes when it reaches a stage image (the text fades out in the first quarter of the fade-in, changes, and fades in again), without pausing; the end holds an extra 1.5 seconds, about 16 seconds in all. Between two stages the card stays on the previous one,
  and the currently active cell in the top row shows the time-lapse's year and month, then at the next stage jumps to the next cell and the earlier cell turns back to its date. Without `list.json` it plays only the five stage images.
- The card text cannot be read in a second or two; whether the video version should keep only the title and date is still undecided (since 10-12).
- Fixed camera: the zoom is the size that just fits the new land (`FOCUS`, north to the new fill in the north, south to the tail of phase 2) between the title box and the tallest card,
  but not smaller than the image covering the frame, currently 1.755 times; the smaller it is placed, the less blurry the 10-metre imagery looks. The push-in version is at `9a2f361`. Frames are captured one by one, and the whole video takes a minute or two to produce.
- The position of "太平洋" (Pacific Ocean) on the page falls outside the right-edge safe zone at 1080 width, so the video version moves it inward and up to about 400 metres offshore (`OCEAN`).
- The Copernicus attribution is enlarged to 17px and kept at the lower left, like the Tuvalu map's video; it is outside the lower safe zone and may be covered by the platform's interface.

## Regenerating
```
python interactive-maps/tuvalu/coast/build_images.py          # skipped if all five exist; add --force to fetch again (needs network)
python interactive-maps/tuvalu/coast/build_images.py --selftest
```
To change the caption cards or place names, edit `tuvalu-coast.html` directly; no need to rerun anything.

## Data sources and licences
- Satellite imagery: Contains modified Copernicus Sentinel data 2022–2026 (Sentinel-2 L2A, obtained through Microsoft Planetary Computer;
  cropped, reprojected, colour-adjusted, upscaled and sharpened, attributed per the Copernicus legal notice).
- Caption cards: adapted from the Environmental Information Center's 〈吐瓦魯：海浪帶不走的家〉 ("Tuvalu: the home the waves cannot take away") feature, the UN Development Programme, the UN Pacific Resident Coordinator's Office and NASA (see "Sources for the caption cards").
