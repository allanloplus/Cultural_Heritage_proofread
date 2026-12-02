# 文資網站健檢報告　2026-12-03

- 檢測等級：每月（完整）｜執行項目：official、integrity、live、links、news、system｜耗時 1433 秒
- 範圍：22 個縣市、3,032 處有形文化資產、625 項無形文化資產、559 件古物、18,348 個不重複網址
- 網頁版報告（可篩選）：`index.html`｜試算表：`reports/latest.csv`

## 摘要

| 優先度 | 件數 | 處理期限 |
|---|---|---|
| 高 | 3 | 7 天內 |
| 中 | 9 | 30 天內 |
| 低 | 6 | 90 天內 |
| 參考 | 61 | 看過即可 |

本次新發現 9 項｜已解決 1 項｜逾期 0 項｜列為例外 11 項

## 各網站

| 網站 | 狀態 | 高 | 中 | 低 | 參考 |
|---|---|---|---|---|---|
| [文資知識網站（第一網站）](https://cultural.123hi.org/) | 留意 | 0 | 3 | 6 | 16 |
| [文資知識網站（第二網站）](https://cultural2.123hi.org/) | 需處理 | 3 | 5 | 0 | 41 |
| [文資達人訪查](https://cultural-visit.123hi.org/) | 良好 | 0 | 0 | 0 | 0 |
| [文資地圖集](https://cultural-atlas.123hi.org/) | 良好 | 0 | 0 | 0 | 0 |
| [鄉鎮文資性格卡](https://cultural-town.123hi.org/) | 良好 | 0 | 0 | 0 | 0 |
| [鐵道文資](https://cultural-rail.123hi.org/) | 良好 | 0 | 0 | 0 | 0 |
| [從海口到山頂](https://cultural-ascent.123hi.org/) | 留意 | 0 | 1 | 0 | 1 |

## 官方資料比對（14）

與文化部文化資產局開放資料逐筆比對：有沒有新指定或登錄、廢止、升格、改名、新公告。

### 官方新增，網站未收錄（3）

建議：確認是否為新指定／登錄的文資。是的話新增到該縣市；若只是官方重新編案（網站已有同一處），加到例外清單。

更新方法：

1. 到國家文化資產網打開這筆，確認名稱、類別、地址、公告日期。
2. 在該縣市 data/sites-official.json 新增一筆（欄位照同檔其他筆；id 用「行政區拼音-名稱拼音」，定了就不要再改）。
3. 在 data/sites-content.json 寫介紹、雙人對話與測驗（規格見主網站 tools/newcity/SPEC.md，寫完用 tools/newcity/validate.py 檢查）。
4. 找授權清楚的照片：python3 tools/newcity/images.py <縣市> <資料夾>，再 python3 tools/fetch_images.py <資料夾>。
5. 在主網站執行 python3 tools/build_data.py（重新產生各縣市 js/data.js），再執行 python3 tools/build_search.py（全站搜尋索引）。
6. 執行 python3 tools/gen_audio.py 產生新景點的語音。
7. 更新 assets/js/cities.js 與 README 裡的數量。
8. 依序重建姊妹站資料：文資達人訪查 build_index.py → 地圖集 build_sites.py → 鐵道版 build.py → 鄉鎮卡 build.py → 海拔版 build.py。
9. 各 repo 開 PR 合併到 main；第二網站的縣市先合併 Cultural_Heritage2，再合併 Cultural_Heritage。合併後確認 GitHub Pages 部署成功。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 高・新 | 新竹縣 | [官方有「湖口車站宿舍群 」，網站還沒有收錄](https://nchdb.boch.gov.tw/assets/advanceSearch/groupsOfBuildings/20261012000001)<br><sub>類別：聚落建築群｜登錄縣市：新竹縣｜案號：20261012000001<br>公告：2026-11-26 指定/登錄 府授文資字第1150664444A號</sub> | 2026-12-03 | 2026-12-10 |
| 高 | 臺北市 | [官方有「青田街11巷3號」，網站還沒有收錄](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20261124000001)<br><sub>類別：歷史建築｜登錄縣市：臺北市｜案號：20261124000001<br>公告：2026-11-12 指定/登錄 北市文化文資字第11530419541號</sub> | 2026-11-30 | 2026-12-07 |
| 高 | 桃園市 | [官方有「桃園楊氏家廟」，網站還沒有收錄](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20261123000001)<br><sub>類別：歷史建築｜登錄縣市：桃園市｜案號：20261123000001<br>公告：2026-08-28 指定/登錄 府文資字第11502396861號</sub> | 2026-11-30 | 2026-12-07 |

### 欄位與官方不同（10）

建議：名稱、類別、官方頁網址以官方為準；開放時間改了要同時看介紹裡的「開放資訊」；所有權由公有變私有時，確認詳情頁已隱藏門牌。

更新方法：

1. 直接修改該縣市 data/sites-official.json 對應欄位（name、category、address、lat、lng、open、officialImg、url、ownership）。
2. 開放時間：一併檢查 sites-content.json 的 openNote 是否矛盾。
3. 名稱或類別：檢查 sites-content.json 的介紹與對話是否沿用舊稱；類別改變時確認 config.json 的 categories 有這個類別。
4. 在主網站執行 python3 tools/build_data.py（重新產生各縣市 js/data.js），再執行 python3 tools/build_search.py（全站搜尋索引）。
5. 名稱或類別有改時：依序重建姊妹站資料：文資達人訪查 build_index.py → 地圖集 build_sites.py → 鐵道版 build.py → 鄉鎮卡 build.py → 海拔版 build.py。
6. 各 repo 開 PR 合併到 main；第二網站的縣市先合併 Cultural_Heritage2，再合併 Cultural_Heritage。合併後確認 GitHub Pages 部署成功。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 中 | 新竹縣 | [「原新埔照門派出所」的開放時間與官方資料不同](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20180625000001)<br><sub>網站：星期一至星期日 08:00-12:00、13:00-16:00<br>官方：待修復中，暫不開放</sub> | 2026-11-30 | 2026-12-30 |
| 中 | 臺中市 | [「原東勢公學校宿舍」的開放時間與官方資料不同](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20101108000002)<br><sub>網站：預約開放<br><br>官方：<br></sub> | 2026-11-30 | 2026-12-30 |
| 中 | 臺中市 | [「大南劉家祖厝」的開放時間與官方資料不同](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20180423000001)<br><sub>網站：上午8點至下午5點，訪視前先提早一星期告知。<br>官方：（空）</sub> | 2026-11-30 | 2026-12-30 |
| 中 | 臺中市 | [「石岡消防值班臺暨宿舍」的開放時間與官方資料不同](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20190108000009)<br><sub>網站：開放範圍：值班臺及分隊廣場。<br>開放時間：08:00-22:00。<br>參觀方式：平日供民眾洽公用，機關團體如需參觀，來電洽詢即可。<br><br>官方：<br></sub> | 2026-11-30 | 2026-12-30 |
| 低 | 屏東縣 | [「五溝水劉氏宗祠」的官方代表圖與官方資料不同](https://nchdb.boch.gov.tw/assets/advanceSearch/monument/20220927000002)<br><sub>網站：https://data.boch.gov.tw/upload/representImageFile/2022-09-27/1aad3842-8b03-4a7b-bff3-c37581777605/221249.jpg<br>官方：https://data.boch.gov.tw/upload/representImageFile/2026-11-26/94c60f1d-9211-4a9d-8688-6e0792d9d39e/6-2五溝水劉氏宗祠新.jpg</sub> | 2026-11-30 | 2027-02-28 |
| 低 | 屏東縣 | [「內埔鄉謝氏宗祠」的官方代表圖與官方資料不同](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20180723000005)<br><sub>網站：https://data.boch.gov.tw/upload/representImageFile/2022-03-01/621d96c0-03aa-481a-bc6b-9039e2e07238/內埔鄉謝氏宗祠照片.png<br>官方：https://data.boch.gov.tw/upload/representImageFile/2026-11-26/ce3130c5-b72d-4695-8792-2b1bc7c6c791/7-2內埔鄉謝氏宗祠新.jpg</sub> | 2026-11-30 | 2027-02-28 |
| 低 | 屏東縣 | [「原屏東水道水源地」的官方代表圖與官方資料不同](https://nchdb.boch.gov.tw/assets/advanceSearch/culturalLandscape/20240116000004)<br><sub>網站：https://data.boch.gov.tw/upload/representImageFile/2023-11-22/0c8246ef-8e32-48aa-aac2-48fd8067db08/照片.jpg<br>官方：https://data.boch.gov.tw/upload/representImageFile/2026-11-26/bb48d92c-5922-42fb-8bff-bbe4e195cbd4/9-2原屏東水道水源地新.jpg</sub> | 2026-11-30 | 2027-02-28 |
| 低 | 屏東縣 | [「原日本第八飛行聯隊隊長官舍」的官方代表圖與官方資料不同](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20020207000001)<br><sub>網站：https://data.boch.gov.tw/upload/representImageFile/2022-03-08/1ca89cc7-8e1f-4a89-b79e-99ae7749dc1b/原日本第八聯隊隊長官舍照片.jpg<br>官方：https://data.boch.gov.tw/upload/representImageFile/2026-11-26/4e91674d-f84a-4ae6-882a-32fc4457989d/10-2原日本第八飛行聯隊隊長官舍新.jpg</sub> | 2026-11-30 | 2027-02-28 |
| 低 | 屏東縣 | [「聯福磚窯」的官方代表圖與官方資料不同](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20111205000001)<br><sub>網站：https://data.boch.gov.tw/upload/representImageFile/2022-03-02/60233f9e-07f0-4531-9406-2e724506cc22/聯福磚窯照片.jpg<br>官方：https://data.boch.gov.tw/upload/representImageFile/2026-11-26/39a6cfab-e11c-401e-8d09-b293e767d168/8-2聯福磚窯新.jpg</sub> | 2026-11-30 | 2027-02-28 |
| 低 | 屏東縣 | [「萬巒成德京兆堂宋氏宗祠」的官方代表圖與官方資料不同](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20220927000003)<br><sub>網站：https://data.boch.gov.tw/upload/representImageFile/2022-09-23/09f8115e-78e8-4163-90e3-4ce69c02ecf0/221251.jpg<br>官方：https://data.boch.gov.tw/upload/representImageFile/2026-11-26/1294da75-6567-4d3c-a640-bd63a3d15824/5-2萬巒成德京兆堂宋氏宗祠新.jpg</sub> | 2026-11-30 | 2027-02-28 |

### 官方有的無形文資，網站未收錄（1）

建議：確認是否為新登錄項目。網站把同一項目的多位保存者合併成一筆時不用新增，加到例外清單即可。

更新方法：

1. 到國家文化資產網確認項目、保存者、登錄日期與是否仍有效（最後一筆公告是廢止的不用新增）。
2. 在該縣市 data/ich.json 的 items 新增一筆（規格見主網站 tools/newcity/SPEC.md），有固定地點就設 venueId 並在 venues 補展示點。
3. 在主網站執行 python3 tools/build_data.py（重新產生各縣市 js/data.js），再執行 python3 tools/build_search.py（全站搜尋索引）。
4. 執行 python3 tools/gen_audio.py。
5. 更新 cities.js 與 README 的數量；重建文資達人訪查與鄉鎮卡的資料。
6. 各 repo 開 PR 合併到 main；第二網站的縣市先合併 Cultural_Heritage2，再合併 Cultural_Heritage。合併後確認 GitHub Pages 部署成功。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 中・新 | 臺東縣 | [官方有無形文資「Mabcik-雅美族 Tao 貝灰文化」，網站還沒有收錄](https://nchdb.boch.gov.tw/assets/advanceSearch/tkp/20261120000001)<br><sub>類別：傳統知識與實踐<br>｜主管機關：臺東縣政府｜案號：20261120000001<br>公告：2026-11-05 指定/登錄 府文資字第1150247047號</sub> | 2026-12-03 | 2027-01-02 |


## 連結（5）

網站裡每一個對外連結是否還打得開、有沒有搬家；照片在維基共享資源是否還在。

### 連結失效（4）

建議：找新網址取代；找不到就改連到該機關首頁、網站時光機（web.archive.org）的存檔，或拿掉連結並保留出處文字。

更新方法：

1. 用瀏覽器打開確認真的失效（有些網站只擋自動檢查）。
2. 搜尋頁面標題找新網址。
3. 修改「出現在」列出的檔案（多半是 data/eras.json 的 sources 或 config.json）。
4. 在主網站執行 python3 tools/build_data.py（重新產生各縣市 js/data.js），再執行 python3 tools/build_search.py（全站搜尋索引）。
5. 確認沒問題但檢測一直誤報的，加到 config/ignore.json。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 中 |  | [連結連續 4 次連不上：www.tgos.tw/MDE/VirtualDir_TC/Product/9981ede9-584a-4470-8c5c-dbe57…](https://www.tgos.tw/MDE/VirtualDir_TC/Product/9981ede9-584a-4470-8c5c-dbe579d4ecb4/)<br><sub>最近一次：HTTP 403。可能是對方擋掉自動檢查，請用瀏覽器打開確認。<br>出現在：README.md</sub> | 2026-11-30 | 2026-12-30 |
| 中 | 屏東縣 | [連結連續 4 次連不上：www.cultural.pthg.gov.tw/vipzone/Default.aspx](https://www.cultural.pthg.gov.tw/vipzone/Default.aspx)<br><sub>最近一次：URLError: <urlopen error [Errno 101] Network is unreachable>。可能是對方擋掉自動檢查，請用瀏覽器打開確認。<br>出現在：pingtung-county/data/sites-official.json：open</sub> | 2026-11-30 | 2026-12-30 |
| 中 | 桃園市 | [連結連續 4 次連不上：scft.taoyuancf.org.tw/](https://scft.taoyuancf.org.tw/)<br><sub>最近一次：URLError: <urlopen error [Errno -2] Name or service not known>。可能是對方擋掉自動檢查，請用瀏覽器打開確認。<br>出現在：taoyuan-city/data/sites-official.json：open</sub> | 2026-11-30 | 2026-12-30 |
| 中 | 宜蘭縣 | [連結連續 4 次連不上：www.moc.gov.tw/en/information_108_75034.html](https://www.moc.gov.tw/en/information_108_75034.html)<br><sub>最近一次：HTTP 403。可能是對方擋掉自動檢查，請用瀏覽器打開確認。<br>出現在：yilan-county/data/eras.json：sources.url</sub> | 2026-11-30 | 2026-12-30 |

### 連結未能確認（1）

建議：先不用處理。連續多次連不上才會升級成「連結失效」。

更新方法：

1. 想立刻確認的話，用瀏覽器打開看看。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 參考・新 |  | [連結本次未能確認：recreation.forest.gov.tw/Trail/](https://recreation.forest.gov.tw/Trail/)<br><sub>HTTP 403。可能只是對方暫時忙碌或擋掉自動檢查；連續 3 次才會列為失效。<br>出現在：data/trails.json</sub> | 2026-12-03 | — |


## 新聞線索（60）

近期新聞標題是否提到網站收錄的文資，或出現新的指定、登錄。只是線索，要看過內容才能判斷。

### 可能有新的指定或登錄（3）

建議：記下來即可。官方開放資料更新後，「官方新增，網站未收錄」會自動出現，那時再新增。

更新方法：

1. 想搶先新增的話，流程同「官方新增，網站未收錄」。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 參考 |  | [可能有新的指定或登錄：京町店屋群保存與都更拉鋸 北市博愛路93號登錄歷史建築](https://news.google.com/rss/articles/CBMiYEFVX3lxTFBTa3BteVJnblkxR216Q1IzclFvc1R4QVF3ajlXbGp1T0xmSHZreWwtTHduV3h4U05QQWIzNUFVa1BwNWJpMWJwTjNpdDY0eC1uTnZIbjFvVXNCZzlIMWhkNNIBZkFVX3lxTE5IRXlrSkd3SlBoNEo1RlRJbnppNUlPb0htQUpSbXE0WE42SERKQWRWdk5PeU40TFVBREpsQ2JOWDhZTWdsTXU5Y3JEOUw2M3BXclFJeC1NM25kbjlvOG9QcXFVekJUQQ?oc=5)<br><sub>自由藝文網・2026-10-19（關鍵字：登錄歷史建築）<br>官方開放資料通常晚幾週才更新；若確定是新指定／登錄，可先記下，等開放資料出現後一併新增。</sub> | 2026-11-22 | — |
| 參考 |  | [可能有新的指定或登錄：台北博愛路93號 再次登錄歷史建築](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1CTFhkZjBKaVYtemdJQnpLU0dxTkx0RENYVUgwMjRqdWRVZDktMnNQYnlibFY4R24tRkNVRE1aQm5ZLWVDOFlXdTI1NDBWMFVlTHZNRGlFVVJiOVHSAWBBVV95cUxOUEhFdjlQSVlHSjYzN2Y4bkQ1bkFVRFo1NWxOUHBabGQ5d280UjVPcEYwelBzbVl2ZVJLU1dtVWdHMmlvZDVyajNRbGczN0JNMGNYY2VLSjAyNDdLNnh1OVQ?oc=5)<br><sub>自由時報・2026-10-20（關鍵字：登錄歷史建築）<br>官方開放資料通常晚幾週才更新；若確定是新指定／登錄，可先記下，等開放資料出現後一併新增。</sub> | 2026-11-22 | — |
| 參考 |  | [可能有新的指定或登錄：總統賴清德贈匾彰化南瑤宮 盼升格國定古蹟延續百年香火](https://news.google.com/rss/articles/CBMiV0FVX3lxTFBGUkZ2ZTU3b2M2ZEdteVVuTWl5a25nd1dyYnJDS1dQSy01UWV6M3JxVF9PdDVzWnJCOW5UNlhzRU11LU9WQmRiTFpsTnlfQzZvQXIwQkR5dw?oc=5)<br><sub>觀傳媒・2026-11-19（關鍵字：升格國定古蹟）<br>官方開放資料通常晚幾週才更新；若確定是新指定／登錄，可先記下，等開放資料出現後一併新增。</sub> | 2026-11-22 | — |

### 新聞提到網站收錄的文資（57）

建議：看新聞內容。火災、倒塌、拆除、修復完工、重新開放、升格都值得更新介紹或開放資訊；一般活動報導可略過。

更新方法：

1. 需要更新：修改該縣市 data/sites-content.json 的 intro、openNote 或 funFact；改到對話要重跑 gen_audio.py。
2. 在主網站執行 python3 tools/build_data.py（重新產生各縣市 js/data.js），再執行 python3 tools/build_search.py（全站搜尋索引）。
3. 不需要更新：不用做任何事，這則線索 45 天後自動消失。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 參考 | 彰化縣 | [新聞提到「鹿港文武廟」：再現古蹟風華 鹿港文武廟修復啟用](https://news.google.com/rss/articles/CBMingJBVV95cUxNWUx3UWE2d1gxX1V6TzVqd0p5Rk94MEJzaUNNd081VU1UdEptdk1nRWFiald6dF9mclAzZHNWd1doVnR2SzVPUjVrMjhqbzVzR3pnbDFKMzM2SjBkcTFvczN4VC1mSDVBZkFFeXg4SEJuQjNUT2tjd1JtZk5xRTBHSE9Ra29RMEtKV0tPWHpMb184VEVGSUVHd2thQmxmYnNYdnVVSy1INDhFa1VjOS1JbVRvdkZxWDhPR0d4VTRmTzlCSWp6endUSi03RGpRcVZJeVlwWWFqajE2aGx6elVYNmRxX1c3TFBJck9nWmg0b0ppU2F6Tk16Q0piT1dfNWhnV0lXdnlBMmhLT2Q4T2M4T1FzYmswOGFBZGY3ODNn?oc=5)<br><sub>新唐人亞太電視台・2026-11-07（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港文武廟」：彰化縣定古蹟鹿港文武廟修復竣工](https://news.google.com/rss/articles/CBMiV0FVX3lxTE9ZREdodXZOdktzUlhOQndobGY4YzRNZmtCaENUOG9nN3Byd3lFcmpUMnFxa0V2R1NHcmkxSjUxRmZVUkgyZlQ2RFRvQ2d1T054bFRsTldQNA?oc=5)<br><sub>焦點時報・2026-11-07（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港文武廟」：彰化縣定古蹟鹿港文武廟修復竣工- 社會新聞](https://news.google.com/rss/articles/CBMijAFBVV95cUxNNXVWam1YZkUtaXFURkZOMk5abHJKYjRqUGRpNTAzRFoxd2RBZTNxaGwxQ2RpRFlEREZORjlqX0pVWWIzZDVQN25RMEcxNlRWSDBCRkxocTdxbTdKSDNUM1lycTkzbzBNTE8wdnNPelE4aTFNYUN4VTFia1VOSnhNaFVfTXBra1BvVFFzMw?oc=5)<br><sub>PChome Online 新聞・2026-11-07（關鍵字：古蹟 火災）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港文武廟」：提早半年完工 鹿港文武廟再現風華](https://news.google.com/rss/articles/CBMia0FVX3lxTE5SZk9zNFFONXNFRU1UZ0J1UDh4RkQ0MEpNdmVzeGkwV3NwbDg0a2FIZExGbHBOYnEwWnpFMm9IMEFRaE1yVHVZeHp6Y3pxWThCWkJsQkU3LWJpdUgyYkR2QW82TTBHLUJxMTRr?oc=5)<br><sub>中時新聞網・2026-11-07（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港文武廟」：鹿港文武廟修復完成 兩百年歷史古蹟重現昔日風采](https://news.google.com/rss/articles/CBMi_wJBVV95cUxQcVp5TThjcGV2Q3FzaGxUeHdrN3NHblRUMUNNT1RTV21iR2lTdmdYcDEwSTBHTGZTV3hEcnRadVM1YU5xWFZtUW9DU3RyRklhYUFsWlNyUVY5cmZVaHRVQ094d0dLaGc4UEszOU0zR0hMZUlYLWhFUkdlRTNWT1JBNHRlc0gyRk1xeGdDdDdHaVpLdS01dVEtdTVTZndKUUlZRGpxUmxwdlE0d19nVFcxX1VOd25HeTRINE5BZDNaSDJxa2tSYjhSbzdOQmJFMGJGOEl2RTBfeFZpWS1xaGExZ2lnY2xuSUVncE1JSFFaRGczdW5fa1YtclE0eFdoeVN6eHVLaWY2dGhKMkhJSmxLZTlnRnZsWDgtUFJLdUtyU1VmcUZub0ptS3ZOSUMwNFo4Nk8wV1ZQNFU2aWs1NTAyVDlVQ0lYeTV2U1hMWlVLQmRkS2JrendGS1Jvd0JYVTBtekxid1Nsd2k5UWVIWkprUVFPM1haOV93X2lFRzRsMA?oc=5)<br><sub>台灣好新聞・2026-11-06（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港文武廟」：鹿港文武廟修復完成兩百年歷史古蹟重現昔日風采｜ 台灣好新聞](https://news.google.com/rss/articles/CBMiVkFVX3lxTFBtSnJJN25YbHFyXy1VdUVPaktMR0Z1ODdEbnBMVlpoRjBEa1R5WnVRVzNWRU91MjJLQlktRkJYZy1HVmRYcVU1VXJoMUdNcmNNZzhWQndB?oc=5)<br><sub>LINE TODAY・2026-11-06（關鍵字：古蹟 火災）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港文武廟」：（有影片）／新舊共存、修舊如故 鹿港文武廟重現歷史風華](https://news.google.com/rss/articles/CBMiV0FVX3lxTE1QZlpSeVZKQmJtT1ZXTTIyeklUMVFVcS10RHh4YzhfWXhJSFlIX0Z5SDNyLUZ6R3NLNWV0LW5EdmVSU05tRnpzdmNpaW10U1lBWEoycDVvMA?oc=5)<br><sub>觀傳媒・2026-11-06（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港街長宿舍」：「鹿港街長宿舍」修復完工重新啟用 成為鹿港深度文化走讀新地標](https://news.google.com/rss/articles/CBMiVEFVX3lxTE1YRXhDd1M1bEVnTzFRcWUzVm1lYXo4X1F6VVlnSEh0ZV8xdDdIS3RLNzhhcmkzOEo1OWFGdEZEWDN6VG9UWHZLa2RDbWJLR2xKZ3UxVw?oc=5)<br><sub>新頭條・2026-11-13（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港街長宿舍」：風華再現！彰化歷史建築「鹿港街長宿舍」修復啟用](https://news.google.com/rss/articles/CBMiUEFVX3lxTE9nM21fZ1hkQ0tlUDRLRzU5M0JLN3J1SXkweGE1N1dKRXFRVExVTXZEQ1pTbGNWVlUySm9Dd2JqLUhqRzg3cVpzMTNwLVQwR3ZK?oc=5)<br><sub>兩岸好報・2026-11-13（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港街長宿舍」：風華再現！彰化歷史建築「鹿港街長宿舍」修復啟用- 生活新聞](https://news.google.com/rss/articles/CBMikwFBVV95cUxQdEFKOVhsMTFxZWJmeXp6UE53Ym43bHhPakctX0NDSE5YYXRQdDVhU0FUZ200WU9WRXJPa3c2ek95ZDdrQVpDbXpaY19EZU5kU1VPR1ZOeWpiSkZuQVNWcEljY1BSbktOX1hXVFR1WjdDT1ktVnN4UTdYUE1xekhHd1BmdlNoT2gxckxpem53WlJpMTQ?oc=5)<br><sub>PChome Online 新聞・2026-11-13（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港長源醫院」：討論牆 ｜ 鹿港長源醫院獲得指定為古蹟及登錄歷史建築](https://news.google.com/rss/articles/CBMieEFVX3lxTE56T1Z2YWJXYzlWZ2p2bFZFeW5wVGNmckt6UFFSdjZzV0NFbjdHNkMweGd6ck9ZVEdZUURrcWVJcmR3WXpyeDhVRkFGR3FSRTd1eDl6VlB1NjFaLWwyNXVPRVZEVE1yUUtWVkRnR3huREUyR2R0UTlOZA?oc=5)<br><sub>LINE TODAY・2026-11-28（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 嘉義市 | [新聞提到「舊嘉義市公所」：【建築】舊嘉義市公所——從歷史見證 到現代藝文空間的重生 ｜2026](https://news.google.com/rss/articles/CBMi1AJBVV95cUxObGlzc3FOODZxMlhqQVR5bUpZNTcxSkl6RmhsMUxPUkY4Y1Z6d0F6WlZxSXJyWHJncWQ2VlV2OTJ1QVhRUFVBeVRJWHo2SHJhUG5iWmVFLUx0OHptRm43Q284NEd2dGFfR0N2YURSZ04yVkloYlc5RERGbXp1NmtDRUdaeE5TT19sWVJxdUhlR2hjaExvaVZtYjNaZHpmc1A0Z3ZmT2pTdlk3d2ZuN2hDeWpUaUNJcHVhM01KdFY3WnllbGU2TW5PdmVlZks2UFYtTV9tdTl0R2pkUTMtNF95VjFnbFMwQ3NmMWp5WndpZzNUbXZRTVp1M3FEajhvUjBFVEp0MFJ4a1FHNXpCQXN1Uzc2WnI0bUpsYm05eF8weGVNT3dudmhUa3ZvZU02LVBfdTJESTFhRjIwT2R6eUU5ekRpMVB6VGdBZHF3ZXdMQnVMUnpl?oc=5)<br><sub>The Culturist・2026-11-13（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考・新 | 嘉義市 | [新聞提到「舊嘉義市公所」：舊嘉義市公所完成修復 名稱掀論戰](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5EOUFyVjgxbElTc3MtN3Znd1pjTnFXelRJWjhBa3FYX3FGOXg5MHNLek5fYk9BeG5KSi1WbVJMYjh2a181MG9QbFFFenJFRndGWWl6WVZwRTQ1V03SAWBBVV95cUxOYnVSVkZEam4yWlRVZ3J0a01vbDBPTU8ydnJ6eExyWTBVUGp5ZTFUczNkV2ZSd0h1X2J5TjRrVEVGQmtIYVp3Z3lDS3BxSHI4endjUEM3UFk1dVZzeFJJT1o?oc=5)<br><sub>自由時報・2026-10-30（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：斥資2.7億元修復 橫跨雲嘉百年復興鐵橋啟用](https://news.google.com/rss/articles/CBMixgJBVV95cUxOVDhCTFh4eWdPYkdRZXNQcF9qZGlKSjNUWVZldzRaeGRPZHZqMXM3Rl9MamZSdGV4ZEUzVHdNSEpsY2dlYVJRVlZTOW1mMUx6MEVmZ0RlSnloblk4X2t2TTg5OUVxeTF5dzVWOGdVNXdmeVBBYlJGb0JQMi1XbDBjYUlTWHo1SmRfUFczUnE3MjZSZDM2b29BdmpubEozSlI0UzlGSi1ZMFdoN1pWQ0x1dWd0a055bDZDdWxxcndybXRXU0tYR05lTVlsS3JQeFdmZXBIVGNjejhtZ29RSVZJOThIeFdzRU9ySDRhTjQ5NFVzWFhIQ3JlWkVFWnpnWHJ3Z19oa2loTlNCVm9pcld0dVdSVnN6M0NJeU9sTW5NaExiODN1TFFFZk5wcmozOFpwLThsSkR1cWRubmstYktzMGM1MGtfdw?oc=5)<br><sub>新唐人亞太電視台・2026-11-13（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：橫跨雲嘉 百年歷史建築「復興鐵橋」完工啟用](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5NaS0tYk9yaFFZYWdFY0F6bGY2YV9mVTFhUTBYRklLVkJ5a3F1cE5QVHpBaDRFSkVPSmlxMnV0WDRuelNOcENqZE5fbGJ5ZWtDRnc?oc=5)<br><sub>蕃新聞・2026-11-12（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：橫跨雲嘉歷史建築復興鐵橋啟用耗資2億餘元修復｜ 地方](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5hTFNkTWliOWJwbExfc2VsTnJOWWFheE5yUGlQZTRfTjhoNDQtM1hmUTRZcnhSNnp0b3d4NlZQQmluTk13aXo1MU1HSjktM1R3eVhPNHFBVllzQTdFV3pr?oc=5)<br><sub>中央社 CNA・2026-11-11（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：百年復興鐵橋修復啟用！678公尺鐵道景觀步道串聯雲嘉觀光](https://news.google.com/rss/articles/CBMiV0FVX3lxTE1zQldLYW5xdFlyd2dRX1FtUzdnN0Q3Mmc1XzU0bjU5c2t2WUxGdnFvWHBHcEh2dG9QY2VpTWF1OHBJZXhIVjc2eGdLdDg4eVRSck13eWN6TQ?oc=5)<br><sub>焦點時報・2026-11-12（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：百年復興鐵橋修復啟用！678公尺鐵道景觀步道串聯雲嘉觀光- 社會新聞](https://news.google.com/rss/articles/CBMijAFBVV95cUxPNUhidVJBdExqZmhhdlRyZ0dZbUNFRk5GaVVyWTNabVBqaFVWSUNmamdFZGhMcDF0YjBRNlhoU3dYN0FVTk1qVlp1d2tUSFhRczJnejFsNmo1cDZHb2lYX0YtandwZFFXTUNtSlF5NXZQWGtlVTMzbEJZanJUZjNtSlFLcDIxQjV1SU1qTQ?oc=5)<br><sub>PChome Online 新聞・2026-11-12（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：百年復興鐵橋修復完工啟用 斥資2.27億元串聯北港新港](https://news.google.com/rss/articles/CBMi4gJBVV95cUxPTU9qZjNjcTJJdEVZLTMteFJMQ3VUYWlRUU5EMUszTVRFdEVTLTh4enAyd0VZZ0pzZHZVbEtvMVNnOFllNjFQM2tXcGpJeDFnS3VZYVZKUzRIS0RoVVFnYmZhOUU4OEgyZExETmI2ZUtxVkNDSzBmejV4U2dXUTB4ckZVaXZIVnY3SVFBYmpFTV9xdE5kSlFDYUZTdVJyQzB1R1hUd3czcXpsYjFpOFJxWUFaQk9uTm44a0F0NXVHZS1wLUFlTUM5eEw0X1o5bjhPdEs3VXBqSkFybmNqMjlSU2V3RHZ0LS1PNnpweDR6TGlKUE9IdmVvMHl3WjRiWGtzeFl4WFNKbmNSZThtVWx3LTVSUzZPcWhJNWR5NEFEcGxnQVBsUWRldHBxNUhBSW04NFQwc0xYVGpHaHY0NktqbkgtcUJRN2dJSGJ6OWNzZW9zXzNDay1YeU94dm9JQ1EtNHc?oc=5)<br><sub>報新聞 Mega News・2026-11-12（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 金門縣 | [新聞提到「永昌堂暨浯陽小學校」：百年古蹟永昌堂暨浯陽小學校修復上梁 融合中西建築特色再現僑鄉歷史風華](https://news.google.com/rss/articles/CBMif0FVX3lxTE5Lc2Ixb1pwX3hXdGNUTVFXZ3lTc0RoYnlOQkV0R0pZOXJnSVc0U2MtNUh0QnpHeFBMdUcwQkhpT0h0cEJ4Mm01U0ppZ1VpWnBJLWxMQ0c0bEszU0R0TEdFT3FKR3N2NHZVb2tEWmdOc3J4VGwyaTJCNG1YSDF5R0U?oc=5)<br><sub>金門GO資訊網・2026-11-10（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 金門縣 | [新聞提到「永昌堂暨浯陽小學校」：陽翟 永昌堂暨浯陽小學校修復工程舉行上梁儀式 老建築新生帶動聚落發展 陳福海期許風華再現](https://news.google.com/rss/articles/CBMiWkFVX3lxTFBLcmRFbVV4aUMtTDRyNmNaUjg5cHI3QWpWS3NQNkw5U1IwQjBvbGlTV2hLZDNWREtCY1lnaGtqSG9PSkc4WnQtTHdod3VLd0E0QXZSVEY3RmF1QQ?oc=5)<br><sub>金門日報・2026-11-10（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 連江縣 | [新聞提到「馬祖老酒文化」：馬祖老酒文化躍上紙本！《島嶼釀：馬祖老酒的記憶之路》11月14日新書發表](https://news.google.com/rss/articles/CBMiR0FVX3lxTE5oTU5COFJCZDNHLU1BUTdhTWZNZFNHaXdZb25Dd1JKSy0tYWpBSnlCTTl0cG1QdVpSNjFtOXhjM3Zac3Vkd3lj?oc=5)<br><sub>台灣新聞雲・2026-11-13（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 苗栗縣 | [新聞提到「南庄田美永和宮」：守護客家百年信仰資產 南庄田美永和宮修復工程啟動](https://news.google.com/rss/articles/CBMiVkFVX3lxTE5lU2NPWlJlZFlGMkE1T2c0TzdRaC1qeGVUZ1FoUm5aTEh3MG1iaVUxZERZSkNOU0MzLUExV09tMEhiZzFKQXpsWHpUNEt5QWJZbEFHOTV3?oc=5)<br><sub>中央社 CNA・2026-11-14（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 苗栗縣 | [新聞提到「南庄田美永和宮」：百年歷史建築南庄田美永和宮開工修復 總經費5550萬盼重現風華](https://news.google.com/rss/articles/CBMiZEFVX3lxTE9PSndfREk4NlVReWdpVUtTSDU0dDVoZkQ4RWVVSDR3dzJfS01wUUgya3dmdkdCdV90OXZ1a0FoS09CZTE1QUM4dWhWNmE5bktWVGVGSkNVRW1ISzQ5dnM1dm1ZT1_SAWpBVV95cUxObm81ZE41XzN1ZWw3QWctaS13QmJyZE1mUEwyUGxMUERvcjFZVGJwaDJOSEZsYkNEdTg4bWZDSGgxZXBGUmd3NC1wOTMyUzRYaUNudTNvRGdtY1ZZRjZzQXBPWEpIUm5MUXRB?oc=5)<br><sub>自由時報・2026-11-13（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 苗栗縣 | [新聞提到「南庄田美永和宮」：邱俐俐為南庄田美永和宮修復工程祈福 預計117年3月竣工](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5jakNpRTBkNWw4S05XVlBsR011aHJTSjNoajFnQnhqeFdWdENzMmhnbHJEY08zYUs2UVRzUEdrLUdUM2gtbmlPSTZnTjk5QUlBc3c?oc=5)<br><sub>蕃新聞・2026-11-14（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 苗栗縣 | [新聞提到「通霄神社」：秒到日本！通霄神社列古蹟保留石燈龍.拜殿格局- 地方](https://news.google.com/rss/articles/CBMibkFVX3lxTE8xZ3duYWFfQ2xfdmJfcnNERVotNzhkY1AwXzBoVk9EMmkwMUlLaE92MENtQkpmWUpIbHBzeXdxZmFiRXhMLTVzZlhZS1hmV1ljOFpEOS1HUzNCZG5CN3J3NzlUWFYyUmtIV3Bldl9B?oc=5)<br><sub>華視新聞網・2026-11-18（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 苗栗縣 | [新聞提到「造橋車站暨附屬宿舍」：全面優化造橋車站周邊景觀 百年日式歷史建築群環境改造工程今動土](https://news.google.com/rss/articles/CBMiUEFVX3lxTE12WFlpUzdGUjU0TWJtNjBiUlk1c1dtbTJYc0xiNXl3NWtUdG1yU19Qd3lVUFBVT1lVTDZKMzVXTlIwN1dyS1l0a3h1alhsZ2dC0gFWQVVfeXFMT2tISXM1dTN0ZkpDTlBsRTc4UnBFSk5rRnI2eHhtc2FKTW1tdmcycmduNkc1MmZZeHU1TEJBOUpWZmVpQ0pKRXRQLTgzbkVtTWlmY1p1UWc?oc=5)<br><sub>UDN・2026-11-18（關鍵字：歷史建築 火警）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考・新 | 苗栗縣 | [新聞提到「造橋車站暨附屬宿舍」：百年造橋車站周邊大改造 拆老舊宿舍闢157坪廣場](https://news.google.com/rss/articles/CBMibkFVX3lxTE5QYWJCTzdYci1KLURfZ3RLY0VrQWQ3XzFFNWhPM3o3b21SOGIxamtsUDd4R0hYbUJjSUFlT09lRmoxRnh5SGRVYWhjY1czaVQyOWhveGtaSmtFQlNjd0E3MzV2ejFTcFcwWUQwcGJB?oc=5)<br><sub>中時新聞網・2026-11-17（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考 | 苗栗縣 | [新聞提到「造橋車站暨附屬宿舍」：百年造橋車站迎新貌！串聯百年日式歷史建築群 打造157坪集會廣場](https://news.google.com/rss/articles/CBMiZEFVX3lxTE8za3Z0RFRHbDl4cjEtN1pXRk5aZXRsVlE4RXViWEpnQ1BFd1hNRXJTTHZhbWY4QklDbXk5MEs5Y2lnaURLUEZaNHlGQzBmMmdlOGdzM0lWY1BvZ3RFaFByX0owV27SAWpBVV95cUxQVkxRVXFRVmt4UzZJNjR2ZzVzejEtR3dnY2NHR1RfLWh1RlRLSWZKdHdPX3l6WFluX2ZiNHhWOU1BSmFmNnFjU2FweUYwd2N6YU9FV2tJTTd3SFZPQXNmc0xaT1djVTNYTW1R?oc=5)<br><sub>自由時報・2026-11-18（關鍵字：歷史建築 火警）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 南投縣 | [新聞提到「草鞋墩雅舍」：歷史建物草鞋墩雅舍修復再利用工程 啟動](https://news.google.com/rss/articles/CBMirAJBVV95cUxNdlNmZ3lqbWpKT1h3X1duUUR1Sm51eGMwVldhOHVSUnZWOU1HOG5lRWhQNDhaa0JLSkh1Tm1GWWV0bV9kUlFLMXdWYmJrdDJOcFh6Y20zLUVtWkZYekt3X1lBN25ZVTd1ZEdJZ0kyT3RJbXFlV3NGTGV3bk9vb201Qk1MLVpvVkNzZmEwNzhWWkpRUTZKdHNuX2hoMG43SzlsOF9Jd2lMeXd2SGRsSjk1N2RDbU9xZXVQd3pRa0ZoOHZzOTA1S3VyOVMyZ0ROT1pvdFRKbXFyX1U2TW82UndNMWJiT3RlOVFwRTBSR0l0MEhoT05xektNNE1pLWdtTVJrVllVYXJFUGVXTGZYRjVYTW5pbTBMU3FPU25XUDdUMExhUkJTX1hndnltV0s?oc=5)<br><sub>Yahoo新聞・2026-11-24（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 南投縣 | [新聞提到「草鞋墩雅舍」：草鞋墩雅舍修復工程啟動 重現草屯木造官舍風華 ｜ 台灣好新聞](https://news.google.com/rss/articles/CBMiVkFVX3lxTE4zNVUxVWdaNmpkUG01LXJnYldJZEFLSl9BU1ZqUE8zaDRQb2E4SG9JM2ltX19Pdk9oWTJPY183ZldHNzVoNU04aUlwUnJjLUp0Qlo0VFNB?oc=5)<br><sub>LINE TODAY・2026-11-24（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 南投縣 | [新聞提到「草鞋墩雅舍」：黑瓦、雨淋板復舊！ 日式建築「草鞋墩雅舍」修復啟動](https://news.google.com/rss/articles/CBMiZEFVX3lxTE9YUDVKRUFzcnhFR0JLXzQ5NzN4eEhvWmxzbUVBVWtLRWtTdHh4N3ZhTnI2cFJLeGk4cHJBbHliTFM2eS03S2lfNUU3ZW1xTVB2Xy1pbHZQaXZEdHI5cWczWlZ4MEPSAWpBVV95cUxNWDB3UnJlRDJpdjlnamFyZlRrd2ItQ2hlUTE2M2FvamFYRC1ZeFBHczhuN3ZQcFdVbDVsODVyTWlrVV9hd2NkbVBLWUNDaWVjVHZtTzZQcEc1RTJfTU5LVk1mcXZLdlU2Qnln?oc=5)<br><sub>自由時報・2026-11-24（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 新北市 | [新聞提到「林口迓老祖」：林口迓老祖10月31日遶境！顯應祖師會媽祖 11月1日過火祈平安](https://news.google.com/rss/articles/CBMizwJBVV95cUxPeGZ6VXB6OTB1dlZicHUtZGdGOWhpMnQwMmJqYTVRSzdOTUswSTZoemEtMnJoMC00RFRqYWFlZGFHdkdGN2hLYXQ4SzVKTENrLW9PTjlXUk5GVm5hc1U0aTdycDBtSEtLWWZTUno1bmdNdjl2elI3dlpsMWY5RU1Ldzk1YmpTSDBDaS0zNlFNbGEyM1BLcEhLeGNOU2RtWEMtSUlTV0FlU29tZWlDYkd5MnREeVBTTVczTFdlRnlGSWtRQWo3dS1jRUFDY3VDaUREcm1PemdEdnJLUVBtOGVMdGcxYlJ4Y1lfam8wZ1BQZ3lDeUsxWDd3RDczeXk5WkRJMXY3X0FzcVJRajRoUGJWU2NfQlRUSklDWnZlX3BrajBlTGt1OHBDMktBSjR6TEFUWXRlVEE0TktNamx6Y2pGOVpYNi1HYTdrczBwZmFnbw?oc=5)<br><sub>LIFE 生活網・2026-10-29（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 屏東縣 | [新聞提到「屏東市勝利新村、崇仁新村（成功區）日治時期軍官眷舍」：屏東再獲4.76億打造「潮州、東港版」勝利星村 最後一塊拼圖曝光](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1yeUFTVnc3M1FweExsZ1FaVkEtSERCMUVwSGFBTGRZbjZJMVJ3ZXVXQmZwOEI2TFBTR2t0cFdFNkg1NGNnRERWWHFvWGhqTFBhamtRekdvRVR2VEEtUm5Z?oc=5)<br><sub>中時新聞網・2026-10-22（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 屏東縣 | [新聞提到「屏東憲光十村」：屏東獲再造歷史現場2.0補助4.76億 修復憲光十村潮州東港](https://news.google.com/rss/articles/CBMiUkFVX3lxTFB3TmVFbGRUUWdVa0tkbk9sSnBJeTZLVV9tU2hNNlB6RkZiMk1hTm5ucEh2YXdXQUV6dzAyNVc2TmhNQmtoUmlTU2ZYTEpSZncwVmc?oc=5)<br><sub>蕃新聞・2026-10-23（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 臺中市 | [新聞提到「翁子公學校校舍暨宿舍」：翁子公學校修復落成：老校舍續教學，日式宿舍規劃客語館](https://news.google.com/rss/articles/CBMiYkFVX3lxTE1ua0Q2UE12dGROQjlSekk1QTNIcnR6b2NFejFtZHh4OGxGeU00OUtwV085dXpTZldtWGxCUlVISE41VzRRZy1QcTdxeXU2UTdsY1M2LVI3UkpwSVowVVBZblpB?oc=5)<br><sub>moonvoke.com・2026-11-21（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：台中州廳6年整修斥資6億！盧秀燕市政會議移師百年古蹟 打造文化新地標](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5fU0JIY2J6elJrVmxNbDVEOHU2RUFhTHQyM2pCRFRuOC0wVG5nRG44S2Z6QlAzS1d3b2VIQ0twTjZNZ3NuNW1zSG9PMFB4OFNoRVE?oc=5)<br><sub>蕃新聞・2026-11-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：台中州廳修復完工！盧秀燕市政會議移師百年古蹟：修好了就要活用](https://news.google.com/rss/articles/CBMiZ0FVX3lxTE05OXZ4M0xqRXVjZGM3VHhWWDhhTktVenJzWVNGX2RGY2FjNU1GMkR3NHFnODlrUkFHbXFIM2xkQWdEY25qbHZGWC1ZUl83MGpyNWZtV0h6ZUZzWGFfVDVCOHlDdmh5dXM?oc=5)<br><sub>新華報導・2026-11-03（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考・新 | 臺中市 | [新聞提到「臺中州廳」：台中州廳修復延續百年綠建築智慧 融合現代永續設計](https://news.google.com/rss/articles/CBMiUkFVX3lxTFBVeXAyOXpoZTdLbng4Z1VCcElIVExTRXhKLVVLNGVBSVVyM2VNYm1vZzI5TDJmcmpqdzdfbUpmdERIYTNPQVFuNTZrUFJYT2JmYXc?oc=5)<br><sub>蕃新聞・2026-11-12（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：台中州廳斥資6億修復完工 盧秀燕移師百年古蹟開市政會議](https://news.google.com/rss/articles/CBMiUkFVX3lxTE1FSEgyMUllRXJFcWtucktMaXFhYjNOd1laWTJTVGhuVnI2OThBM2pqSk9JSk50SXhQc0JyNElCYXI3R2djdnFURmFiWnpfdmg2a1E?oc=5)<br><sub>蕃新聞・2026-11-03（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：從官署到文化園區！「台中州廳的前世今生特展」邀您走進百年城市記憶](https://news.google.com/rss/articles/CBMiTkFVX3lxTFBoMFA0R1NrRkRxeUEzVFpkUTRoanZCWGp4VVRSODhYR29MSG1WSUpaRDQ4UFZ6azhkeWFGaXlocDlpYXBka0RrUmxwSzl6QQ?oc=5)<br><sub>享新聞・2026-11-29（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考・新 | 臺中市 | [新聞提到「臺中州廳」：從官署到文化園區！「台中州廳的前世今生特展」邀您走進百年城市記憶- 娛樂新聞](https://news.google.com/rss/articles/CBMikAFBVV95cUxOSi1WMU1aU2tVc0pxVEFUSEhsaENtdjloYW1vaG02T1dZTEpCYnltWTdpYnpVZXh4cXNkb0MzWlNUMVJNMWRqcVR2TEgtNWpFbndfUW5vUXc4Um5ISU9IancxUi1FUDJYMGtzR3FyNHJrOFJLUjJzZURKYzlxLXVDNGpNSDM2amQ1WnBTRmZURVQ?oc=5)<br><sub>PChome Online 新聞・2026-11-29（關鍵字：升格國定古蹟）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：百年台中州廳修復啟用盧秀燕：讓古蹟重現風華- 政府消息新聞](https://news.google.com/rss/articles/CBMiigFBVV95cUxOTWtFRFdCZlpEcldvVnI2TC1vV3ZJZXo2aVVZenFyNk9KT05DZmlwT3UxUElzNUthTDhVdUdCQmlWbmNXV25zMEx1anM3N0hJQmJzSEhydWNzanJ3Q3N2a1JGSF9tZ2s5RFRTdlItN1lQZmlUTk5TRjdRT1JodVNEUUZRa2stZ25UMFE?oc=5)<br><sub>PChome Online 新聞・2026-11-03（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：百年建築打造綠色建築智慧空間 台中州廳修復融合現代永續設計](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9mSTdNeE1BY3RKSVhTWjc1UzJQOVFzNkg3MEo1ZnFoMzRFZEx5cUJnbWd6MFJidFRFcnRublprdkNMdHlEblpHaTIzQmU4TkxvdVE?oc=5)<br><sub>蕃新聞・2026-11-12（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考・新 | 臺中市 | [新聞提到「臺中州廳」：百年建築藏綠色智慧 台中州廳修復融合現代永續設計 ｜ 中廣新聞網](https://news.google.com/rss/articles/CBMiVkFVX3lxTE9aRzBmOXNCV3ViTlhUU2FHdHppal80QW0taDNybU1QbVlHbHQyS2dNSXM2YTR4aVYtYy1kYVowOTRseXZHQlFNX044RlBFTXNuWkp5cnhR?oc=5)<br><sub>LINE TODAY・2026-11-12（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：百年建築藏綠色智慧！ 台中州廳修復融合現代永續設計- 社會新聞](https://news.google.com/rss/articles/CBMijAFBVV95cUxNMkdLUmp1dkpRWENPbUozdDBiQ3dQSl9taEh2VVViYXF4QXFmVjctY1VDcUM1NWc3enNZX2tRVGFyWkF1NEZ3M0pzeXhTSkp3LUpxLW5pdEM1dU95aG5ZRk02N2xlMWR5X0xBVUR3X2JGdm9vZEJtQjRHXzJoR1VCVEMzVTRUaVNlQ2dFSA?oc=5)<br><sub>PChome Online 新聞・2026-11-12（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：百年建築藏綠色智慧！台中州廳修復融合現代永續設計](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5IcU9kTzN1aVRLUkJPcXI4VnBXS2p5aVItbU9Tc2pUZGhxVDJpZG1UVWdxb2w0cTRpMGxzRkFPUlloSmZQaGNKQnZfZ01vZXRwU2VKVVREVUpYVVhQM0dv?oc=5)<br><sub>臺中市政府全球資訊網・2026-11-27（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：綠建築是現代發明？ 台中州廳早在百年前就做到了](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5yZjZ5MnZWVEEtanpqRzFGMUkxMGx6S1hnT1RpZHBLVGVHbGEwbUl0Q3FicnowVWREandIMUdKWF9TM3B0XzFLTDZzYVptbnNhUnc?oc=5)<br><sub>蕃新聞・2026-11-12（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：臺中州廳修復 融合現代永續設計 ｜ 青年日報](https://news.google.com/rss/articles/CBMiVkFVX3lxTE5adlM3clBMeXpseGNmUlBoTUo1Uml0YzBBVUZ2RWtNTG1KNzNTMExHem0xbWVHeGxJLV9EeURNcDhENHdBTkpxWERuejh6M3pqVFZldmpn?oc=5)<br><sub>LINE TODAY・2026-11-17（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 臺中市 | [新聞提到「頭汴坑警察官吏派出所」：中市太平兩里新建活動中心啟用 頭汴坑警察官吏派出所風貌重現](https://news.google.com/rss/articles/CBMiUEFVX3lxTE1SU1c0djgxYldNTEg3NGR0NDJyV2hPWGFFVl9WaWljc2pSVG9kSkFiYzA1Z2J1bFFaUHYzNTBIa1B0UjN0WE91aTNFZUh0NjAt0gFWQVVfeXFMTjNwai1FVW4tbUY3U2xQNlRCQ3pkTVRLRXZFWXFyOE9pbWhfREVKa0R0UU5LeTB0MXItd3owNUpOZlJyeHhQb0IwcGdrLW1WMkRmbk16U0E?oc=5)<br><sub>UDN・2026-11-19（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 臺北市 | [新聞提到「西本願寺（鐘樓、樹心會館）」：萬華日式老屋回歸！西本願寺輪番所整修2年多　變身茶館重新營業](https://news.google.com/rss/articles/CBMia0FVX3lxTE9oYXZHZHMwT1JfazFRNmJmQW1Pc1VMYXRvMWhFWGpJeVVaZk54SmU5NURKQ1BsMDl3MFJQMTBrbGNHc0hva3BScUFYT2dFNkZGMGFqY05WbWI5cGNTWFBoTTVKMFozREYyYnRV0gFwQVVfeXFMUDU1Q01Wa1NldHZ5N1Y4QllwbEZIRGg0U2hrWkpEaE9HREpsR3lCSGk5VFkwQjJwdllyM2w5Tjhoa3RBVjVmcEc1SU1Ma0piVlIzRE0yNlZHaVZMdjhZWVlBcVBRbzZ0Q0xVWnRTYWNRWg?oc=5)<br><sub>好房網News・2026-10-21（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考・新 | 桃園市 | [新聞提到「大溪蘭室」：桃園文化資產保存展豐碩成果 景福宮、大溪蘭室勇奪國家級殊榮 ｜ 桃園電子報](https://news.google.com/rss/articles/CBMiVkFVX3lxTFBHa3BDWDQ5R2ZTeGhaMUZJY1FmZXNNREx1X0NONzFCMjN3NFA5aWJKRWZESDZPTnR0X3FtNDhWZEVLdy1WN2d6QmpPOXdRdVNGSEFMYVR3?oc=5)<br><sub>LINE TODAY・2026-11-25（關鍵字：重要古物 指定）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考 | 桃園市 | [新聞提到「桃園景福宮」：桃園市副市長蘇俊賓主持會議 桃園景福宮、大溪蘭室獲國家文化資產保存獎](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9xcjNyZFlqZVdhX1hsMG9rd3l5WGN1VE84VENWdDlYWFY2b3Y4RGRBdmVhZzk0TDQ2NlBvd3Y3UlNOX1dicWtfZHFiUnZVWlhfU3c?oc=5)<br><sub>蕃新聞・2026-11-25（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 桃園市 | [新聞提到「桃園景福宮」：桃園景福宮、大溪蘭室雙獲國家級肯定 蘇俊賓：公私協力發掘桃園精彩文資](https://news.google.com/rss/articles/CBMi3gNBVV95cUxPZm81Wlc4TmpFOW4tdFA3RExiRjdTNlNqYmdKUFgyNTBXN2tpUGo5aHhGc0p6VWpsNGNsMGhNTUQ1Ml91cHBSV0ZuU2xucU1Vc1ExeXhOTXdjb1MtR3oxUUFvSHlsY1BDSGQ4NzdtWm5vMDRpV2ZkdnU0U3ozYnJFV2hfeG5ueE54TGNPd1lBMzd2RnQ1dGRsa2dMczdoU3I1Vl9mVmI0eXlCYlg1dWMwMUI0aXJCekFCTTJmTFpNdGpTTG1pNjJVdXNLQkZiOV9LR2lvbU12TWpqZ1ZvMHhGQXZWZE13aFZtT0U4Vkd4Undad3pYY2swUWxTLW1rSnJZcGxUcE9WT2ItdjNkamdPbnJ1bmN3UnFZbXBteTNRNWpjWGhEN24wamROSkpJWjd2YzM1Y1U1Y0owd2JORm5teDJpT0MtbVV5dU1qMTVVOUlfeV9aTzdaN3hzUW1xamx3NWNIRGotTUFWWWhyZ2tWbHpER29DNk1YeWRKd245N1Zwby1fTjRsWU1IN3gyQzFhOFhPdHdsNFljcWJFT0VyWWpmZmd6eWZPc0NZYUxiSGlHeWx3V092Z1JkdXdsaHBrM2VsQXRkT0dnYllmZk9nTERJN2oxMFNGOWxSXy13?oc=5)<br><sub>台灣好新聞・2026-11-25（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 雲林縣 | [新聞提到「北港糖廠」：不只到朝天宮進香！北港糖廠變身文化園區 年底前都能逛](https://news.google.com/rss/articles/CBMiUkFVX3lxTE1zZ3ZSeG9yTlROQzA2LWZNVWpDeXBrNUR5NnJFV01uSzVUNkJSLWkxNFRtdFlaVnNhTXFMS1Q5U0s4TXVBeXBZTmVMZVlnQ29TZ2c?oc=5)<br><sub>蕃新聞・2026-10-26（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 雲林縣 | [新聞提到「北港糖廠」：北港糖廠登錄歷史建築 倉庫群修復活化盼帶動觀光](https://news.google.com/rss/articles/CBMiT0FVX3lxTE94NnFUNGJSRERNY3hYRERsSFYtdElYbW54bUVURFlLaWJpenI3NVIwQ2RTemV2ZGxYbzZwTmx1bHgxMGtBdHh2cDl0SkY2TG8?oc=5)<br><sub>公視新聞・2026-10-27（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 雲林縣 | [新聞提到「北港糖廠」：百年北港糖廠變身文化新地標！1911好庫開園 三大展覽一次看](https://news.google.com/rss/articles/CBMiTkFVX3lxTE81a0hTY0ViLUlXNU5DWTVIV0tCeThyZ1J3c1c2VWpnaHVSQlJENWJJS0tyZFh3ajlmUTdfeGxjaFRBbzlXMnlHRlNheXZwZw?oc=5)<br><sub>創新聞・2026-10-26（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |

## 已解決（1）

- 連結本次未能確認：www.zhongli.tycg.gov.tw/cp.aspx?n=6367
