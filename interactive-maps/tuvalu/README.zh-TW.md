# tuvalu — 吐瓦魯，富納富提 互動地圖

[English](README.md) | **繁體中文**

〈環境資訊中心〉吐瓦魯報導用的長型互動地圖，另有橫版（`wide/`）。2026-09-29 做，09-30 兩版定稿：
首頁拿掉「測試中」、加了兩版的複製嵌入碼。同日上了正式站〈吐瓦魯：海浪帶不走的家〉專題 <https://www.e-info.org.tw/feature/36>：
嵌的是橫版那段（畫面 700px 以下換直版），製作人員名單也搬進同一段嵌入碼、放在地圖上面（做法與復原見 einfo-cms-mcp 的 HANDOFF §0）。
說明文字 09-30 換成手改好的圖說；分類只改了 TTCAP 一項。

標題 09-30 由「吐瓦魯・富納富提」改成「吐瓦魯，富納富提」（中間的點意思不明，國名接首都多用逗號，像「義大利，米蘭」），
標題上方的黃字「環境資訊中心」換成環資的白色 logo（`LOGO`，環資統一用 logo）；直版、橫版、短影音都換了。

## 檔案
- `spots.py`：12 個地點、分類、照片、說明文字。要改內容只改這個檔。
- `build_land.py`：抓富納富提環礁的島嶼與礁盤，寫成 `boundaries/land.geojson`、`boundaries/reef.geojson`（插畫風底圖用）。
- `photos/`：12 張照片，縮成 800px 寬、不帶 EXIF。
- `basemap/`：Sentinel-2 靜態底圖（見「底圖」）。
- `build_video_basemap.py`：影片專用底圖（整個環礁），寫進 `basemap/video/`，不進 repo。
- `tuvalu-map.html`（產出的地圖）、`article-preview.html`（桌機／平板／手機三檔寬度對照）。

## 底圖
- **現行：Sentinel-2 2026-01-05 單景（`basemap/s2_20260105_2x.webp`）**，10 公尺影像放大兩倍並銳化成 Web Mercator 靜態圖，
  範圍 lon 179.14–179.24、lat -8.575～-8.415，用 `IMAGE` 設定鋪上去（一個請求、280 KB）。看得到 TCAP 新生地、整片色調一致，
  放大比 Esri 軟。影像由 Planetary Computer 的渲染 API 輸出，挑片與比較圖在母層 `logs/tuvalu-design-refs/s2/`。
  看過比較圖後改試銳化版，試過後定案（09-29 20:43）。
- 拿掉 `spots.py` 的 `IMAGE` 就回到 Esri Wayback 2024-11-18 版（#49849）：高解析、看得到 TCAP 1 新生地，
  但北段潟湖上空有雲，中段海面有一大塊拼接的灰色色塊（2024-12 與 2026 版也有）。
- 經過（09-29 同一天換了五次）：
  1. Esri 最新版：南端灰帶與左右暗塊，是這一帶影像本身的拼接，換縮放層級也在。
  2. 從四張比較圖挑了 Sentinel-2 無雲鑲嵌 2024（EOX）：整片均勻，但 10 公尺解析度，底圖太模糊。
  3. 掃了 Wayback 25 個版本（10 種不同影像，截圖在母層 `logs/tuvalu-design-refs/`），用最乾淨的 2022-06 版（#44710）：
     沒有雲、沒有灰帶，但拍攝時間早於 TCAP 1 開工（2022-12），看不到新生地。2024-03 版有雲，2024-12 與 2026 版有大塊拼接。
  4. 接受 Esri 影像上有雲，改用 TCAP 1 新生地完整的 2024-11 版。要回 2022-06 版，把 `spots.py` 網址裡的 `49849` 改回 `44710`、
     出處日期改回 2022-06-08 就好（那版每張圖磚會先轉址一次，載入較慢）。
  5. 查完授權（見下一點），從 Sentinel-2 與 Esri 的比較圖選了 Sentinel-2 銳化版。
- ⚠ **授權**（09-29 查證，原文與出處在母層 `logs/tuvalu-design-refs/license/license-findings.md`）：Esri 圖磚不能自己存成檔案，
  截圖用在新聞稿要先向 Esri 申請，非營利沒有免申請特例；像現在這樣不登入帳號直接串圖磚，條款沒寫清楚，要問 Esri。
  Sentinel-2 可散布，要標「Contains modified Copernicus Sentinel data [年份]」。發稿前要定案。
- 出處照 Esri 圖層現行的寫法（Maxar 已改名 Vantor）。
- 之前的版本在 git 歷史：Sentinel-2 版（`800cae8`）、Esri 最新版（`d6d7516`）、插畫風對照檔（`6fd3fdf`）。
  拿掉 `TILES` 就回到插畫風的島嶼輪廓加礁盤（不用行政界，因為 Funafuti 的行政區多邊形把整個潟湖包進去）。

## 跟東京那張不一樣的地方
- 固定高度 1080px，寬度跟著文章欄寬走（`HEIGHT`）。手機上比螢幕高，讀者往下捲著看，比例尺不會跟著縮小。
- 說明卡固定在左側中段，也就是潟湖那片空白（`POPUP_SIDE`），不去擠南端那一群點。
- 富納法拉離主島約 16 公里，框進來會把主島縮到點都疊在一起，所以設成 `offmap`，畫在右下角的小地圖（`INSET`）上：
  整個富納富提環礁的礁盤與島嶼（`boundaries/` 那兩個 geojson），白框是主圖範圍，⑫ 點了照樣開說明卡。
  原本畫在主圖左下角、寫「↙ 富納法拉 16 公里」，09-29 因為太遠改掉。

## 嵌入
首頁 <https://tnf-einfo.github.io/einfo-widgets/> 直版、橫版各有一顆「複製嵌入碼」（09-30 加的），複製出來的就是這裡與「橫版」節的兩段。
尺寸跟東京那張不同，外框用固定高度，不用 `aspect-ratio`。最外層不留上下 margin（09-30）：e-info 的嵌入框自己有 32px，
再加一層地圖上下會空到約 64px。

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

## 重產
```
python interactive-maps/tuvalu/build_land.py        # 底圖；需連網，已存在就跳過，加 --force 重抓
python interactive-maps/template/gen_map.py tuvalu   # 讀 spots.py 產地圖
```

## 橫版（`wide/`，2026-09-30）
看過測試站專題頁後，想試試專題裡改嵌橫的，所以多做這一版。主島南北長約 9 公里、東西不到 3 公里，北朝上排成橫幅會縮成一條，
南端那群點擠在一起，所以整張圖順時針轉 90 度：島橫躺、北朝右（左下角畫指北箭頭），潟湖在上、外海在下。
- 地點與敘述照讀直版的 `spots.py`，改直版就會跟著變；座標、底圖、小地圖輪廓照 `wide/spots.py` 的 `rot()` 換算成轉過的經緯度，
  產生器不知道有轉。直版手調的名字位置（`label`）轉過之後不適用，拿掉交給自動排；潟湖的地名另外挪了位置（照換算會被圖例蓋到）。
- 版面：720×480，說明卡改成照片在左的橫式（`CARD = "row"`）放左上的潟湖，標題與圖例在右上，小地圖在右下。
  上方留 200px 給它們（`FIT_PAD`），右邊只留 20～30px；左邊留 76px，友誼農場才放得進 ② 左邊的外海。
  說明卡可以按住拖走（09-30：橫版的卡片原本拖不動；`POPUP_FLOAT = "top"`，預設照樣貼左上），
  整張卡等比縮成 4/5（09-30），桌機 352×184、平板 333×146（輪到友誼農場時）。
- 取捨：比例尺只有直版的 67%，南端七個點擠在一起，⑧⑥兩個圖釘邊緣碰在一起。手機寬度（350px）會擠成一團，嵌入時要換回直版，見下面的嵌入碼。
- 南端的名字（09-30 改了四次）：第一版桌機藏了集會所、友誼農場，平板藏了政府大樓、友誼農場（只留編號），藏起來的名字要能顯示。
  試過縮小字級（16px 縮到 11px 照樣藏同兩個）沒用，問題在 ②③④① 四個圖釘擠在約 60×25px 裡，名字放圖釘旁哪一邊都會壓到別人。
  1. 擺不下的名字往外找空地、拉細白線接回圖釘（`07c5951`）：細線不採用。
  2. 平常藏著、輪到才出現（`63a859e`）：出現時把疊到的政府大樓淡掉，但 ②③ 一重疊，政府大樓就不見了。
  3. 輪到時另找空地出現（`1008c59`）：農場的名字還是會消失，下一步把地名拉遠點。
  4. 現在：擺不下的名字平常就顯示在附近稍遠的空地（規則見 `interactive-maps/README.md`），斜放的名字貼近圖釘；
     左邊留白 76px 讓友誼農場放 ② 左邊。桌機、平板排法一樣：潟湖那側由上往下 TCap 2、政府大樓、TCap 1、集會所，
     外海那側友誼農場、國際機場、大使館，順序跟圖釘一致。政府大樓離 ③ 稍遠（在 ③ 右上方、TCap 1 上面）。
  平板地名從 16px 改回跟桌機一樣 14px（平板比例尺比桌機小，字反而大）。
```
python interactive-maps/tuvalu/wide/build_wide.py        # 轉好的底圖與小地圖輪廓；已存在就跳過，加 --force 重做
python interactive-maps/template/gen_map.py tuvalu/wide  # 產 wide/tuvalu-map-wide.html
```
嵌入碼（畫面 700px 以下換回直版；藏起來的 iframe 有 `loading="lazy"`，不會載入）：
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

## 資料來源與授權
- 衛星影像：Contains modified Copernicus Sentinel data 2026（Sentinel-2，2026-01-05；裁切、重投影、放大銳化過，依 Copernicus 法律聲明標示）。
  換回 Esri 時：Imagery © Esri, Vantor, Earthstar Geographics, and the GIS User Community（用在新聞網站的條件見「底圖」一節）。
- 島嶼、礁盤（小地圖與插畫風底圖）：© OpenStreetMap contributors（ODbL）。
- 說明文字：改寫自環境資訊中心〈吐瓦魯：海浪帶不走的家〉專題報導。
- 地點座標：採訪團隊整理的 Google 地圖連結，取地點本身的座標。
- 照片：環境資訊中心，版權所有，未經同意請勿轉用。
