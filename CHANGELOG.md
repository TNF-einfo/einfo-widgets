# Changelog — einfo-widgets

Entries are grouped by month and list the visible changes to the published widgets. This repository has no version numbers.

## 2026-11

**election-2026 (2026 local elections: county and city mayors map)**
- Final results shown after all 22 counties and cities finished counting on the night of 2026-11-28/29. The page then stopped polling for updates and shows the final result with its source line.
- Live results during counting: the map polls a small data file and updates in place. Vote counts animate to their new values, rows re-order with a sliding motion, and each county card shows how many polling stations have reported. The page shows a notice when the data is stale.
- Counties are coloured by the party currently leading, with the same colour once the winner is confirmed, and the legend counts only confirmed wins. Ties and zero-vote counties stay hatched. Cards read "counting" until a result is confirmed, and show a stamp beside the winner.
- Info cards list every candidate in the county or city, with a one-letter party badge. Before counting starts, cards list candidates and parties without numbers. Candidates in the six special municipalities carry environmental-policy tags.
- Home-page version: a 16:9 variant for the "key charts" slot on e-info.org.tw (1080x608 desktop, 768x432 tablet, 390x219 phone). It has a legend with party counts, three icon buttons (back to full map, pause, enlarge), and a small inset map for Kinmen and Lienchiang. The enlarge button uses fullscreen where available and otherwise opens the article version. The legend heading was reworded to "counties and cities held by each camp" once all 22 had been decided.
- Map behaviour: a guided tour pauses on each of the six special municipalities after an opening overview (about 33 seconds per loop). Clicking a county zooms to it, raises it with a soft shadow, and returns to the overview after a few seconds. Pinch-zoom and one-finger drag on phones and tablets. Hover and keyboard focus pause the tour. Outlying islands are drawn without border lines, and the Kinmen and Lienchiang insets lift on tap.
- Design: light "paper" theme, Noto Sans TC to match the site, a red voting stamp, and party colours checked for contrast. The page and data use the character 台 in place of 臺 for county and party names.
- Fixes to what readers saw: on iPhone, tapping a county no longer draws a doubled white edge, and the blurred shadow that broke up in WebKit was replaced; small counties such as Keelung, Taipei and Chiayi City are now selected correctly when tapped; clicking the six special municipalities with a mouse now raises them; fonts and cards are one step larger on desktop; cards fit at 720, 528 and 352.8 px widths; the article version's footer was shrunk and overlaid on the map.
- Data handling: the counting site's 2026 page format, small parties first appearing in 2026, and both 台 and 臺 spellings are parsed correctly.
- The article version is also updated live, using the same polling as the home-page version. Readers with an old page open need to reload once.
- Source data: Central Election Commission results; county boundaries from the National Land Surveying and Mapping Center, simplified for display.

**election-2026 (2025 referendum case 21 and 2026 referendum case 22 map)**
- New referendum map, first built with the 2025 case 21 data, then switched to the 2026 case 22 question (short name: "Repeal of the Non-Nuclear Homeland"). Counties are coloured on a continuous gradient through white: purple towards "against", yellow to brown towards "for", with a colour bar legend.
- The info card always shows the national summary (for, against, the threshold of one quarter of eligible voters, pass or fail, turnout); tapping a county shows its own numbers. The "for" side is always on the left.
- Same tour, touch controls, island handling and accessibility behaviour as the election map, without the pause and home buttons. A national total row was added to the screen-reader table. The final 2026 result was published after counting finished.

**Site and hosting**
- GitHub Pages now deploys from a GitHub Actions workflow without the Jekyll step, so updates go live faster. The per-folder README pages that Jekyll used to render at the site address no longer exist as web pages.
- README files are provided in English (`README.md`) and Traditional Chinese (`README.zh-TW.md`) with a language switch.

**tuvalu/coast**
- Short vertical video of the coastline change, made from monthly satellite images. Frames with clouds were removed or replaced with clearer dates.

## 2026-10

**tuvalu/coast (Funafuti coastline change)**
- New standalone interactive page: five Sentinel-2 satellite images from 2022 to 2026 with caption cards, showing how land reclamation has changed the main island's coastline. The embed frame is square at 600 px and wider, and 2:3 below that. Used in an article published on e-info.org.tw.

## 2026-09

**tuvalu (Funafuti, Tuvalu map)**
- New map with 12 locations. The base layer is a Sentinel-2 image from 2026-01-05, enlarged and sharpened so the newly reclaimed land is visible, with a dark theme: no borders, no coordinates, no connecting lines, and solid dot markers coloured by category.
- Phone support: pinch to zoom, one-finger drag, and a snap-back on release. The caption card can be dragged and stays inside the visible part of the map. The page scrolls to follow the tour and starts on the first location when opened directly.
- A wide (landscape) version was added alongside the tall one. Names that did not fit near the southern tip are shown in nearby open space. Both versions carry the e-info logo and the title "Tuvalu, Funafuti". Captions were revised and the TTCAP project is now classed as Taiwan aid.
- Home page: "copy embed code" buttons for both versions (the wide one also includes the tall version for narrow screens), the "under testing" label was removed, and each map now lists the articles that use it.

**template / video**
- The map generator gained a tall map option (fixed frame height), a reef fill layer under the land, and tile or static-image base maps.
- The video renderer now supports satellite-theme maps.

## 2026-08

**Site**
- Moved into this repository from another one, with the per-file history kept. `tokyo-bousai-map/` was renamed `interactive-maps/`. A home page listing every map was added, with a "copy embed code" button for each.
- The embed code was changed to a single iframe inside a relative-position wrapper with a fixed aspect ratio.

**tokyo-map-stable (Tokyo disaster-prevention and ecology map)**
- The hand-tuned version became the delivery version. The automatic-layout copy is labelled as a test (`tokyo-autolayout-test`) and the Kaohsiung demo was removed.
- Fixed pop-up photos that always showed as grey boxes (caused by lazy loading).

**template / video**
- Label-avoidance rules from the video version were written back into the generator: the title box is treated as an obstacle, pin names are an independent overlay, and up to 10 district names are placed far apart from each other. Static maps and video now match.

## 2026-07

**template (map generator)**
- The generator became usable for any city: it fetches administrative boundaries automatically, places caption cards on the best corner, and arranges labels by measuring overlaps. Each map also produces a self-contained `.embed.html`.
- Breakpoints aligned to the three embed widths on e-info.org.tw (720, 528 and 352.8 px). A "copy full embed code" button was added to preview pages.

**video**
- New tool that turns a map into a vertical short video: wide shot, zoom to the first location, then each location in turn, with the top half as map and the bottom half as caption card, inside social-media safe margins. It accepts any map made by the generator.

**tokyo-map-stable**
- First version of the Tokyo disaster-prevention and ecology travel map. The generator was split from the Tokyo content, with place descriptions in `spots.py`.
