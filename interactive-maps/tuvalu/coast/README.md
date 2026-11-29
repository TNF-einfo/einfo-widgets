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
- `build_timelapse.py`, `img/timelapse/`: monthly time-lapse frames used only for the video; the images are not in the repo, `list.json` is.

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
