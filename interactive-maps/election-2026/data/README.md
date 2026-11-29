# data — test data for the 2026 county and city mayor election map

**English** | [繁體中文](README.zh-TW.md)

All download dates are 2026-11-17. Requests are anonymous (the User-Agent states only the purpose, `einfo-election-map/0.1`), with a 2-second gap between requests.
`raw/` holds the files exactly as downloaded, to be read only; the processed files are at this level.

## Files

| File | Contents | Where it comes from |
|---|---|---|
| `mayor_2022.json` | Results of the 2022 mayor and magistrate elections in 22 counties and cities: for each, the number of electors, votes cast, valid votes, invalid votes and turnout, plus each candidate's name, party, votes, vote share and whether elected, sorted by votes | `scripts/fetch_cec.py` |
| `referendum21_2025.json` | For the nationwide referendum case 21 (continued operation of Maanshan nuclear plant) of 2025-08-23, the yes votes, no votes, valid votes, invalid votes, number of eligible voters and turnout in 22 counties and cities, and the indicator `margin` = (yes − no) / votes cast (including invalid votes) × 100, which the 2025 e-info map used | `scripts/fetch_cec.py` |
| `counties.geojson` | Boundaries of the 22 counties and cities, simplified (tolerance 0.001 degree, coordinates kept to 4 decimal places), 313 KB, 78 KB after gzip; at 0.002 degree the corners are visible when zooming in on Taipei City, and after comparing screenshots on 11-17 it was changed to 0.001 degree. The only properties are `code` (the same code set as the Central Election Commission) and `name` | `scripts/build_counties.py` |
| `raw/cec_live_2022/` | Two HTML fragments of the Central Election Commission's 2022 vote-counting pages (Wayback captures): the Pingtung County magistrate candidates' votes (`TC_`) and the Taipei City mayoral election overview (`SC_`), used for testing when writing the election-night parser | Wayback Machine |
| `worst_case.json` | Worst-case data (for break-ui, switched on locally only), in the same format as `mayor_2022.json` with the extra fields `status`, `stations`, `updated` and `note`; see `meta.note` in the file | generated once |
| `tags.csv` | Environmental-policy tags for the two candidates in each of the six special municipalities (`code,county,candidate,tags`, tags separated by "、"); the map shows only the row of the winner, and only for the 2026 results; the `county` column is for human readers, and matching uses `code` | provided by the editors |
| `party_codes_2026.json` | The 5 small parties that appear only in 2026 and are absent from the 2022 Central Election Commission party code table (`party_code,party_name,color_code`, codes self-assigned from 90001, drawn grey on the map); `fetch_live.py` and `build_map.py` both merge it into the code table and accept both the "台" and "臺" spellings. If on election night a party name on the Commission's page differs from the one here, add it here | found by checking `candidates_2026.csv` against the code table (11-27) |
| `candidates_2026.csv` | Candidates and nominating parties in the 22 counties and cities in 2026 (`code,county,name,party`, from the 115th-year (2026) election bulletin; the order of the first two is for testing and is not the ballot number); the home-page version's fonts are pre-subset to these characters (on election night the names come in from `live.json`), and the fake Central Election Commission `scripts/fake_cec.py` also reads it | copied from the list in `preview/make_test_2026.py` |
| `results_2026_template.csv`, `referendum22_2026_template.csv` | Blank templates for manual entry on election night (the codes and names of the 22 counties and cities are filled in); for the columns see "election-night steps" in SPEC | written by hand |
| `results_2026.csv` / `.json`, `referendum22_2026.csv` / `.json` | Exist only on election night: results fetched or copied by hand, and the JSON passed to the generator | `scripts/fetch_live.py` |
| `raw/cec_live_2026/` | Exists only on election night: the vote-counting pages as fetched | `scripts/fetch_live.py` |

Regenerating:

```
python -I scripts/fetch_cec.py            # skipped if the original files are already in raw/; add --force to fetch again
python -I scripts/build_counties.py 0.001 # prints the sizes at various tolerances and writes the file for the given tolerance
python -I build_referendum.py             # referendum map: data/referendum21_2025.json → referendum-2026.html; on election night add --data pointing to the case 22 data file
```

The `case` in `referendum21_2025.json` holds the case number, the short name used in the map title, the question text, the voting date and the total number of eligible voters (null = the sum of the 22 counties and cities). `fetch_cec.py` writes it from `raw/cec_db/ref_list_N.json`; the short name is written by hand.

Sizes measured at various tolerances (22 counties and cities, after cropping out Pratas, the Spratlys and the Diaoyutai Islands):

| Tolerance (degrees) | Vertices | GeoJSON | gzip |
|---|---|---|---|
| 0 (original) | 306,011 | 5,617 KB | 851 KB |
| 0.0005 | 29,341 | 543 KB | 138 KB |
| 0.001 | 16,830 | 313 KB | 78 KB |
| 0.002 | 9,884 | 186 KB | 47 KB |
| 0.004 | 6,044 | 116 KB | 28 KB |

## Sources and licences

### Central Election Commission, Election and Referendum Database
- Website: <https://db.cec.gov.tw/>. The data are static JSON files that the site itself reads. The path rule (read from the site's JS):
  `https://db.cec.gov.tw/static/elections/data/{tickets|profiles}/ELC/{C1|C2}/00/{subject code}/C/00_000_00_000_0000.json`,
  and for referendums `https://db.cec.gov.tw/static/referendums/data/{tickets|profiles}/N/{subject code}/C/00_000_00_000_0000.json`.
  C1 = special municipality mayors, C2 = county and city magistrates and mayors (`/static/elections/configs/ELC_subjects.json`); look up subject codes in `/static/elections/list/ELC_C1.json`, `ELC_C2.json` and `/static/referendums/list/N.json`.
- Subjects used: 111th-year (2022) special municipality mayor elections `05cc7b904c7a30cc7c88d5b10898c98e`, 111th-year county and city magistrate and mayor elections `63615098f5afa8ec53159c4a86fc01d3`,
  111th-year Chiayi City mayoral re-election `1275d73551f2c0caf202e803b1766057` (2022-12-18), referendum case 21 `67e0b4764145bc1edb0eb02f11b383ff`.
- Party colour reference: `/static/webs/configs/party_colors.json` (stored in `raw/cec_db/`).
- Licence: the datasets the Commission has published on the government open data platform are all marked "Open Government Data License, version 1" (example: <https://data.gov.tw/dataset/168990>).
  The licence page of the election database site itself was not found; the same terms are presumed, unclear and needs checking. The whole database is also available as a download <https://data.cec.gov.tw/選舉資料庫/votedata.zip> (110 MB, updated 2026-01-26, not downloaded).
- Attribution: "Data source: Central Election Commission" ("資料來源：中央選舉委員會").

### Ministry of the Interior, National Land Surveying and Mapping Center: municipality and county/city boundaries (TWD97 longitude and latitude)
- Dataset: <https://data.gov.tw/dataset/7442>, provided by the National Land Surveying and Mapping Center of the Ministry of the Interior, version 1140318 (metadata 2025-03-18).
- Download: SHP <https://www.tgos.tw/tgos/VirtualDir/Product/1cd4f4c9-6b01-4cf9-bf6c-23a73aa17d24/直轄市、縣(市)界線1140318.zip>
  (stored in `raw/nlsc_county_1140318/`, 3.7 MB, can be fetched again, best kept out of the repo). Coordinates are TWD97 longitude and latitude, which differ from WGS84 by less than 1 metre, so Leaflet can use them directly.
- Licence: Open Government Data License, version 1 (<https://data.gov.tw/license>). The attribution statement follows the annex to the licence:
  > 內政部國土測繪中心 2025 直轄市、縣市界線(TWD97經緯度) 1140318版
  > 此開放資料依政府資料開放授權條款 (Open Government Data License) 進行公眾釋出，使用者於遵守本條款各項規定之前提下，得利用之。
  > 政府資料開放授權條款：https://data.gov.tw/license
- Pratas, the Spratlys and the Diaoyutai Islands lie outside the crop range (longitude 118.0–122.1, latitude 21.8–26.5) and are not drawn.

### Central Election Commission announcement (referendum case 22)
- `raw/cec_referendum22/cec_3ea9497f.pdf`: Central Election Commission announcement no. 1153150284 of 115-08-28 (2026-08-28), taken from
  <https://web.cec.gov.tw/api/file/3ea9497f-7945-49a2-bd4b-375e3d6f1ddf.pdf>.

## Notes for reading the data
- Rare characters: where a character is missing from the font, the Commission writes it as `@code point@`, for example "江@2F97F@淵" for Yilan County in 2022. To turn it back into a character, convert the code point first and then apply NFC normalisation:
  U+2F97F is a compatibility ideograph, which becomes U+8070 "聰" after NFC, and displays as "江聰淵".
- The Chiayi City election of 2022-11-26 was halted (in the county and city magistrate and mayor data Chiayi City has 0 valid votes); the result uses the 12-18 re-election, and `vote_date` marks this.
- In the Commission's data for Lienchiang County in 2022, the top two are both "中國國民黨", so the top two in the info panel may share a colour.
- The Commission's party codes: KMT 1, DPP 16, TPP 350, independents 999 (display name "無黨籍及未經政黨推薦"). The scripts colour these three codes as blue, green and "眾" (the TPP colour) and all others grey.
- 2022 results (Commission data): KMT 14, DPP 5, TPP 1 (Hsinchu City), independents 2 (Miaoli County, Kinmen County).
- Referendum case 21 nationwide: 4,341,432 yes, 1,511,693 no, matching the e-info 2025 map.
