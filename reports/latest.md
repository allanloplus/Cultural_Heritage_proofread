# 文資網站健檢報告　2026-12-28

- 檢測等級：每週｜執行項目：official、integrity、live、links、news、system｜耗時 549 秒
- 範圍：22 個縣市、3,038 處有形文化資產、627 項無形文化資產、562 件古物、11,331 個不重複網址
- 網頁版報告（可篩選）：`index.html`｜試算表：`reports/latest.csv`

## 摘要

| 優先度 | 件數 | 處理期限 |
|---|---|---|
| 高 | 3 | 7 天內 |
| 中 | 5 | 30 天內 |
| 低 | 4 | 90 天內 |
| 參考 | 123 | 看過即可 |

本次新發現 21 項｜已解決 23 項｜逾期 0 項｜列為例外 18 項

## 各網站

| 網站 | 狀態 | 高 | 中 | 低 | 參考 |
|---|---|---|---|---|---|
| [文資知識網站（第一網站）](https://cultural.123hi.org/) | 需處理 | 1 | 1 | 1 | 37 |
| [文資知識網站（第二網站）](https://cultural2.123hi.org/) | 需處理 | 2 | 2 | 0 | 80 |
| [文資達人訪查](https://cultural-visit.123hi.org/) | 良好 | 0 | 0 | 0 | 0 |
| [文資地圖集](https://cultural-atlas.123hi.org/) | 良好 | 0 | 0 | 0 | 0 |
| [鄉鎮文資性格卡](https://cultural-town.123hi.org/) | 良好 | 0 | 0 | 0 | 0 |
| [鐵道文資](https://cultural-rail.123hi.org/) | 良好 | 0 | 0 | 0 | 0 |
| [從海口到山頂](https://cultural-ascent.123hi.org/) | 留意 | 0 | 2 | 0 | 1 |

## 官方資料比對（9）

與文化部文化資產局開放資料逐筆比對：有沒有新指定或登錄、廢止、升格、改名、新公告。

### 官方已無此筆（1）

建議：先確認是廢止、撤銷，還是併案或換了案號。廢止的文資不要直接刪除：建議保留頁面並加註「已於某年某月廢止」，或移除後在更新紀錄留下說明。

更新方法：

1. 到國家文化資產網與該縣市文化局公告確認原因。
2. 廢止：從 data/sites-official.json、sites-content.json、images.json 移除這筆（或保留並在介紹開頭加註），同縣市時光地圖 eras.json 若提到也要改。
3. 換案號：只改 sites-official.json 的 caseId 與 url。
4. 在主網站執行 python3 tools/build_data.py（重新產生各縣市 js/data.js），再執行 python3 tools/build_search.py（全站搜尋索引）。
5. 執行 python3 tools/gen_audio.py（會略過沒變的語音）；移除的景點請刪掉 audio/site-<id>.mp3 與 img/ 的照片。
6. 更新 assets/js/cities.js 與 README 裡的數量。
7. 依序重建姊妹站資料：文資達人訪查 build_index.py → 地圖集 build_sites.py → 鐵道版 build.py → 鄉鎮卡 build.py → 海拔版 build.py。
8. 各 repo 開 PR 合併到 main；第二網站的縣市先合併 Cultural_Heritage2，再合併 Cultural_Heritage。合併後確認 GitHub Pages 部署成功。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 高・新 | 臺北市 | [官方開放資料已經沒有「四四南村」](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20031223000001)<br><sub>文資局開放資料找不到案號 20031223000001。可能已廢止、撤銷，或併入其他案件。請到國家文化資產網確認後，決定是否下架或加註。</sub> | 2026-12-28 | 2027-01-04 |

### 官方新增，網站未收錄（1）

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
| 高・新 | 臺東縣 | [官方有「Tarna’uwan知本納骨塔」，網站還沒有收錄](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20261218000002)<br><sub>類別：歷史建築｜登錄縣市：臺東縣｜案號：20261218000002<br>公告：2026-12-17 指定/登錄 府文資字第1150283250號</sub> | 2026-12-28 | 2027-01-04 |

### 官方新公告（3）

建議：看公告內容。常見的是範圍變更、名稱修正、類別變更、保存者異動；只影響地籍範圍的通常不用改網站。

更新方法：

1. 打開官方頁，看最新一筆公告的說明。
2. 需要改的欄位直接改該縣市 data/sites-official.json（名稱、類別、announced）或 ich.json（保存者、哪裡看得到）。
3. 介紹文字若提到舊資訊，一併改 sites-content.json；改到雙人對話就要重跑 python3 tools/gen_audio.py。
4. 在主網站執行 python3 tools/build_data.py（重新產生各縣市 js/data.js），再執行 python3 tools/build_search.py（全站搜尋索引）。
5. 不需要改網站的，在本 repo 的 config/ignore.json 記一筆並寫原因。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 中・新 | 新竹市 | [「東大路警察宿舍」有新的官方公告（變更/修正）](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20210526000003)<br><sub>公告：0113-06-24 變更/修正 府授文資字第1130105643號公告<br>請到國家文化資產網看公告內容（範圍變更、名稱修正、保存者異動、廢止等），再決定網站介紹是否要改。</sub> | 2026-12-28 | 2027-01-27 |
| 中・新 | 新竹市 | [「汀甫圳渡槽-土地公坑溪、客雅溪、成德路」有新的官方公告（變更/修正）](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20151026000002)<br><sub>公告：2025-03-28 變更/修正 府授文資字第1140058159號公告<br>請到國家文化資產網看公告內容（範圍變更、名稱修正、保存者異動、廢止等），再決定網站介紹是否要改。</sub> | 2026-12-28 | 2027-01-27 |
| 中・新 | 屏東縣 | [「恆春古城」有新的官方公告（變更/修正）](https://nchdb.boch.gov.tw/assets/advanceSearch/monument/19850819000085)<br><sub>公告：2026-07-22 變更/修正 文授資局蹟字第11530073062號<br>請到國家文化資產網看公告內容（範圍變更、名稱修正、保存者異動、廢止等），再決定網站介紹是否要改。</sub> | 2026-12-28 | 2027-01-27 |

### 官方新增古物（3）

建議：網站的古物依展示點收錄。這件古物若在已收錄的展示點、或有公開展示，值得加入。

更新方法：

1. 確認古物的保管單位是否公開展示。
2. 在 data/ich.json 對應展示點的 antiquities 新增（name、level、registered、note）；沒有展示點就新增一個 venue。
3. 在主網站執行 python3 tools/build_data.py（重新產生各縣市 js/data.js），再執行 python3 tools/build_search.py（全站搜尋索引）。
4. 各 repo 開 PR 合併到 main；第二網站的縣市先合併 Cultural_Heritage2，再合併 Cultural_Heritage。合併後確認 GitHub Pages 部署成功。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 低・新 |  | 官方新增古物「清道光二十五年鄭用錫父母五色誥命」<br><sub>等級：一般古物｜所在：｜公告：None<br>網站的古物是依展示點收錄；若這件古物有公開展示，可考慮加入。</sub> | 2026-12-28 | 2027-03-28 |
| 低・新 |  | 官方新增古物「艋舺青山宮清光緒「神靈昭著」匾」<br><sub>等級：一般古物｜所在：｜公告：None<br>網站的古物是依展示點收錄；若這件古物有公開展示，可考慮加入。</sub> | 2026-12-28 | 2027-03-28 |
| 低・新 |  | 官方新增古物「艋舺青山宮清同治「以荅神休」匾」<br><sub>等級：一般古物｜所在：｜公告：None<br>網站的古物是依展示點收錄；若這件古物有公開展示，可考慮加入。</sub> | 2026-12-28 | 2027-03-28 |

### 欄位與官方不同（1）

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
| 低・新 | 屏東縣 | [「恆春古城」的地址與官方資料不同](https://nchdb.boch.gov.tw/assets/advanceSearch/monument/19850819000085)<br><sub>網站：恆春鎮城南里;城北里;城西里<br>官方：恆春鎮恆春古城城垣、城門、砲臺、 涵洞及其他殘跡等。</sub> | 2026-12-28 | 2027-03-28 |


## 連結（5）

網站裡每一個對外連結是否還打得開、有沒有搬家；照片在維基共享資源是否還在。

### 連結失效（3）

建議：找新網址取代；找不到就改連到該機關首頁、網站時光機（web.archive.org）的存檔，或拿掉連結並保留出處文字。

更新方法：

1. 用瀏覽器打開確認真的失效（有些網站只擋自動檢查）。
2. 搜尋頁面標題找新網址。
3. 修改「出現在」列出的檔案（多半是 data/eras.json 的 sources 或 config.json）。
4. 在主網站執行 python3 tools/build_data.py（重新產生各縣市 js/data.js），再執行 python3 tools/build_search.py（全站搜尋索引）。
5. 確認沒問題但檢測一直誤報的，加到 config/ignore.json。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 高・新 | 臺北市 | [官方頁連結的案號在開放資料裡找不到](https://nchdb.boch.gov.tw/assets/advanceSearch/historicalBuilding/20031223000001)<br><sub>案號 20031223000001。國家文化資產網是單頁應用，連結打開不會顯示錯誤，但內容會是空的。<br>出現在：taipei-city/data/sites-official.json：url</sub> | 2026-12-28 | 2027-01-04 |
| 中 |  | [連結連續 4 次連不上：gic.wra.gov.tw/gis/gic/API/Google/DownLoad.aspx?fname=BASIN&filetyp…](https://gic.wra.gov.tw/gis/gic/API/Google/DownLoad.aspx?fname=BASIN&filetype=SHP)<br><sub>最近一次：ConnectionResetError: [Errno 104] Connection reset by peer。可能是對方擋掉自動檢查，請用瀏覽器打開確認。<br>出現在：README.md</sub> | 2026-12-21 | 2027-01-20 |
| 中 |  | [連結連續 4 次連不上：gic.wra.gov.tw/gis/gic/API/Google/DownLoad.aspx?fname=RIVERLIN&file…](https://gic.wra.gov.tw/gis/gic/API/Google/DownLoad.aspx?fname=RIVERLIN&filetype=SHP)<br><sub>最近一次：ConnectionResetError: [Errno 104] Connection reset by peer。可能是對方擋掉自動檢查，請用瀏覽器打開確認。<br>出現在：README.md</sub> | 2026-12-21 | 2027-01-20 |

### 連結未能確認（2）

建議：先不用處理。連續多次連不上才會升級成「連結失效」。

更新方法：

1. 想立刻確認的話，用瀏覽器打開看看。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 參考 |  | [對方擋自動檢查，需人工確認：www.tgos.tw/MDE/VirtualDir_TC/Product/9981ede9-584a-4470-8c5c-dbe57…](https://www.tgos.tw/MDE/VirtualDir_TC/Product/9981ede9-584a-4470-8c5c-dbe579d4ecb4/)<br><sub>HTTP 403。這類回應代表網站拒絕自動程式，不代表網頁不存在；請偶爾用瀏覽器打開確認。<br>出現在：README.md</sub> | 2026-12-11 | — |
| 參考 | 宜蘭縣 | [對方擋自動檢查，需人工確認：www.moc.gov.tw/en/information_108_75034.html](https://www.moc.gov.tw/en/information_108_75034.html)<br><sub>HTTP 403。這類回應代表網站拒絕自動程式，不代表網頁不存在；請偶爾用瀏覽器打開確認。<br>出現在：yilan-county/data/eras.json：sources.url</sub> | 2026-12-11 | — |


## 新聞線索（121）

近期新聞標題是否提到網站收錄的文資，或出現新的指定、登錄。只是線索，要看過內容才能判斷。

### 可能有新的指定或登錄（5）

建議：記下來即可。官方開放資料更新後，「官方新增，網站未收錄」會自動出現，那時再新增。

更新方法：

1. 想搶先新增的話，流程同「官方新增，網站未收錄」。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 參考・新 |  | [可能有新的指定或登錄：保存葉金萬派木工藝與蘇派交趾陶 苗栗「西湖天福宮」登錄歷史建築](https://news.google.com/rss/articles/CBMiUEFVX3lxTFBLZHF3U3BJdHFsRWFZNnJBVVB6V2FXd3BKRnVUb0dZWlFMaFVGUmdYdWZsOEdCdXk3VFV5MlRCSFlFT3lPbHZ0YUxuNkJ2ak14?oc=5)<br><sub>客新聞 HakkaNews・2026-12-23（關鍵字：登錄歷史建築）<br>官方開放資料通常晚幾週才更新；若確定是新指定／登錄，可先記下，等開放資料出現後一併新增。</sub> | 2026-12-28 | — |
| 參考 |  | [可能有新的指定或登錄：總統賴清德贈匾彰化南瑤宮 盼升格國定古蹟延續百年香火](https://news.google.com/rss/articles/CBMiV0FVX3lxTFBGUkZ2ZTU3b2M2ZEdteVVuTWl5a25nd1dyYnJDS1dQSy01UWV6M3JxVF9PdDVzWnJCOW5UNlhzRU11LU9WQmRiTFpsTnlfQzZvQXIwQkR5dw?oc=5)<br><sub>觀傳媒・2026-11-19（關鍵字：升格國定古蹟）<br>官方開放資料通常晚幾週才更新；若確定是新指定／登錄，可先記下，等開放資料出現後一併新增。</sub> | 2026-11-22 | — |
| 參考・新 |  | [可能有新的指定或登錄：苗栗「西湖天福宮」登錄歷史建築 百年細節美到驚豔](https://news.google.com/rss/articles/CBMiZEFVX3lxTE0tSnFJdXdZSDFSQ3lNYjRtM0tHcFh5aXdmZ3Z1bzBCRTNDbUlQdUdHaTBsd29xTkpTRTNxRndhajFSaXNkYzlCU3BPY0lEdEtjTUFiZlRuSmFaOWNiOWhNVkRUazfSAWpBVV95cUxNVjk2bEVVclBiVHNRU3ZOektuaW9tRjVDSDQ0VFgzbElmU2VVVnY2UTBmMGhTa1IteDYtSXNVMkY3RTZSUEhhQUtxZWh5enpidE92X0hYbzZpdktBODNaNV9uYTV0c0F2UXF3?oc=5)<br><sub>自由時報・2026-12-22（關鍵字：登錄歷史建築）<br>官方開放資料通常晚幾週才更新；若確定是新指定／登錄，可先記下，等開放資料出現後一併新增。</sub> | 2026-12-28 | — |
| 參考・新 |  | [可能有新的指定或登錄：苗栗百年西湖天福宮登錄歷史建築 朱氏家族蘇派交趾陶受保存](https://news.google.com/rss/articles/CBMimANBVV95cUxNcW1sdGM1X3ZsOXd2VmFQc1ZmREdXb3hIT0NTNy1VdVFEUzdjNTBONVdEbVlsUWw3SnZNUV9GOUVNVWdOZE9VMERSYXhfT0s3OUJPNWVEeVZwV2ZIZ1NtYlBhUXhnbDZSWW5qQUFwNi1fS3pUWUlIY21hWkNGeWIxMHlCMGt5VVlfTEh4Q0g2Q1Z3XzdBazhXaTMtQ0RBUkFrOFY4cnpsR19OUURVRVE4RU85NUJGY1ViS2xMc050OGJPUDRzdUd4LUNkRk9DZllhUVZaVWVMOUFKVnRmZmtzQjE1cU04XzFWTl9uVzZxOVhzRHNwZGlLT3NuRWdMOFVVMTBBUURwU3RabXR4VHZhRFh2YU9iczVBaEE0ZlNYQ1p5LUlNN2ktMG9LaUpQeXlaeXhYc1ZmYVk3LVJYU2h5WGNGRlF5U19iWFdCaWM4R0t5SHBrTVFaajFkdl9XWTdpM3FRdzFyekc5aC01RGppVmoxS1RYM2xhaU9VcHBiU2plNElTRlNobms0OW5YYlpaTDkzbWpJbXg?oc=5)<br><sub>Yahoo新聞・2026-12-22（關鍵字：登錄歷史建築）<br>官方開放資料通常晚幾週才更新；若確定是新指定／登錄，可先記下，等開放資料出現後一併新增。</sub> | 2026-12-28 | — |
| 參考 |  | [可能有新的指定或登錄：金門烏坵嶼燈塔升格國定古蹟　將成全台第4座](https://news.google.com/rss/articles/CBMiR0FVX3lxTE03bjQwYkdIeU5UR1I3M2t3amt6NXYxcVdWZ2NjNEhZWmFVcUpvbkdUcW1qMHRRY05CRDdod1RCb0pPU1NjWGo40gFLQVVfeXFMTUljVklBUTl0eTcySWVOS29wVTlXZEVWS0tXMWxVV3VtaE4tUE90RThJcmo3MjExRXp3eXI1Z3paY2ZRT3FVa1pfUGxZ?oc=5)<br><sub>三立新聞・2026-12-07（關鍵字：升格國定古蹟）<br>官方開放資料通常晚幾週才更新；若確定是新指定／登錄，可先記下，等開放資料出現後一併新增。</sub> | 2026-12-11 | — |

### 新聞提到網站收錄的文資（116）

建議：看新聞內容。火災、倒塌、拆除、修復完工、重新開放、升格都值得更新介紹或開放資訊；一般活動報導可略過。

更新方法：

1. 需要更新：修改該縣市 data/sites-content.json 的 intro、openNote 或 funFact；改到對話要重跑 gen_audio.py。
2. 在主網站執行 python3 tools/build_data.py（重新產生各縣市 js/data.js），再執行 python3 tools/build_search.py（全站搜尋索引）。
3. 不需要更新：不用做任何事，這則線索 45 天後自動消失。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 參考 | 彰化縣 | [新聞提到「原彰化郡(公有)宿舍群」：原彰化郡（公有）宿舍群及宿舍修復第一期工程入口意象揭牌](https://news.google.com/rss/articles/CBMiYkFVX3lxTE44dlliMkdOak1JR0RJNjNpbGJ0UFNiSUtZM3FZaFhWbTUxMGZ3UzBhNG51dlJvNFRVVWVsdW5lMFRLekpxNFFWRWJIck9vQjZwT0hRcUtmVGNnNVllMmNQVXVn?oc=5)<br><sub>三星傳媒・2026-12-17（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 彰化縣 | [新聞提到「彰化中興莊」：彰化中興莊12月6日盛大開幕！金曲歌王殷正洋獻唱 眷村文化重現新生](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9Wc2VJN1UxbEtGRU05Sm5ZVUlFcWN5MTZTVktwc3B1SmM5bUViM2NPV09LMm91SUc4QVJ5Mk9QVmQwS2pjR0RBYjgyRkFJZXNQQ3c?oc=5)<br><sub>蕃新聞・2026-12-04（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 彰化縣 | [新聞提到「彰化中興莊」：彰化中興莊12月6日盛大開幕！金曲歌王殷正洋獻唱眷村文化重現新生- 生活新聞](https://news.google.com/rss/articles/CBMiiwFBVV95cUxPR0JlZHFhUjJXUVNoQnlvXzZrV0kxQlBkbWdyZFBTcDlLU3RPZTl3Z1kwS19lM0Z3TnNYTHNPVlExQ2Jtc1Y3Wk5mbHBlREtrWWN1cFNETkptUEpyNERqdXJVMlJjSGJfMlF6QmZfdTkzSGVjdkxUaUdsYjFWNWplajlXTGxRVzRHSVRZ?oc=5)<br><sub>PChome Online 新聞・2026-12-04（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考・新 | 彰化縣 | [新聞提到「彰化中興莊」：影／彰化中興莊眷村文化園區全區開幕 眷村記憶再現、文化創生啟航](https://news.google.com/rss/articles/CBMimgNBVV95cUxNQzZLUFc0cF80bUw3blc3V3hSUUF6bWdGYU56QVhsRl8xel9VN0NybS1nbE52amdpYkZ2a211S280ZTlmaE15RVR0UERDX0QyYkZWcXFOM2NCMEFEbFlrZmwwLUVhcGNLQm1Ma2s3ME94dHVWVnZQMTV3TUZKa0pJY1ZqakYtZjE4bzZVUXFBNWZVQUMta2dsa1o2RzBKSzFFeTZzZlNwbmtCU0syWm5JakJVeVZlc2VpSE0xcTJPREJScnN0dlEzR2NCRExQUXVvM1hOVmV6bkQxV3JjQVB4RzhsQjdtZE52blN3WnRKb2UzdExuS3BYVTlZMldJc0ZiVzZhZXZ0eVZoeHB1dmNPWm5leFR0X1lkdnBTbHRYVi0tdHdqV3lNNnZMMlF5d0gtVXJFeGpDaVlKU0NOYm9JYkU4Z0FYZlp1akt5Zmthd0xzd3hZb1lPWURMMWRwNGMzSXd2NEV5VHFUaGh4QU9FQ3RTeElPRjVwSjMtZjluSThtbmdhVmdtdk85VGZIM05LV1VfSXV4bC1NUQ?oc=5)<br><sub>LIFE 生活網・2026-12-06（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-28 | — |
| 參考 | 彰化縣 | [新聞提到「彰化新港十八庄送大爐」：「彰化新港十八庄送大爐」 登錄民俗類無形文化資產](https://news.google.com/rss/articles/CBMiVEFVX3lxTE1zLUMybXFDcEFyY1lnVFJsSkp6U3lyUDJUeGhNSzBqVlhnbi1OdHJScEItYk5ZX3pCT0FqaGpsOHZzTzV1QklSWUFsTjJrMmFjWHV0ag?oc=5)<br><sub>臺灣導報・2026-12-07（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 彰化縣 | [新聞提到「彰化新港十八庄送大爐」：傳承百年無形文化資產 彰化新港十八庄送大爐](https://news.google.com/rss/articles/CBMiQkFVX3lxTE1wdi1Uekt0OUt2b0stZmZOOURvdUlqU3JqWTRsdG9UdUhQMlR3WTk3ZDI0SUQzV1hoeHl2T1RCNVNmUQ?oc=5)<br><sub>墨新聞-MORE News・2026-12-06（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-14 | — |
| 參考 | 彰化縣 | [新聞提到「彰化新港十八庄送大爐」：傳承百年無形文化資產！彰化新港十八庄送大爐](https://news.google.com/rss/articles/CBMiuAJBVV95cUxOSXdXdzBRSURSeTVjYXFiNzhCVjBNLVdELVNHbFN6a3QtaGNFYl9wQTlCLTZCMWNLckdSZ3lLcDBNVlptY3YxTFpGaVRfbjZoX2hZRklTVk5JM1ZHXzVEMWkyd3JXb0U5Z3djM2JQbzhxNXNmb0dtZHlHbmRLQjh5Z1lISEZ4Y3NqcGItdEFBeFNmeUlsazVJN0dlb3poQVI5WTVrRUY4eHZsQ1dnZ1RINElXeHdlUVNYZlRJbGU4a3dSQ28tMUVSb3NuT1U5am9va1MwMkRUeUFJZXB3SnV3Qks3Mm1UTmJRQnZoUEFtLWx0Zm40Y1hQd184anFvUWtPVjV4VW4ydjVGaHhGTnZmOFBoc3dzSHRYMlVZWG5pV1ZEbmJFSTd6SlJoZkVvUmdyblFyNDFBcVc?oc=5)<br><sub>LIFE 生活網・2026-12-06（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 彰化縣 | [新聞提到「彰化新港十八庄送大爐」：彰化新港十八庄送大爐 傳承百年無形文化資產](https://news.google.com/rss/articles/CBMiuAJBVV95cUxPdjAtc3NYZ0N1MTUzMTlMX2tkX0lPQUQ1eFJQV3Zzb1dZZG1sUmZUYll2TzItLURMb25QTFN5Y19tNXhjN2dKblM1YmF5X0V2SkF4RWxsb0hDZzJSZUR4bEJFd0RNYXZsRENqYWNhN2FqY1V3ZlBSQ0I1WmVNUjlIMGQtc2tHZkR5NHRrc1BpSjQwZDR1WDRLNWMtc3U3TVYxTDJEbE1zMjJpVFRvT3Y0OXBUeE1EQWFRdlNNTVVBNWlkWjlVdi1XWDVpeWR6aHNIWEZ1eHFvMU5VU1E1aFQwTzB1SEh1enZWX0ctUkF2VF83c0tFa1VFM19tdmh1b3l1YnNLWE5TMWxqeTdCcWEtdWVlQkd6Y240TmxBRHh3bWsyODFzVUZ4aGNyLV9nblpfQ0U4X1dJWVE?oc=5)<br><sub>LIFE 生活網・2026-12-06（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 彰化縣 | [新聞提到「彰化新港十八庄送大爐」：影／彰化新港十八庄送大爐 傳承百年無形文化資產](https://news.google.com/rss/articles/CBMiUkFVX3lxTE1tMGg2RGdOX2YyM1JLR1FjVTNXakdJcTdWNU5zSE1sbjZaNEJtZ3hRS3NLVU5xUzNhNVhoZUNKQlBFM3NBRkhKczhxaGVjOFZFdkE?oc=5)<br><sub>蕃新聞・2026-12-06（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 彰化縣 | [新聞提到「彰化梨春園曲館」：歷史建築彰化梨春園曲館 彩繪修復讓名家書畫重現光彩](https://news.google.com/rss/articles/CBMiZEFVX3lxTFBHQU5pT3lLUjVaUWF0MlItVERJdG1iUG1JMXY4Q2laeTZzMTB3ZlZodDJwZDY3SWlyRldIS3NGWHVFTDNwWXFGdGpwemhUQTdDX09PWDR2cEZtdTJHWnhNOXZTaW_SAWpBVV95cUxPNUpWdFFqMUF3X09HVUhxRkdJMlpvWUdMX1ItMVJRcG9ZbTRnQzVibWFSc1d6TlNaVDlSVEVQeGFGZ2Q0ZVQxZHk4RzBjenVIS0NTT3ZVQkhQUVZ6b3hCQ2tkZW9rQVRINmR3?oc=5)<br><sub>自由時報・2026-12-13（關鍵字：歷史建築 火警）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-14 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港街長宿舍」：「鹿港街長宿舍」修復完工重新啟用 成為鹿港深度文化走讀新地標](https://news.google.com/rss/articles/CBMiVEFVX3lxTE1YRXhDd1M1bEVnTzFRcWUzVm1lYXo4X1F6VVlnSEh0ZV8xdDdIS3RLNzhhcmkzOEo1OWFGdEZEWDN6VG9UWHZLa2RDbWJLR2xKZ3UxVw?oc=5)<br><sub>新頭條・2026-11-13（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港街長宿舍」：風華再現！彰化歷史建築「鹿港街長宿舍」修復啟用](https://news.google.com/rss/articles/CBMiUEFVX3lxTE9nM21fZ1hkQ0tlUDRLRzU5M0JLN3J1SXkweGE1N1dKRXFRVExVTXZEQ1pTbGNWVlUySm9Dd2JqLUhqRzg3cVpzMTNwLVQwR3ZK?oc=5)<br><sub>兩岸好報・2026-11-13（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港街長宿舍」：風華再現！彰化歷史建築「鹿港街長宿舍」修復啟用- 生活新聞](https://news.google.com/rss/articles/CBMikwFBVV95cUxQdEFKOVhsMTFxZWJmeXp6UE53Ym43bHhPakctX0NDSE5YYXRQdDVhU0FUZ200WU9WRXJPa3c2ek95ZDdrQVpDbXpaY19EZU5kU1VPR1ZOeWpiSkZuQVNWcEljY1BSbktOX1hXVFR1WjdDT1ktVnN4UTdYUE1xekhHd1BmdlNoT2gxckxpem53WlJpMTQ?oc=5)<br><sub>PChome Online 新聞・2026-11-13（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港街長宿舍」：鹿港街長宿舍修復開館 日式木造老建築重現風華](https://news.google.com/rss/articles/CBMiV0FVX3lxTE1QcVpFM2NQU1FTdlFwNjdQN2QxbjdGcDRXYnM2LTRwU1BrNWJIMWEySHlzY2Jja2I0WVZOSGNvZldYM2ZONGpaVElSS1NmOEZsOUxTTThTQQ?oc=5)<br><sub>觀傳媒・2026-11-14（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港長源醫院」：討論牆 ｜ 鹿港長源醫院獲得指定為古蹟及登錄歷史建築](https://news.google.com/rss/articles/CBMieEFVX3lxTE56T1Z2YWJXYzlWZ2p2bFZFeW5wVGNmckt6UFFSdjZzV0NFbjdHNkMweGd6ck9ZVEdZUURrcWVJcmR3WXpyeDhVRkFGR3FSRTd1eDl6VlB1NjFaLWwyNXVPRVZEVE1yUUtWVkRnR3huREUyR2R0UTlOZA?oc=5)<br><sub>LINE TODAY・2026-11-28（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考・新 | 嘉義市 | [新聞提到「嘉義市共和路與北門街林管處國有宿眷舍」：監察委員聯合巡察嘉義車庫園區、嘉義製材所、檜意森活村、祝山車站及奮起湖車庫等！（天地傳媒，通天透地，貫穿古今）](https://news.google.com/rss/articles/CBMiW0FVX3lxTE8zRzBQN0lKcnBBMkQ4bUNjczNyZ1ZRVFhHcVlISmJ2MUF6QnlvcUtFcGsxb3J6VFRubW13Q3g5RE1OQjJoMGtnT2hfZmF3LVNKNDE2RjJIcEJTR28?oc=5)<br><sub>天地傳媒・2026-11-23（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-28 | — |
| 參考・新 | 嘉義市 | [新聞提到「嘉義舊監獄」：黃敏惠見證台日情誼嘉義舊監獄與月形樺戶博物館簽署交流協定- 政府消息新聞](https://news.google.com/rss/articles/CBMiiwFBVV95cUxOSXpNOUhtR0NFamxSQXRvaC1welhrS0ZZY1ZoOEY5VU03OHp0MVVnbUl2RU9HVnFBNmVMTWhZSjJ3b2k1RUJtS21mMWs3anBWNmNkdnAySXc5QklxNDdLSUNSQ2JWd1NKbFpfbVd6ckdLdldkWFdpNU9wSWEzZDZNRHpUb1FNbGZuRGhr?oc=5)<br><sub>PChome Online 新聞・2026-12-21（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-28 | — |
| 參考 | 嘉義市 | [新聞提到「舊嘉義市公所」：LIFE經典／70年嘉義舊市公所點燈轉生 變「城市客廳」兼容新舊風情](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5zU0F2czdXaGdSWGF3Mzg0M3E5WHZEQnBIaW5fd2hydzVQdkRMZ01faWd0ZzFabzlaaFRBYmNob1ZlSGYwYXNkd3hnVHAtVzhGUkE?oc=5)<br><sub>ETtoday新聞雲・2026-12-12（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-14 | — |
| 參考 | 嘉義市 | [新聞提到「舊嘉義市公所」：【建築】舊嘉義市公所——從歷史見證 到現代藝文空間的重生 ｜2026](https://news.google.com/rss/articles/CBMi1AJBVV95cUxObGlzc3FOODZxMlhqQVR5bUpZNTcxSkl6RmhsMUxPUkY4Y1Z6d0F6WlZxSXJyWHJncWQ2VlV2OTJ1QVhRUFVBeVRJWHo2SHJhUG5iWmVFLUx0OHptRm43Q284NEd2dGFfR0N2YURSZ04yVkloYlc5RERGbXp1NmtDRUdaeE5TT19sWVJxdUhlR2hjaExvaVZtYjNaZHpmc1A0Z3ZmT2pTdlk3d2ZuN2hDeWpUaUNJcHVhM01KdFY3WnllbGU2TW5PdmVlZks2UFYtTV9tdTl0R2pkUTMtNF95VjFnbFMwQ3NmMWp5WndpZzNUbXZRTVp1M3FEajhvUjBFVEp0MFJ4a1FHNXpCQXN1Uzc2WnI0bUpsYm05eF8weGVNT3dudmhUa3ZvZU02LVBfdTJESTFhRjIwT2R6eUU5ekRpMVB6VGdBZHF3ZXdMQnVMUnpl?oc=5)<br><sub>The Culturist・2026-11-13（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：斥資2.7億元修復 橫跨雲嘉百年復興鐵橋啟用](https://news.google.com/rss/articles/CBMixgJBVV95cUxOVDhCTFh4eWdPYkdRZXNQcF9qZGlKSjNUWVZldzRaeGRPZHZqMXM3Rl9MamZSdGV4ZEUzVHdNSEpsY2dlYVJRVlZTOW1mMUx6MEVmZ0RlSnloblk4X2t2TTg5OUVxeTF5dzVWOGdVNXdmeVBBYlJGb0JQMi1XbDBjYUlTWHo1SmRfUFczUnE3MjZSZDM2b29BdmpubEozSlI0UzlGSi1ZMFdoN1pWQ0x1dWd0a055bDZDdWxxcndybXRXU0tYR05lTVlsS3JQeFdmZXBIVGNjejhtZ29RSVZJOThIeFdzRU9ySDRhTjQ5NFVzWFhIQ3JlWkVFWnpnWHJ3Z19oa2loTlNCVm9pcld0dVdSVnN6M0NJeU9sTW5NaExiODN1TFFFZk5wcmozOFpwLThsSkR1cWRubmstYktzMGM1MGtfdw?oc=5)<br><sub>新唐人亞太電視台・2026-11-13（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：斥資兩點二七億重獲新生！百年復興鐵橋華麗轉身景觀步道](https://news.google.com/rss/articles/CBMiUEFVX3lxTE9MWHhHOUFJaTlwVGtyNTd1WFpHMm1YczFpRXpqeFRVajFiTE1sVm9ja0J2WENueFk2SkhIdzVaaVZITnVpVjBhaDBlQWNoX2h0?oc=5)<br><sub>信吉衛視+・2026-11-16（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 花蓮縣 | [新聞提到「台糖公司花蓮糖廠(舊名:鹽水港製糖株式會社花蓮港製糖所大和工場)」：花蓮糖廠串聯美食 甜進心坎 ｜ 青年日報](https://news.google.com/rss/articles/CBMiVkFVX3lxTE5TZ3RjVTM4WFlBbV9kSEF2Y2FlMFhlbUNCWTVsSXNwLUlUYzRQMjItSHVHWkp2M2hkSWhQbnFjb041eExFUjNXTDczMTU1Zk04cS1uZ0Jn?oc=5)<br><sub>LINE TODAY・2026-11-26（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 高雄市 | [新聞提到「原日本海軍鳳山無線電信所」：高雄眷村文化節歡慶20週年！陳其邁偕千人搓湯圓團圓鳳山無線電信所明年全區開放｜ 徐炳文 ｜ 地方新聞](https://news.google.com/rss/articles/CBMiTkFVX3lxTFBKRVViSHpJWmhLZDZVQzdLR3ZPVU5CTFdwQ1RBbjZmekljUjROWmZWTTBGYVp2akxlaVlzLVJ5WldyOHByUXNRQVNpNVZVdw?oc=5)<br><sub>風傳媒・2026-12-13（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-14 | — |
| 參考 | 連江縣 | [新聞提到「馬祖老酒文化」：馬祖老酒文化躍上紙本！《島嶼釀：馬祖老酒的記憶之路》11月14日新書發表](https://news.google.com/rss/articles/CBMiR0FVX3lxTE5oTU5COFJCZDNHLU1BUTdhTWZNZFNHaXdZb25Dd1JKSy0tYWpBSnlCTTl0cG1QdVpSNjFtOXhjM3Zac3Vkd3lj?oc=5)<br><sub>台灣新聞雲・2026-11-13（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 苗栗縣 | [新聞提到「南庄田美永和宮」：守護客家百年信仰資產 南庄田美永和宮修復工程啟動](https://news.google.com/rss/articles/CBMiVkFVX3lxTE5lU2NPWlJlZFlGMkE1T2c0TzdRaC1qeGVUZ1FoUm5aTEh3MG1iaVUxZERZSkNOU0MzLUExV09tMEhiZzFKQXpsWHpUNEt5QWJZbEFHOTV3?oc=5)<br><sub>中央社 CNA・2026-11-14（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 苗栗縣 | [新聞提到「南庄田美永和宮」：歷經10年溝通 南庄田美永和宮整修終於啟動](https://news.google.com/rss/articles/CBMiZkFVX3lxTFA4Yng3aVlyVDV1RUFRT19jQW05WlkwQnhCLUpSREx1NHdRTEhKb2YzaHlEd3pJY0ZKRl9VSWtyZ1ZtWWliczBTdXdVeTVXSlJ3Y19hWFQxcjNuZlhkVklORi0zcE5tQQ?oc=5)<br><sub>客家電視台・2026-11-14（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 苗栗縣 | [新聞提到「南庄田美永和宮」：百年歷史建築南庄田美永和宮開工修復 總經費5550萬盼重現風華](https://news.google.com/rss/articles/CBMiZEFVX3lxTE9PSndfREk4NlVReWdpVUtTSDU0dDVoZkQ4RWVVSDR3dzJfS01wUUgya3dmdkdCdV90OXZ1a0FoS09CZTE1QUM4dWhWNmE5bktWVGVGSkNVRW1ISzQ5dnM1dm1ZT1_SAWpBVV95cUxObm81ZE41XzN1ZWw3QWctaS13QmJyZE1mUEwyUGxMUERvcjFZVGJwaDJOSEZsYkNEdTg4bWZDSGgxZXBGUmd3NC1wOTMyUzRYaUNudTNvRGdtY1ZZRjZzQXBPWEpIUm5MUXRB?oc=5)<br><sub>自由時報・2026-11-13（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 苗栗縣 | [新聞提到「南庄田美永和宮」：苗栗南庄百年地標！田美永和宮斥資5550萬啟動修復工程](https://news.google.com/rss/articles/CBMibkFVX3lxTE5YcW1fS0JQVk96UFp0OE5YNFJEb0ItZmZieWZwNHdMOXZNUW1ILU1kRW9xMlNCR0llOTBxR1pzQlZKSG84aE8yTy1MeGZKa0FyM3N6ZWI5U0xoMnRBVjlYWHNpdTNYSlV4WWlaY2RB?oc=5)<br><sub>中時新聞網・2026-11-13（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 苗栗縣 | [新聞提到「南庄田美永和宮」：邱俐俐為南庄田美永和宮修復工程祈福 預計117年3月竣工](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5jakNpRTBkNWw4S05XVlBsR011aHJTSjNoajFnQnhqeFdWdENzMmhnbHJEY08zYUs2UVRzUEdrLUdUM2gtbmlPSTZnTjk5QUlBc3c?oc=5)<br><sub>蕃新聞・2026-11-14（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 苗栗縣 | [新聞提到「通霄神社」：秒到日本！通霄神社列古蹟 保留石燈龍.拜殿格局 ｜ 華視新聞](https://news.google.com/rss/articles/CBMiVkFVX3lxTFBsYjR6S3M2X2JMRmhVZk1DaWhuLWg1bUptQ0xyRVM1aFZvNkYxM0pNb185VFdIR2VMcFkyMXdwcWFvblNOU2xmOXRWX3lZZ3lRa2FrVG9n?oc=5)<br><sub>LINE TODAY・2026-11-18（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 苗栗縣 | [新聞提到「通霄神社」：秒到日本！通霄神社列古蹟保留石燈龍.拜殿格局- 地方](https://news.google.com/rss/articles/CBMibkFVX3lxTE8xZ3duYWFfQ2xfdmJfcnNERVotNzhkY1AwXzBoVk9EMmkwMUlLaE92MENtQkpmWUpIbHBzeXdxZmFiRXhMLTVzZlhZS1hmV1ljOFpEOS1HUzNCZG5CN3J3NzlUWFYyUmtIV3Bldl9B?oc=5)<br><sub>華視新聞網・2026-11-18（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 苗栗縣 | [新聞提到「造橋車站暨附屬宿舍」：全面優化造橋車站周邊景觀 百年日式歷史建築群環境改造工程今動土](https://news.google.com/rss/articles/CBMiUEFVX3lxTE12WFlpUzdGUjU0TWJtNjBiUlk1c1dtbTJYc0xiNXl3NWtUdG1yU19Qd3lVUFBVT1lVTDZKMzVXTlIwN1dyS1l0a3h1alhsZ2dC0gFWQVVfeXFMT2tISXM1dTN0ZkpDTlBsRTc4UnBFSk5rRnI2eHhtc2FKTW1tdmcycmduNkc1MmZZeHU1TEJBOUpWZmVpQ0pKRXRQLTgzbkVtTWlmY1p1UWc?oc=5)<br><sub>UDN・2026-11-18（關鍵字：歷史建築 火警）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 苗栗縣 | [新聞提到「造橋車站暨附屬宿舍」：百年造橋車站周邊大改造 拆老舊宿舍闢157坪廣場](https://news.google.com/rss/articles/CBMibkFVX3lxTE5QYWJCTzdYci1KLURfZ3RLY0VrQWQ3XzFFNWhPM3o3b21SOGIxamtsUDd4R0hYbUJjSUFlT09lRmoxRnh5SGRVYWhjY1czaVQyOWhveGtaSmtFQlNjd0E3MzV2ejFTcFcwWUQwcGJB?oc=5)<br><sub>中時新聞網・2026-11-17（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考 | 苗栗縣 | [新聞提到「造橋車站暨附屬宿舍」：百年造橋車站迎新貌！串聯百年日式歷史建築群 打造157坪集會廣場](https://news.google.com/rss/articles/CBMiZEFVX3lxTE8za3Z0RFRHbDl4cjEtN1pXRk5aZXRsVlE4RXViWEpnQ1BFd1hNRXJTTHZhbWY4QklDbXk5MEs5Y2lnaURLUEZaNHlGQzBmMmdlOGdzM0lWY1BvZ3RFaFByX0owV27SAWpBVV95cUxQVkxRVXFRVmt4UzZJNjR2ZzVzejEtR3dnY2NHR1RfLWh1RlRLSWZKdHdPX3l6WFluX2ZiNHhWOU1BSmFmNnFjU2FweUYwd2N6YU9FV2tJTTd3SFZPQXNmc0xaT1djVTNYTW1R?oc=5)<br><sub>自由時報・2026-11-18（關鍵字：歷史建築 火警）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 苗栗縣 | [新聞提到「魚藤坪斷橋」：空拍看台灣／兩度見證大地震「龍騰斷橋」百年紅磚橋成三義知名地景｜ 生活](https://news.google.com/rss/articles/CBMiSkFVX3lxTE5hcDU5S2M2aXQzWGZBNE0wVTZDNUk5WndNbzFLZ2tWbVNKSFR6NWVTNkN4NlNvZ0hWeW9tOHFWR3J5NFJGZ0R6ZFZ3?oc=5)<br><sub>聯合影音・2026-12-08（關鍵字：指定古蹟 公告）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 南投縣 | [新聞提到「中興新村文化景觀」：中興新村亮起來奪美國繆思創意金獎 國發會地方創生揚名國際](https://news.google.com/rss/articles/CBMiUkFVX3lxTE0xZ2t0YkY5dnRJZnhXZ2FXMWIyN1hTZHhSb2llZ3UxTmpPWXMydVJyN2tUM3ZTV0U2MHVxZ3hXWlRwamtYU0lvclJ6anNTZEItbWc?oc=5)<br><sub>蕃新聞・2026-12-09（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 南投縣 | [新聞提到「中興新村文化景觀」：中興新村地方創生揚名國際獲美國繆思創意金獎｜ 青年日報](https://news.google.com/rss/articles/CBMiVkFVX3lxTE84b284bVpGRTE0MXNOVGdwcmg4UWtyWVpJNzVLTEJzcUx4bVRwRmFHdXVibU1vZDJRUlVsNGF4bXdQbVFEXzZ5UllVN3dIOW5nQ2RCdWFn?oc=5)<br><sub>LINE TODAY・2026-12-08（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-14 | — |
| 參考 | 南投縣 | [新聞提到「中興新村文化景觀」：中興新村地方創生獲國際肯定！奪美國繆思創意金獎](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9uS1JsYk1DWmJxSjI1UEZkMElTS3JNejNYZ3BYZk9aS0NqQ1lGcjNodl9pUmNFODhwWTNreHVIYmlEM05weVpWaGZNOFpEbDRQdVlaUUJWX3lBNDhNTENr0gFfQVVfeXFMT25LUmxiTUNaYnFKMjVQRmQwSVNLck16M1hncFhmT1pLQ2pDWUZyM2h2X2lSY0U4OHBZM2t4dUhiaUQzTnB5WlZoZk04WkRsNFB1WVpRQlZfeUE0OE1MQ2s?oc=5)<br><sub>經濟日報・2026-12-09（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 南投縣 | [新聞提到「中興新村文化景觀」：地方創生再傳捷報！中興新村光影慶典 奪美國繆思創意金獎](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9yVG9UZG1uT1Jxa2lrWmlaRFVfZUFzalpKd21FMy13S2x1d0FuNzJPLWVXcVE3NHhvQWNEVFBzTU9kTEQ1UDdzZFl0WGpCaTRQWkV2NU5sSGRGWTFuWnA00gFkQVVfeXFMTlkzbGlrZ3pVWld0d1lERGhCQUFST3V2TGlVQkFkVzItc2NDWkNJZ3lFWXU0dUg2aWxmcmRTZE4tdVc5TnV4U29ieGdnWmtoc0t6QS1NNjlmTmF6R0UwbXQ3ZzZjdw?oc=5)<br><sub>自由財經・2026-12-09（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考・新 | 南投縣 | [新聞提到「中興新村文化景觀」：閒置20多年華麗轉身！南投中興新村台銀舊宿舍群變身全台首座工藝村- 品文化](https://news.google.com/rss/articles/CBMibEFVX3lxTE9jMGxwVFJESnhHT3MybTFDZHM1R3VHU25LcEpITzJSV2Iwem55dDI1QWFqN0VOWUFhME04ZUlCbVNpdmJoSWpmanFhZkNhaU1QLVRfQzQ0RUdkZF9mVDk4c2o0NUE1T2c1SXdIVw?oc=5)<br><sub>觸mii・2026-12-09（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-28 | — |
| 參考 | 南投縣 | [新聞提到「草鞋墩雅舍」：南投歷史建築「草鞋墩雅舍」動工修復！2028年重現林業風華](https://news.google.com/rss/articles/CBMijgJBVV95cUxQYUpyZkJGN3NFaWMyV0w3X3hIU0ZjaWhYc1pqenhpQUZUTWxic195ZzRqN1RJZ1lPbHFVdHZldlVuX1VORjc5VUFkSVZaM0JoR3NaOHgybmVFX2I0X0E4MGN0MEtHbElHY3Q2cGpqTVRCVEEtRVMzaEFnSGcyZnJTd2pIWGQzWjJtS205RWV3ektsUDZaYlRTSmJZV0xSbTdWQzZGYzExX1JodklZcWNwRFZRaDMxOERmUmtNTzJCZjR1Z3U4TUMzMUxReW1zQ0NCZ1pWc3VCZTByNzdfNlJ4N0VIYWhhRUx2SnRzOGNrOFJqQlNyaE5IWnlRWlgwUHcwcXZ1Ri1FN0hvYzFWTUE?oc=5)<br><sub>TEEPR 亮新聞・2026-11-24（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 南投縣 | [新聞提到「草鞋墩雅舍」：歷史建物草鞋墩雅舍修復再利用工程 啟動](https://news.google.com/rss/articles/CBMirAJBVV95cUxNdlNmZ3lqbWpKT1h3X1duUUR1Sm51eGMwVldhOHVSUnZWOU1HOG5lRWhQNDhaa0JLSkh1Tm1GWWV0bV9kUlFLMXdWYmJrdDJOcFh6Y20zLUVtWkZYekt3X1lBN25ZVTd1ZEdJZ0kyT3RJbXFlV3NGTGV3bk9vb201Qk1MLVpvVkNzZmEwNzhWWkpRUTZKdHNuX2hoMG43SzlsOF9Jd2lMeXd2SGRsSjk1N2RDbU9xZXVQd3pRa0ZoOHZzOTA1S3VyOVMyZ0ROT1pvdFRKbXFyX1U2TW82UndNMWJiT3RlOVFwRTBSR0l0MEhoT05xektNNE1pLWdtTVJrVllVYXJFUGVXTGZYRjVYTW5pbTBMU3FPU25XUDdUMExhUkJTX1hndnltV0s?oc=5)<br><sub>Yahoo新聞・2026-11-24（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 南投縣 | [新聞提到「草鞋墩雅舍」：草鞋墩雅舍修復工程啟動 重現草屯木造官舍風華](https://news.google.com/rss/articles/CBMiUkFVX3lxTE1pMTVvamhVRl9xbi00VW1zemc0dENMYTNDQU5DRDdoNlJXZ1BGWmhueHNMdmRjTjJka3ktaWVqY3ZZalg0UUtvSEJZaDZOZkY0Zmc?oc=5)<br><sub>蕃新聞・2026-11-24（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 南投縣 | [新聞提到「草鞋墩雅舍」：草鞋墩雅舍修復工程啟動 重現草屯木造官舍風華 ｜ 台灣好新聞](https://news.google.com/rss/articles/CBMiVkFVX3lxTE4zNVUxVWdaNmpkUG01LXJnYldJZEFLSl9BU1ZqUE8zaDRQb2E4SG9JM2ltX19Pdk9oWTJPY183ZldHNzVoNU04aUlwUnJjLUp0Qlo0VFNB?oc=5)<br><sub>LINE TODAY・2026-11-24（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 南投縣 | [新聞提到「草鞋墩雅舍」：見證80年林業史　草屯日式木造「草鞋墩雅舍」啟動修復](https://news.google.com/rss/articles/CBMiXkFVX3lxTFB1aGFWVm5xZmltMmRaVUtncGNnQ0JuTWlIS3VuampIZ0liWk1lWWJycXZOOWZLd0NsUnExTkNyM1VwUXR1UXhtbU5qYUh3eU1XZVRBWnllQjFob3N1VHfSAUtBVV95cUxQM05JN0t5LUVGVUcxWWJJUlEzQzZyWUpKeDl6VmRRV2R1STZnUktXZURhUWRkV2J3SmlUNkJ3RVJyb3U0cU5QWWJCMTQ?oc=5)<br><sub>ETtoday新聞雲・2026-11-26（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 南投縣 | [新聞提到「草鞋墩雅舍」：重現草屯木造官舍風華 啟動歷史建物草鞋墩雅舍修復再利用工程](https://news.google.com/rss/articles/CBMiQkFVX3lxTE1jc0d2RHdGekFjTmZTQnBlbHFZd21ibkxRakd4Sjc2SnFGbHZrN05tWE5nMnJ4MjZ3T0RCRVhtbHJWUQ?oc=5)<br><sub>墨新聞-MORE News・2026-11-25（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 南投縣 | [新聞提到「草鞋墩雅舍」：黑瓦、雨淋板復舊！ 日式建築「草鞋墩雅舍」修復啟動](https://news.google.com/rss/articles/CBMiZEFVX3lxTE9YUDVKRUFzcnhFR0JLXzQ5NzN4eEhvWmxzbUVBVWtLRWtTdHh4N3ZhTnI2cFJLeGk4cHJBbHliTFM2eS03S2lfNUU3ZW1xTVB2Xy1pbHZQaXZEdHI5cWczWlZ4MEPSAWpBVV95cUxNWDB3UnJlRDJpdjlnamFyZlRrd2ItQ2hlUTE2M2FvamFYRC1ZeFBHczhuN3ZQcFdVbDVsODVyTWlrVV9hd2NkbVBLWUNDaWVjVHZtTzZQcEc1RTJfTU5LVk1mcXZLdlU2Qnln?oc=5)<br><sub>自由時報・2026-11-24（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 新北市 | [新聞提到「淡水福佑宮」：淡水福佑宮250年古蹟重修圓滿 侯友宜、李四川親點起馬炮恭迎媽祖上轎](https://news.google.com/rss/articles/CBMiUEFVX3lxTE5NZjY3bUlHbFc2bXZnVWZzZ3BYRkpwV2d6SFRWYU52cFk3Rml6akkyYktxdFBxb3RhTkVCM1dLMHF6SkFBVWxuVE1oY0kxNksw0gFWQVVfeXFMTmQ2SEtYWWdrYzROZ2thZU5SWV9CQUVCeTVTVEl5Zmt0N3pnbnk2b1kyV1VhLXd2N2swLUNvRXhOaXNCMkZfOVpBcFFQTVNDOUNRZTkxamc?oc=5)<br><sub>UDN・2026-12-06（關鍵字：古蹟 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 新北市 | [新聞提到「淡水福佑宮」：淡水福佑宮3年修復完工 全台20多間媽祖廟齊聚會香](https://news.google.com/rss/articles/CBMi3wJBVV95cUxOekV2bU1xVmhEWVRaaW1ybm5ldkpTVVRaWFQ4T1dJWjRLTG1xTE5xUmV1T0dYQkllZlIwVE53ZURCa1hTeXEtMkM4RzhXME8zLTFDNkhRRGNnbXNGNnZmTHFuMDdnSzNMQV9aY0dSSS1tTW9Dc05hX3NUVDNpVy0wVzBySk44QzlEUFdmZ2FIZVNSem9MblpMN0pGRGFFdENEb0xGcHA0bml5VXk5TV9PQ0dBaF8tVHo2aV9fa3YxNlAyNjM3R2txZFpNb0ZkYzlrSTVaRm91SXZiRUNqSUk3cW82T3VjakNLWHlQRmxlTUJ1eGN3MUt6MnNKV3Q5UllKV19Xd1RFeUFDX2NBY1gzU1FjNWM5SWFGLUxuQXRYS3pqSWRTNlNybG9oaHNKSGtvN1hTcHpYTk5tSHUxaUVHblM2bmIzMl9kUzg4MVFTVnc2cm5NRkVoTDJ6ZGxwaTQ?oc=5)<br><sub>報新聞 Mega News・2026-12-06（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 新北市 | [新聞提到「淡水福佑宮」：淡水福佑宮歷時3年整修圓滿落成 侯友宜出席慶成圓滿活動 20多間友宮齊聚祈福](https://news.google.com/rss/articles/CBMi-gJBVV95cUxQQm5iVDJ6N003blpmbVRMVkMxRUp1cDN3UlRYWlBOSDBWSUZfclhZbkM4RmxwTldJczlOZkhKY01PX3Z6QnVGVVZMYUxCZmxLUDR3WFQyV2JKQlRPRDZZNlRmQ1FzdklVMHBJMExHN1A5a1phUHp4ak5oRUtyU3k2azlobDdSVHJWZXFGMVJoOGhwX2FYb245aGJYWWlHSTJ3WURMamVjQVFVb3djM2FEbjhnVmdCRVlJc1JjTWdLYjdzM1NYZktEc0ZSQ1Z2MnhXWm5fenRMUnE3UHBoV3g2MjJ4VkxCbXhSQ1Mwalpnb3k0LXl4X21YaG9iT2R2TDNzQi0xaW5YV0ZPZm03eWlRRVdoc0E2cE1sQmNmaVplajRzTENRSjl1RGJITFg2V2tTeVBrZlZOeXd2ZEx2NGFrYms2U2x0Z1VCcU83NFNsUEhZUGRhb1ZUalFtTHE3VFBvcjRvVTVZT01nal9LWjdDNXlIaW1PZ3ZSZlE?oc=5)<br><sub>LIFE 生活網・2026-12-07（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 新北市 | [新聞提到「淡水福佑宮」：淡水福佑宮舉辦巡香遶境活動 侯友宜贈匾祈求平安](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9UTlhXX1dPSHIxMm1vc3BjTUlONzlSdmMxTzRIclVxcHdycEx4VGVuSUlScHU5cjNTbmJUVFZYM2VFZFp3VXlqX2pGNzdRSlFzYlE?oc=5)<br><sub>蕃新聞・2026-12-06（關鍵字：古蹟 火災）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 新北市 | [新聞提到「淡水福佑宮」：百年古蹟風華再現淡水福佑宮完成3年修繕工程舉辦遶境賜福- 生活新聞](https://news.google.com/rss/articles/CBMijwFBVV95cUxNR1NSQlFqcFgybExXaFdtZFB1NGZMdkpwRV9qUkVNTGtPdlFXRXo5YnRMRnloOWw2Q25xdXJFMkhsemVOMjZ3S2dGQXdSSG90SE5JelZNY2hhWHRlMDczZjlxOERmUmlMTEdlcnlaX0c4SXowWldac0dzdU9ySGJ4LXUzZmp6RHJGVDd0TDNxdw?oc=5)<br><sub>PChome Online 新聞・2026-12-06（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 新北市 | [新聞提到「瑞芳瑞三鑛業（本體為整煤廠、運煤橋、整煤廠辦公室暨倉庫、廢水處理廠）」：猴硐瑞三鑛業整煤廠二期修復工程 榮獲金優質獎雙項肯定](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9PMGZ6UnNqSm51Yk5lMWNVMkVteUpDR0tMd3ZveTZrYzRheTlqQ3FpdTREcklNZmdIN1EtSVlERkxWMXRZZkhFRVgybTZpeEt5TkE?oc=5)<br><sub>蕃新聞・2026-12-05（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 屏東縣 | [新聞提到「屏東市勝利新村、崇仁新村（成功區）日治時期軍官眷舍」：複刻活化歷史建築成功經驗 屏東東港、潮州也將有「勝利星村」](https://news.google.com/rss/articles/CBMiZEFVX3lxTE9tcUlUbzJqXzZjdVBySm1rR3BiUzJtYkptZ19sV0ZSRjcxWG9CSmpPSVBYaWFUc19SYmloem5sM0xvazZ4NHBxQlVueC1lcElHMm8yLTZWVnVZZ3M5cUlvd2pSejHSAWpBVV95cUxObnR6V1VkWTVRWGQ4SDdHTE96SVN3WDRVYmE1Z1MxWHZxU2VkaG00Y2dMb3RzX3hZc2JaVmZMMG52ZnZxNXE4dGtzM1R5NVk2QjY0S1JGa3dfc2hmRGZiblE2TmNrdG1ndVpB?oc=5)<br><sub>自由時報・2026-12-13（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-14 | — |
| 參考 | 屏東縣 | [新聞提到「盤花與花包」：一盤鮮花藏著客家的生活智慧！傳承超過85年的「盤花與花包」登錄無形文化資產](https://news.google.com/rss/articles/CBMiX0FVX3lxTE1IUnZqRGFRZGw3VHdVVzRqN3pTREJkWkVycWdkbVlkWHRRSkJIQmozV3NYM2ctYTBZamZHTXlraW95aWZBeTh4YVpMOVNubFJzQzVZN096dTNoYjAtX1JV0gFkQVVfeXFMTkg3SGVLV2E0cmNHeGhqVmtwRWxQZHdPdXFnMUt2a1hYZnlQTmNCdXI0UmhwWXVrTzA0OTRvNDk1bVI3VlZWdlJ6VmktT2hoY1ZYTnF0THRjQ0VscFF2Nm9zTVdSRA?oc=5)<br><sub>倡議家・2026-12-16（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 屏東縣 | [新聞提到「盤花與花包」：傳承85年！屏東內埔福善堂「盤花與花包」登錄無形文化資產](https://news.google.com/rss/articles/CBMidEFVX3lxTE1CTEJ5M2otSTkwYm9jX0YyQlN0MjVYWGJ4c3RfbmZ4NVhqS2lCS1pLRm52R21qbm5KdGxVeUJHbDU5Z1JkeUMyRjRUOTZ4WEFGOVpjOFk2NmFiM3ZKamFWQnppWGRUcXFUWDFkVV93OGwxMl8y?oc=5)<br><sub>彪網媒・2026-12-08（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 屏東縣 | [新聞提到「盤花與花包」：內埔盤花與花包列無形文化資產](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5GYmc5cVVfcGJhQ1E1X3dONkZ3NGRSdnlaeWdHSnZtV2ttVmVkNUtsTzdkR0Y2RWg0YzVmRTFFaVlNLWtNcDk1OWNsUzMxS3ViQ0E?oc=5)<br><sub>中華新聞雲／中華日報・2026-12-06（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 屏東縣 | [新聞提到「盤花與花包」：內埔福善堂「盤花與花包」 登錄無形文化資產](https://news.google.com/rss/articles/CBMiZkFVX3lxTE0tSGVTUHFybkNfQWlIMFNQaXJORW1CclRNZDdzZXl1YlF1UDFOckNzY2k5TjR0XzJuYTJ1MUxOcnBBZnJwVHhvVGMzdGlZT1M5RGd0bk80UE93dXlxZ0ZIWVNaeHBRQQ?oc=5)<br><sub>客家電視台・2026-12-08（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 屏東縣 | [新聞提到「盤花與花包」：內埔福善堂「盤花與花包」 登錄無形文化資產 ｜ 客家電視](https://news.google.com/rss/articles/CBMiVkFVX3lxTE05SVREYkE1Rk9YNUJjTGZvUmJxa1FKRU4zeTRocVVYVFZxUnQ4ZFB4QnRLVkhEeFBwcFdGc2NESmItWjYyZ0EyX290MGRmczcwQjZwVHNR?oc=5)<br><sub>LINE TODAY・2026-12-08（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 屏東縣 | [新聞提到「盤花與花包」：六堆客家盤花與花包 登錄無形文化資產](https://news.google.com/rss/articles/CBMickFVX3lxTE1zZ3gyNjFodlVDVU45M29iMDlwNkZrN0dROVkteFlQT3JCQVNwRGczQ1lQVklOZzhLemdlTHU3RnZ2dmRINUlPVDBiTkMwRy1KVDBTV1A2RURKdnpBZDZ0OWlZR0lNdEUyV1VTYVNHbUVPZw?oc=5)<br><sub>國語日報社・2026-12-06（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 屏東縣 | [新聞提到「盤花與花包」：屏縣府攜手無形文化資產「盤花與花包」保存團體福善堂 走進校園傳藝](https://news.google.com/rss/articles/CBMiYEFVX3lxTFB6YVhGa3E1YjRXQ3g3YXZFSlAzNHNsUjhhWjN1MTRJR2JDeS1xZ0dsOEF1RHpFNVpMc0Z0ODE2dmNwRzF2RWFTUlRVTk94WGtVVzdZSGluaFZlNVU1eWZredIBZkFVX3lxTFA2THFyU0txVkt5MjR0eFpkZDJxQ2ExNmRMMmV2bGxlVmE3SG9LMXd0cHVXR2RlVWs4anFMWHNHd1prajRWSVBLNmZ5TzNIODV0bmhHRFJBVGJNSGVzZmw0WTQ0Snlqdw?oc=5)<br><sub>自由藝文網・2026-12-06（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 臺中市 | [新聞提到「翁子公學校校舍暨宿舍」：翁子公學校修復落成：老校舍續教學，日式宿舍規劃客語館](https://news.google.com/rss/articles/CBMiYkFVX3lxTE1ua0Q2UE12dGROQjlSekk1QTNIcnR6b2NFejFtZHh4OGxGeU00OUtwV085dXpTZldtWGxCUlVISE41VzRRZy1QcTdxeXU2UTdsY1M2LVI3UkpwSVowVVBZblpB?oc=5)<br><sub>moonvoke.com・2026-11-21（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 臺中市 | [新聞提到「翁子公學校校舍暨宿舍」：翁子公學校修復落成：老校舍續教學，日式宿舍規劃客語館｜喚月部落格](https://news.google.com/rss/articles/CBMiYkFVX3lxTE1ua0Q2UE12dGROQjlSekk1QTNIcnR6b2NFejFtZHh4OGxGeU00OUtwV085dXpTZldtWGxCUlVISE41VzRRZy1QcTdxeXU2UTdsY1M2LVI3UkpwSVowVVBZblpB?oc=5)<br><sub>moonvoke.com・2026-11-22（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：古蹟修復不只是保存！台中州廳活化再利用 專家交流永續經營新思維](https://news.google.com/rss/articles/CBMiUkFVX3lxTE1laVNhOWphRThJdE8xRHBhTXFwWUJoOUhIMlFYTE9tRFV5blNtdDBmd3JmWDhScXZLM2J3bXRhRjAxakMtNXppRm12NzN6QVRVVFE?oc=5)<br><sub>蕃新聞・2026-12-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-14 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：台中州廳修復亮點 郭俊沛建築師領文資專家學者參訪](https://news.google.com/rss/articles/CBMiUkFVX3lxTFBnV3diZm1ZamFxcDl0N2lkTzFfdmxqZzNOaUJRVXY5WjVOeVNpNERvS1lqZTE0Y2U4RTZZbmZRV0J2VGxLZGtoRmNjUEhtNUViMXc?oc=5)<br><sub>蕃新聞・2026-12-05（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：台中州廳修復亮點曝光！建築師親自導覽 專家齊探百年古蹟新生命](https://news.google.com/rss/articles/CBMiUkFVX3lxTFBLUkpnSkVnOF9OVVNGNEl3N0xTWnR2alBTY2VZR3BkeFlXUERuUTdnUkVzSlNTS2lQMEVnaS1EOURSTWpYTGpONXlaWE0yVzF2TFE?oc=5)<br><sub>蕃新聞・2026-12-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：台中州廳周邊舊城美食小旅行 文化局推薦阿鎮果汁、春水堂創始店](https://news.google.com/rss/articles/CBMiUkFVX3lxTE1ETE5reGI3cENtYU5YSEt2dEMxY1Zuc0tfNlJnY3Jmc0lDNEp6ZDhwUXNQS3lOU3JwWHB2elRIOElBZzVKNjdkYjluU0UxY1hZTmc?oc=5)<br><sub>蕃新聞・2026-12-16（關鍵字：歷史建築 火警）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考・新 | 臺中市 | [新聞提到「臺中州廳」：台中州廳百年古蹟華麗重生！建築師郭俊沛親自導覽 揭開老建築修復背後的故事](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPY3RUaFNneDFLQVh2SjZVanUxTHYwMUhlSWNNWVZTNzFubFRCcF8tS0FtaV84QkxxNFFOSWtlUllzRjhiQ05FcDY3Um54aEpYWTZ0ZUtGblZDX0tzY3NISENNY1VuaDdGM0xQV2trWTZreUtWaXYyT19fTWRCb2FhNmhzNFlsMkRU?oc=5)<br><sub>PChome Online 新聞・2026-12-05（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-28 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：台中州廳百年古蹟華麗重生！建築師郭俊沛親自導覽揭開老建築修復背後的故事- 生活新聞](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPY3RUaFNneDFLQVh2SjZVanUxTHYwMUhlSWNNWVZTNzFubFRCcF8tS0FtaV84QkxxNFFOSWtlUllzRjhiQ05FcDY3Um54aEpYWTZ0ZUtGblZDX0tzY3NISENNY1VuaDdGM0xQV2trWTZreUtWaXYyT19fTWRCb2FhNmhzNFlsMkRU?oc=5)<br><sub>PChome Online 新聞・2026-12-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：從官署到文化園區 台中州廳特展帶你讀懂百年城市變遷](https://news.google.com/rss/articles/CBMiaEFVX3lxTE5vY2pDcnNsUkI1NGVSdWVROXJaWlpUdW5LQmxXSmVpUnIxVEpHbU5RZ0ZDc2JicTNpQ0t6OTdHSUhZWXRZX1ZwUFNQNENoM2VfMGwtb0tITXRfdk5GLXpSVEFCVmtycl81?oc=5)<br><sub>新華報導・2026-11-23（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：從官署到文化園區！「台中州廳的前世今生特展」邀您走進百年城市記憶](https://news.google.com/rss/articles/CBMiTkFVX3lxTFBoMFA0R1NrRkRxeUEzVFpkUTRoanZCWGp4VVRSODhYR29MSG1WSUpaRDQ4UFZ6azhkeWFGaXlocDlpYXBka0RrUmxwSzl6QQ?oc=5)<br><sub>享新聞・2026-11-29（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：從官署到文化園區！「台中州廳的前世今生特展」邀您走進百年城市記憶- 娛樂新聞](https://news.google.com/rss/articles/CBMikAFBVV95cUxOSi1WMU1aU2tVc0pxVEFUSEhsaENtdjloYW1vaG02T1dZTEpCYnltWTdpYnpVZXh4cXNkb0MzWlNUMVJNMWRqcVR2TEgtNWpFbndfUW5vUXc4Um5ISU9IancxUi1FUDJYMGtzR3FyNHJrOFJLUjJzZURKYzlxLXVDNGpNSDM2amQ1WnBTRmZURVQ?oc=5)<br><sub>PChome Online 新聞・2026-11-29（關鍵字：升格國定古蹟）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：百年建築藏綠色智慧！台中州廳修復融合現代永續設計](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5IcU9kTzN1aVRLUkJPcXI4VnBXS2p5aVItbU9Tc2pUZGhxVDJpZG1UVWdxb2w0cTRpMGxzRkFPUlloSmZQaGNKQnZfZ01vZXRwU2VKVVREVUpYVVhQM0dv?oc=5)<br><sub>臺中市政府全球資訊網・2026-11-27（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：臺中州廳修復 融合現代永續設計 ｜ 青年日報](https://news.google.com/rss/articles/CBMiVkFVX3lxTE5adlM3clBMeXpseGNmUlBoTUo1Uml0YzBBVUZ2RWtNTG1KNzNTMExHem0xbWVHeGxJLV9EeURNcDhENHdBTkpxWERuejh6M3pqVFZldmpn?oc=5)<br><sub>LINE TODAY・2026-11-17（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：見證百年古蹟重生！ 郭俊沛建築師領路導覽台中州廳修復亮點](https://news.google.com/rss/articles/CBMiQkFVX3lxTE5ON0xJWHF1SENSTUtidUhpSm9DNThXMFFZTnloS1ZPTXpHWFZFb2x4YWtaM19xbDYxQktlSkdSbEFYQQ?oc=5)<br><sub>墨新聞-MORE News・2026-12-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：見證百年古蹟重生！郭俊沛建築師領路導覽台中州廳修復亮點](https://news.google.com/rss/articles/CBMiX0FVX3lxTFA4TDVBMkw3UFFpZWR3QjhCaGxLXzdxZ0d4dWU1V1F6VC1MU3pSWHExejMzeWxFT0VlMkFGQl91SWdLOW1wSGN1VFZpeEoyOU1vaFlINE9sU2hCZVlfc0xv?oc=5)<br><sub>臺中市政府全球資訊網・2026-12-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 臺中市 | [新聞提到「頭汴坑警察官吏派出所」：中市太平兩里新建活動中心啟用 頭汴坑警察官吏派出所風貌重現](https://news.google.com/rss/articles/CBMiUEFVX3lxTE1SU1c0djgxYldNTEg3NGR0NDJyV2hPWGFFVl9WaWljc2pSVG9kSkFiYzA1Z2J1bFFaUHYzNTBIa1B0UjN0WE91aTNFZUh0NjAt0gFWQVVfeXFMTjNwai1FVW4tbUY3U2xQNlRCQ3pkTVRLRXZFWXFyOE9pbWhfREVKa0R0UU5LeTB0MXItd3owNUpOZlJyeHhQb0IwcGdrLW1WMkRmbk16U0E?oc=5)<br><sub>UDN・2026-11-19（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 臺中市 | [新聞提到「頭汴坑警察官吏派出所」：頭汴坑警察官吏派出所修復完工 再現百年風華](https://news.google.com/rss/articles/CBMiUEFVX3lxTE5jZ2JiZUtKRktfQ0s3Um9Cc0s2cXF2MXFPUF9GZmpWNjUtNWh0OF93TGxadFcxZFZxYjktb3hVZmNlZ1Fuc1hMU25zME8zNGhR?oc=5)<br><sub>台灣生活新聞・2026-11-19（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 臺南市 | [新聞提到「原新化街役場」：台南新化街役場古蹟餐坊｜在歷史建築裡享用排餐，順遊新化老街](https://news.google.com/rss/articles/CBMiTkFVX3lxTE9YdDczS2t0WVozaEl6eUN6dDZwekR4UkwyTWpPTW9XSVVta0ZlUWpJeHl1cV9sMnNqOVRXTkl1NHoyT3RINTVhZVpxUThOQQ?oc=5)<br><sub>輕旅行・2026-12-10（關鍵字：古蹟 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 臺南市 | [新聞提到「原臺南縣知事官邸」：126年古蹟要掰了！台南「知事官邸生活館」超浪漫卻撐不住 在地人揭2致命原因](https://news.google.com/rss/articles/CBMiZEFVX3lxTE8xMzE0MmJWdVlVTDQ0MmRyanhzX2NBbWVjaUNCV3ZNc1hsWldtQ2gxMklaUGJ5SUlSWGdlWV9tcVZaczVrLVZVXy03Wnl0RFIwNG1KRlhXS0x2bmhZVHRoU0liMjQ?oc=5)<br><sub>鏡週刊Mirror Media・2026-12-13（關鍵字：古蹟 火災）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-14 | — |
| 參考 | 臺北市 | [新聞提到「北投穀倉」：北市唯一穀倉建築古蹟「北投穀倉」啟動修復估117年底完工｜ 地方](https://news.google.com/rss/articles/CBMiX0FVX3lxTFBJRlNVRmd4V3JDN0ExanNyMlU0VHRNaDdSR1JpZU1Yc0Z6UHVKZ2pPcFo4Rmw0S18wdXJSY0U2THVIbzhTZ1hIR2ZlbXEwbG9icWxVVUl3b1NRaWZiQ01F?oc=5)<br><sub>中央社 CNA・2026-12-18（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 臺北市 | [新聞提到「北投穀倉」：北市唯一穀倉建築直轄市定古蹟北投穀倉修復工程正式開工打造稻米文化與在地農創新亮點｜ 大媒體](https://news.google.com/rss/articles/CBMiVkFVX3lxTE5uWHljY0lVbDRIU2FuSkRqSlZmTUMzSzJ0ZXFHM1ZJZ1NyM05wNnh2Vm9vM0FuLUNHSFcyUFRoN0N2Zm5BTmZBdGxkRXQ1WEVaZjdwdEdB?oc=5)<br><sub>LINE TODAY・2026-12-20（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-21 | — |
| 參考 | 臺北市 | [新聞提到「北投穀倉」：北投穀倉古蹟修復工程開工 總經費1.4億元預計117年底完工](https://news.google.com/rss/articles/CBMi4wJBVV95cUxQSmM2UDlYYUdxazBEcUp5RXVKN0pJNFZBWWtOMWQ4OHVjTlpQNmlZbGdFY2RvV0hiNjhhN3l5Ymstdmp5SWIwWTY3X1VUaGVZemUtTzBLSTk1UXRVZ0tnQXZ4NkN2di0yUmtqWkpSQ2NjdEZraHNPS0JSSEdteWw1bVZjc2I5WVgzY3pCWDQxRUEyeUN5djAxUDNuWlJTN0VISG9BWG10TklUZWVfRzhMVUp2NmxBZndWekpNTTlwb0FndTVORnRlYUZfc3FwZWFZRWNUTFZzSGFiTUEyeUZ4N2VjWV9MbHRDZ0lIdUxZM2V5SlJBTlhIN05fNzZncVlXN3hiNktmaXdmVkdxSVB6UmpHQkVzYWtxQk1aU2NZN0pYbWNmZUZFUTFBMnp0OEx6ZW1BVnE0R0RxRk5RZVlPQWRHS1JhaEVVY29ZOEpnUXd3M3Z2R1gwX3RldzJtWVZXNnc4?oc=5)<br><sub>報新聞 Mega News・2026-12-18（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考・新 | 臺北市 | [新聞提到「北投穀倉」：古蹟北投穀倉 1.4億啟動修復](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5iaEdtM2xlQlhLVC1LeEpyR0d1dWxPeUI3T3VVMTlKQ0pUYklsdFNZdFRlOHFmQ0hnTW5yQXNyWXBKX09jUFM4ZThzYmNDWWNDMmlXS3dqUy1hVlXSAWBBVV95cUxPVk9MVl9EZUJtVlQ0N2VaNl9yenJMMkpFTkx3MVR1WEhRbThGQUJyeFd5LUc3SnBhb0ROV24zVFdXaEhrbjE3Vml6RmVaMWdyTk1qS05zTDlKR0V1WWx6TDU?oc=5)<br><sub>自由時報・2026-12-19（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-28 | — |
| 參考 | 臺北市 | [新聞提到「北投穀倉」：台北北投穀倉12月17日開工修復 總經費1.4億元預計117年底完工](https://news.google.com/rss/articles/CBMixAJBVV95cUxQcmlXM2FnN2VLNmhzNnBiaWRIRGxRYzFKRjdScU1XMnZDUnRBWG1kUW1lMXNnM1hIVHNCVzNTR2twQ01LVmtWQmd3ZS1aLTBkV0NTOHk0N2ZMV2tZOFR6WDlGUGd0TG5VOEFLa3J3SEdXOUpZTEVweno2SlAwMEdBZlYwdFQ2dFM2Y3hpYmlNZUhqYU1KY3V4VWxZOGp0bjJDTjRDRDdUS05HUzVHSVFSQ0M4clhnYS02cHFTS3V4VDdWajNGLTZ1d0RWTzZNcDNscnpMbEVLRmRvVDZKV0FfTFJJWVZPTkhkeTcyYkRNMjd2dzBLemx3U200eWdtRURwZHhXSWtLdFI4ajJoY2FpSDAwMXprLXhUYUxpTXRQelZrbEhqcFRjdXVVY3BrUWg1eVd6NTQ0Y1k4eGZBRktDUm5MRlY?oc=5)<br><sub>LIFE 生活網・2026-12-18（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 臺北市 | [新聞提到「國父紀念館」：北捷國父紀念館、市政府站閘門檔全拆除改紅綠燈號指示- 地方](https://news.google.com/rss/articles/CBMibkFVX3lxTE1PN3RtdFdkaTZvV1U1Q1ltZzg1RFdEQjVJN1QyZWZSUGVudHBZVXFvTHBiekhIUW5ON2Z1R01oangyTUQ1U0UwYVBmX3FkTDF2b2hIa05GSkZ2VjdjVUJBZzV0cFJnZ04zWHRPel9n?oc=5)<br><sub>華視新聞網・2026-12-10（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-14 | — |
| 參考・新 | 臺北市 | [新聞提到「臺灣大學醫學院舊藥學館」：臺大舊藥學館——老屋搬家之後｜林崇傑 - 方格子](https://news.google.com/rss/articles/CBMiXkFVX3lxTE13SWJUU0NwbVZmRWRySG9xZDdYYXQwdm1HYnhDb2dPdEZCQUMxRldRT0dvM1ZRMVFpQWlVbGNGRXBQUG9YVjY0dG5iNVlVVExWR1p5aXhzNlZvRG5BN0HSAWNBVV95cUxQQkV1MC03NjRuMDEtcU5uNXotRUptRVcyWmJQelFhVnV0U3hNaVhzcXdLdmVvU0I2NWl5TEI2TG1DZmVhZ0JMUzE5Q1RiaGZ1SnNpbC1TWmJmeVd2V3BfWVFJNDA?oc=5)<br><sub>vocus.cc・2026-12-13（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-28 | — |
| 參考 | 臺北市 | [新聞提到「艋舺青山宮」：艋舺青山宮2匾額、鄭用錫父母誥命 北市指定古物](https://news.google.com/rss/articles/CBMiUkFVX3lxTE0tRVgxU0RMRGlCSmt5aGV6VURfR1JQN3F0X2FISVd6TFZZR2FmUS1qandJVjdscEZwczh1V1VpX05fc3J3NzVaWU8wVGV3RHdHUFE?oc=5)<br><sub>蕃新聞・2026-12-17（關鍵字：指定古蹟 公告）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考・新 | 臺北市 | [新聞提到「艋舺青山宮」：艋舺青山宮古匾等3件獲指定古物 呈現清代台灣社會面貌｜藝文臺灣](https://news.google.com/rss/articles/CBMiS0FVX3lxTE5weEMzNG9lNjg3Y0NlZURhMFVSNE0tQmdUOWcyZjNNc1p5UGIzVVV2VHRxc3dPZFRFU0hLQmdYRGJlTUMyaUx1VXU4VQ?oc=5)<br><sub>僑新聞・2026-12-21（關鍵字：重要古物 指定）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-28 | — |
| 參考 | 臺北市 | [新聞提到「艋舺青山宮」：艋舺青山宮古匾等3件獲指定古物呈現清代台灣社會面貌｜ 地方](https://news.google.com/rss/articles/CBMiX0FVX3lxTE9iaDkwR2dJRUhOR0FVcUk1S3ZQTkNuZ0tnNlRibHRpSl9LVVQtV0kzS25yTWtzZ0FfcDZ5U3JqRmNjNUl4M0tYckpiem5tTEs2UXR3MGozM201b2ROTW9r?oc=5)<br><sub>中央社 CNA・2026-12-17（關鍵字：重要古物 指定）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 臺北市 | [新聞提到「艋舺青山宮」：鄭用錫父母五色誥命及艋舺青山宮古匾 獲指定為臺北市古物文化資產](https://news.google.com/rss/articles/CBMiUkFVX3lxTE56OWlXN2tOUGdzYWhWR3gzZmw1RHRFZ3Bkbk81TkdGWkdRa2t4NjlCLXAyNUNEV1ppSXhtOWU3c3VlajJ3dURnQVY5X084ZXVnM1E?oc=5)<br><sub>蕃新聞・2026-12-17（關鍵字：重要古物 指定）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 桃園市 | [新聞提到「大溪蘭室」：桃園文化資產保存展豐碩成果 景福宮、大溪蘭室勇奪國家級殊榮](https://news.google.com/rss/articles/CBMiQkFVX3lxTE53WDFTdWtGUWhBSXRPc1hhSW9zZVg5RWN6dks5SEFJdXo4dDNGOXVxMnVzSHF1UHhESVpsdENUbXdOQQ?oc=5)<br><sub>墨新聞-MORE News・2026-11-25（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-14 | — |
| 參考 | 桃園市 | [新聞提到「大溪蘭室」：桃園文化資產保存展豐碩成果 景福宮、大溪蘭室勇奪國家級殊榮 ｜ 桃園電子報](https://news.google.com/rss/articles/CBMiVkFVX3lxTFBHa3BDWDQ5R2ZTeGhaMUZJY1FmZXNNREx1X0NONzFCMjN3NFA5aWJKRWZESDZPTnR0X3FtNDhWZEVLdy1WN2d6QmpPOXdRdVNGSEFMYVR3?oc=5)<br><sub>LINE TODAY・2026-11-25（關鍵字：重要古物 指定）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考 | 桃園市 | [新聞提到「桃園景福宮」：桃園市副市長蘇俊賓主持會議 桃園景福宮、大溪蘭室獲國家文化資產保存獎](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9xcjNyZFlqZVdhX1hsMG9rd3l5WGN1VE84VENWdDlYWFY2b3Y4RGRBdmVhZzk0TDQ2NlBvd3Y3UlNOX1dicWtfZHFiUnZVWlhfU3c?oc=5)<br><sub>蕃新聞・2026-11-25（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 桃園市 | [新聞提到「桃園景福宮」：桃園景福宮、大溪蘭室雙獲國家級肯定 蘇俊賓：公私協力發掘桃園精彩文資](https://news.google.com/rss/articles/CBMi3gNBVV95cUxPZm81Wlc4TmpFOW4tdFA3RExiRjdTNlNqYmdKUFgyNTBXN2tpUGo5aHhGc0p6VWpsNGNsMGhNTUQ1Ml91cHBSV0ZuU2xucU1Vc1ExeXhOTXdjb1MtR3oxUUFvSHlsY1BDSGQ4NzdtWm5vMDRpV2ZkdnU0U3ozYnJFV2hfeG5ueE54TGNPd1lBMzd2RnQ1dGRsa2dMczdoU3I1Vl9mVmI0eXlCYlg1dWMwMUI0aXJCekFCTTJmTFpNdGpTTG1pNjJVdXNLQkZiOV9LR2lvbU12TWpqZ1ZvMHhGQXZWZE13aFZtT0U4Vkd4Undad3pYY2swUWxTLW1rSnJZcGxUcE9WT2ItdjNkamdPbnJ1bmN3UnFZbXBteTNRNWpjWGhEN24wamROSkpJWjd2YzM1Y1U1Y0owd2JORm5teDJpT0MtbVV5dU1qMTVVOUlfeV9aTzdaN3hzUW1xamx3NWNIRGotTUFWWWhyZ2tWbHpER29DNk1YeWRKd245N1Zwby1fTjRsWU1IN3gyQzFhOFhPdHdsNFljcWJFT0VyWWpmZmd6eWZPc0NZYUxiSGlHeWx3V092Z1JkdXdsaHBrM2VsQXRkT0dnYllmZk9nTERJN2oxMFNGOWxSXy13?oc=5)<br><sub>台灣好新聞・2026-11-25（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 桃園市 | [新聞提到「桃園景福宮」：桃園景福宮、大溪蘭室雙獲國家級肯定蘇俊賓：公私協力發掘桃園精彩文資- 政府消息新聞](https://news.google.com/rss/articles/CBMijAFBVV95cUxOSGNZYW9ROTR1cThORDVlc1BNUEVkbGY5RTJtdXBrNW1hcDFJMXJKYjVPZ3hhXzkxbUFFdkN6X0c3ZjNfc05VZDhrUEFXRUVIeERVbHhWdHpiQXQ2Tk01RWVJcUd5NkZYaS1HNmhMbUNKUmVqSURwVDVGcUd6T25uenlpV0ZzN0ExNTE2Ng?oc=5)<br><sub>PChome Online 新聞・2026-11-25（關鍵字：重要古物 指定）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 桃園市 | [新聞提到「竹圍福海宮」：主委遭槍殺震撼地方！揭密桃園大園百年「竹圍福海宮」 飛輦轎成全台唯一民俗奇觀](https://news.google.com/rss/articles/CBMiU0FVX3lxTE1UX3pBSG93SzA4eGhmb2p0T0ppZFAzQWNRaUJ2TnBYZFZOcVFUbU5IVWdybDc2OUdodkpyS0ZqQkZRbllWcDAxRG4yMmM4eGl6UnJR?oc=5)<br><sub>鏡報・2026-12-05（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 桃園市 | [新聞提到「竹圍福海宮」：疑4億拆遷款引殺機 竹圍福海宮主委遭國中同窗開槍爆頭慘死](https://news.google.com/rss/articles/CBMiggNBVV95cUxNVE83NXFmX1E3VDl0cUNmcTFrbWkzMTJBY3pPNk9DM0x0bkJJeUJSZmx0MHJOZjY4UU1ZdF9xZm1qUkFJcGl4TTAwZUNLbkxzMzI4YkxIamJrNzRLcW9rcU9vUHdRM0hzbUhQOXBDSi05SF9feUtaS3hHOE1ScDd6ZEZuRUd2QkJ3U09TbWFpMG5yWThaX2NzLU1aem9TdEY4ODRaVkhuMVVFTzJuLW5iZC1aVFFvYXlzVFZXWTk1bGJWOG1VbXpmRDJWdGh6VnVWb3pTelk3b0lINFkwdFVFS3RIS3ZPNG0tTDdhWkZLQ05Vb0x1NTJhRmRfVHl4Z1QyMUlHM3I5ZFFTRXpjYWJWWXo1TWVERWg0UW9mX0lydEQzSzFLOC16dWlBOUNrNS1BMVlmT2VsZ0x4bWNTZ1NZUDYtRVdkZTNROU83MVF5ZzlDeklQMWdJZGN1bUFPaGN3SjdIZVhySm9GQ3VfU0R5V3E3SENqM0ZyMGFiZTNrdHp3dw?oc=5)<br><sub>LIFE 生活網・2026-12-05（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 桃園市 | [新聞提到「竹圍福海宮」：竹圍福海宮主委遭槍殺！69歲管委遭羈押禁見](https://news.google.com/rss/articles/CBMiowJBVV95cUxNeEhnQjNKVUU0YnlhUFBvMG1pUEZQa1pqMk9Cazc3UkNfVFNPMVFaLUNRZTdYQmxTTk50WG83Y05BYnNWTlpKQ3BxOTB3Nm1oYlY5ekwyYUNWOVpYRS1pSlVQRHU3dERWTnc3UGpSX1gyVTJvcl9qcGU3LUlGZTVvbFRsZnU4c2lyMjBQdGczRGNiMk42OEF4a0lTSkp5bzVHeG9Ra3ZYbXc4T0c0alF1ay1BRlEweV9nWmtOSkp0T2NoQi1CM1hZdmRjR1NrbHo2Vms5MkFJbmRvTjV0a0dHVHBMTlBoOEdRb2poejZub2NpdWg3RGtoYUNtMzZ3NEVPenlKTmJqcTYyVmptVnFvZG82d3VJbFE4RVluN08xVjJiZGM?oc=5)<br><sub>LIFE 生活網・2026-12-07（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-14 | — |
| 參考 | 雲林縣 | [新聞提到「原北港武德殿附屬建築」：北港武德殿附屬建築 3500萬元修復](https://news.google.com/rss/articles/CBMiiAFBVV95cUxNaFhkNGt4WEhzNzNxN2RYUlR4WlhzN1pwa3VtSXdGQk9vUWtFUnRpc1ZqSjhOWWZ2a20tSWEteTNpVlpGcVFPb3RvUFRtMl95QU03NHljMFgxRFpKdUlrX0huV0ZuOFpaQ2JTNjR2V3JUMzBxT0M5M0NYLVFfektfcWJ6dzJzN1RS?oc=5)<br><sub>中國時報- 翻爆・2026-12-16（關鍵字：古蹟 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 雲林縣 | [新聞提到「原北港武德殿附屬建築」：北港武德殿附屬建築動工修復 未來打造「北港好食館」](https://news.google.com/rss/articles/CBMi3wJBVV95cUxNakF6UmE3a3JaYTVsRkJPZl9yb2ZGVVMtSmo5MDhMT0tDSHc4MmszX0lZQUVkZ2dKaWkyU1VYQVhXQ21Ea01aWUtYdTRkUWE1clUxOGFMemhxMjJudjZOaW1pbjJ2N2FCRG9rQ2pkMXZMM2xGdmhhT05JZEMxa0JOR0V1NjlXbDJONUxsRU5PR3RDN2RtX3R0SkZ6SG9TamV2UXBoQmRtSV92bi03M1ZGOXdFQ0xGRlAwUnVPb1UzU1NMZ25qbS1EdnZiRWp2THNOVWI3VmcySU5QLWNQNGg2UmVlX3BqUk5tYmt0NWRQM0s0eGh0cUZ0UFlma2pLalM0REZqZlRsTy01N3RiNmRJZHlRcUk2Y2tfZzNoakExbHI1MXJaNWF1Y1NYa1FhMFNNT2FmMnpJdjE5bTNzNjFFOU85VndtYTd4UmxQMkJSREdTVDZtNWZpV21MczRSaG8?oc=5)<br><sub>台灣大紀元・2026-12-16（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 雲林縣 | [新聞提到「原北港武德殿附屬建築」：原北港武德殿附屬建築坍塌 修復動工](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9kWmd4eXdUU1BhNzBIWmRMSDVENFA1YTh5Z1p3Z2V3a0FLeUtzWGVUUktYTmhFRUpibGYzX0doY2NfNENLRWw3ZTJzS0JFVF9ObGhoOTVRNzdLSU3SAWBBVV95cUxOR1M1TjE5X0FHdmUycXhzYS1ucFB5SnZpUVVGU2VjSUFsdWdxX1F5OWFENmxKcVhFbzZaaHdIVktKQThFWUNlMTA5T2xwUFVuSTVpVDMycEc5S1ZEM1F2NHY?oc=5)<br><sub>自由時報・2026-12-03（關鍵字：古蹟 倒塌）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 雲林縣 | [新聞提到「原北港武德殿附屬建築」：斥資3500萬修復！原北港武德殿附屬建築動工 將變身北港好食館 ｜ 中華日報](https://news.google.com/rss/articles/CBMiVkFVX3lxTFBRRW0wdzhWa3hYS0FDbExGMmNOYnIwWElWaTV2cTRlS1E5UTdVYlRXNGxfakpkVG96SzNtODJkVWJCUzJONWl4cUo0eENabU5ULTRRaXln?oc=5)<br><sub>LINE TODAY・2026-12-03（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 雲林縣 | [新聞提到「原北港武德殿附屬建築」：武德殿附屬建築修復打造北港好食館 串聯文化觀光與在地美食](https://news.google.com/rss/articles/CBMijANBVV95cUxPVG1MS1YtQzRZZ1ljOWpzRUZpLXd2ZTN5NFU5b0E1Mmd4dzc1TjBPX2EyWEhFLVFXZHRiZkFEWVpFNlVhSkNkOG9Pd1E5a1hwUVEtSERZYWFVLTcxSHFuOVhKWi1EdXZPdXBVdWxDb1M5TlNIQ2hfUTNSVjlMcDg2R0ZoOElHWTlsSGpVeDFLSWxqX2xLVVdqU05SSFZnSXRrRXNPT05UN2J5UTVqN0ZrOXdyTjBtX3dMZ3hpLUlJNmtONHVqWXVhWGdOYmE2VlZPeDEyZkpFOGhWekRqYnJHTnJ0WWVFWkJGcDYtWEtSYmc1YVRBV1JjcDBaYWxtZ0ZtaGIyVGFXNEg3TjhGakVVa0xnTGlyaTlXRkhiTjBpTWFNMDc1Y0J0SXdleHpTUzFScWtxMHBjanNETm1NTFlVVVdXUEdFX1Fyd1Z0SmxEUXh3VE1OVFVGOHRCWXRzSkxPLUlDVy1RUGUtczExei04aTBtNE80QUZqdjFsUXJiaDV5RmU2V1c2R1dJcXI?oc=5)<br><sub>LIFE 生活網・2026-12-04（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 雲林縣 | [新聞提到「原北港武德殿附屬建築」：百年歷史建築華麗轉身雲林啟動「原北港武德殿附屬建築」修復工程- 社會新聞](https://news.google.com/rss/articles/CBMijwFBVV95cUxNUnJYWjg3aEREMWZoUHBGN1dWTV94QUd6YmRwODRMQTF6ZF8wQW1zUEtKMS11c3VfZjR2eF9UTkNyblhKRUZQZkUzYUVQZW9Cc2JWS0R4d05vRmFvTDNaM3ZnSzh2dWtZSlFxVXVyQzdiUUl1WTJzZy12UFU5MVF3TkttdW5ERm9aNlNXRWZncw?oc=5)<br><sub>PChome Online 新聞・2026-12-03（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 雲林縣 | [新聞提到「原北港武德殿附屬建築」：雲林北港武德殿附屬建築開工 3500萬元修復打造北港好食館](https://news.google.com/rss/articles/CBMiUkFVX3lxTE15ejRUOURrYi1SaHpvSVotMlJSc0JJWTFDdllaUlcwSUNwWGVRdjJpMG9PZm9jYlhJSHN5bjlVVFl6bXM3Q0JFX3ZTMUt2V3l2YkE?oc=5)<br><sub>蕃新聞・2026-12-04（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 雲林縣 | [新聞提到「稅務局(原稅捐稽徵處)職務宿舍」：歷史建築稅務局職務宿舍修復打造國際藝術村 為斗六注入文化新活力](https://news.google.com/rss/articles/CBMivANBVV95cUxPMnZnVUhaV2d6NEdnSHRJdlA2ZHZoZzlNd2VkZUtnNUtETEFSanF5ek9PcWhQb3NfNW5RYTBub21QaHpBbk5PYllXR0NCMDZxNEplOGZXcTJKYkhFUWZnRlNkdDNOQW9CNXJ1LURYSzBIY2hzZmZadHhDLVI1a0tqeTdiT28zSzA1aVYweU9jV3FScU9xOHRXNWFaT1RsakYxN2JNWUFMSVZkVVYwaFZLLUgweUFtM0p2UmNxZ21NM0N5T3FGSkpLS0ZZa1N4MEhMVm9Da0tHRi1UbUlNYUxYeEJuQWZaWTNhcVI2T3hwRXd2czRqNVd5dnU0dksyRDZoRk9BUG11RXZmNERBVFNOSkpOZGNfUGZsQ290T3hGUmhJelhxT2xiRjVEc3RJMmRlQlRtSllxOWRvNEYtYXNqdE1FTGE5ZkpCRFFZODg4S1c5VFpuc05hSUpsd2FUOGZtUlVkNXBNUlVGN0hLcmJpNXAxQVdDLVJINTRSbnA3aDhqY3hRdlRkRmplZ0ZLUTgyRjh2YWFmN0RISUNpcXNURjRZWGJLREFCWXh3MmgzTUxmelhTdkNPRjJjMzk?oc=5)<br><sub>Yahoo新聞・2026-12-16（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 雲林縣 | [新聞提到「稅務局(原稅捐稽徵處)職務宿舍」：雲林縣政府修復稅務局宿舍 為斗六注入新的文化活力 打造國際藝術村](https://news.google.com/rss/articles/CBMiUkFVX3lxTFBtTWFxZFl2emV5Z0xNOHZmWS1NcUQ3ck83N2FzUnNxU09rUVVXWVBKejh3RjdRSDJFUzc3a1VFUW5nU2pBWDAzZGhKQmpmWXZubEE?oc=5)<br><sub>蕃新聞・2026-12-15（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-19 | — |
| 參考 | 雲林縣 | [新聞提到「虎尾糖廠鐵橋」：虎尾糖廠鐵橋啟動修復 1887年英製鋼桁架重現歷史](https://news.google.com/rss/articles/CBMiYEFVX3lxTE9QQjZtOWIwTlRPeWVTVDNQWXVrRXJDMUdVS3dLd29XOVdFbklzcUxZck5qd2d5YjYyUlVGUnFUVWdTaDFac0ppRk95eUJGVm94WUxxSkJDRjhmaUhxUG1OSdIBZkFVX3lxTFAtVE1TTDdmLUFrZE4yNHB3MHRwN0V1VzdfZnAtOE9qUklRVHlQeHM4NWRZcjdFaHppZC11UlB0dEFhdzU4bnBEY2pLR0F3M3BNZ2JGQk5PREN2eHRaR25sSHp2NXBPZw?oc=5)<br><sub>大紀元・2026-12-05（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-21 | — |
| 參考 | 雲林縣 | [新聞提到「虎尾糖廠鐵橋」：虎尾糖廠鐵橋啟動修復 英日鋼構建材印記見證歷史](https://news.google.com/rss/articles/CBMi0AJBVV95cUxONnZvY3dyMFRDQ3o4ZHZ6NURhcG13NE83VlpYbHB5aUlENXNSUTFjWXhSd0lGaXdyRXB4T21iS3ZwM0c1eXJtNUIxSDdhOC12UUVfalFrZVhtZ1AyVWQ5UE1iZEpBVXVFeWRGdk5pM3JfNzUtZkJxRjhDelVZRDZJQi14bFU4UFYxcVVjT19mVlpJQVdrRHF2bG9SUDdFc2JmWXYwU2FjbGdlR2tBV2Z5cEdZT3NEXzRMZDdJc3VzbWZHX0cxcGI3OEVlVEl0SVI2WlNvekIwWmhYWXUzX252el8zRXhoUDNVZ1Z3bHlsb3hzanE3YmhCeDNtZFYtaFFac1hGRFNFeVFlbGphTnV2d2pyTkVBTzUybnEwbUJhTWNUdWhIUHV4SXdHYmtaRFVmcUJGcFRVb3dreF9OYTAxcC03X0hidDNzaWZ4dEVYNHM?oc=5)<br><sub>LIFE 生活網・2026-12-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 雲林縣 | [新聞提到「虎尾糖廠鐵橋」：虎尾糖廠鐵橋啟動修復 英日鋼構建材印記見證歷史 ｜ 中廣新聞網](https://news.google.com/rss/articles/CBMiVkFVX3lxTFB0R2dLczVJeHJqa1pFc0xCOGI0Zm0zM2RPWWJIZWd4QURKN3dPc2M2eGlBbzVmLTJQb0pjV1c5S0wwcWt1YjlkTzVTUkhYa254NGtpblJB?oc=5)<br><sub>LINE TODAY・2026-12-04（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-14 | — |
| 參考 | 雲林縣 | [新聞提到「虎尾糖廠鐵橋」：虎尾糖廠鐵橋斥資2000萬緊急搶修 驚現1887年清代英國鋼構件、雲林縣府將爭取國定古蹟](https://news.google.com/rss/articles/CBMiV0FVX3lxTFBlNks3YnJOazJCQzJFbmFldGh3d1pQbmtCLS1CWE4tRU0zN3oxcHhKWGJDTHhYTnltU09WanBHcXRKSkZSUTZqOHFKek02V1pqRU52UTY3QQ?oc=5)<br><sub>觀傳媒・2026-12-04（關鍵字：升格國定古蹟）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 雲林縣 | [新聞提到「虎尾糖廠鐵橋」：雲林縣定古蹟虎尾糖廠鐵橋進行緊急搶修工程- 地方](https://news.google.com/rss/articles/CBMibkFVX3lxTE1DRFg3WDF1dm5LYm1wQ0xZblZMNk5ETGRiNnNjTFpBcXQ1MDlnWXBXU2NmTEVKY0NYZXhsc2NzV0ExYU9BVzk0ZUhJRjhoNWw4VXJIUEVBY28yZnRZNmJ3SXlQMFpRcTdTZmsyeGVB?oc=5)<br><sub>華視新聞網・2026-12-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 雲林縣 | [新聞提到「虎尾糖廠鐵橋」：雲林縣定古蹟虎尾糖廠鐵橋開工修復 串聯虎尾文化廊帶再現風華](https://news.google.com/rss/articles/CBMipANBVV95cUxONUlGMjNNMmtOZXNualNHUE5nUW9UeDNVdmRsUUNkdnM1VEtyamd1QVZCNVcxRmhYdDJsUUpsZjF1TUMyMy1hRVBZNlN1dHVjM09EVjlrSWd4WkhvT21DYUtvX2t1X0ZQZmE3SEZuRWxQbnNlb0NuazRuTTRFUENtN0liSUhQWU02cTJBdmd4Y2U5blc0cDdiQlo3bktBVmRqS0JjSXdFaW9IVFZ3bkpOUU0xSDR1ZGNXQllHU3AzOU5Ea1A3UDFLbHVfc1BJVzVPWlJDSDh1M1VQUGFKQjdnLVJ3LTV1bW8xZTRlMURsLTg3ZjNHM1hFQ0RKV3B2U1pjQjZ5bmQ2ci0yRWQ0aG1nZmpqQW9HaXhhMERTMGp5UWVKblZIZS14eTdsZk9lbzFaUHRUWDNiUlZUeWlzVlVFQVpYaXhrbU0xOHFkSTZjNGNtOWVvRVBqRy10c3pjSTI2OTBlU1BpZlNvX25acnZfdElQUmo1c3h6RGxlTS1OOEhWY29kSzVhMFV4ZU82MDFfUkVuSVZSTkkxWkxMRVZIcXB1dXI?oc=5)<br><sub>Yahoo新聞・2026-12-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-14 | — |
| 參考 | 雲林縣 | [新聞提到「虎尾糖廠鐵橋」：雲林縣定古蹟虎尾糖廠鐵橋開工修復串聯虎尾文化廊帶再現風華- 社會新聞](https://news.google.com/rss/articles/CBMijwFBVV95cUxNMi1hTVRuQTBvZEw4WElTTzRoZ2JsdmZmQWVHN2E2VTU5am80NEllclFhMmF2VXc0WF93d0hkLU9uSFgxWDVlQWJBYTlEaHl6akJJZ1VBN1RCY3JTYkRnOHRqYVpoOFh4YjZ1MlpkVHgwRG9ZeXFxM1ZqTjVWX3BfczJHLWNsbGVSWWppYWIzTQ?oc=5)<br><sub>PChome Online 新聞・2026-12-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 雲林縣 | [新聞提到「虎尾糖廠鐵橋」：雲林虎尾糖廠鐵橋啟動修復 英、日鋼構建材印記見證歷史！](https://news.google.com/rss/articles/CBMia0FVX3lxTFAwejVpYlBXcDk3a3V5U3pKeV9FT0JmT0ZveDdfREQ4T2d5LS1yQ2ZkNWludTVOYnlBVjAySTNjUjd6b0hvOVBBcEwxNHRfdXdlWmdpZ0tETW5BbkRUeGRrdEN3aEhyNzBsLTE0?oc=5)<br><sub>台灣華報・2026-12-04（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |

## 已解決（23）

- 連結本次未能確認：rdc28.cwa.gov.tw/TDB/
- 新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：橫跨雲嘉 百年歷史建築「復興鐵橋」完工啟用
- 新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：百年復興鐵橋修復啟用！678公尺鐵道景觀步道串聯雲嘉觀光- 社會新聞
- 新聞提到「臺中州廳」：綠建築是現代發明？ 台中州廳早在百年前就做到了
- 新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：橫跨雲嘉歷史建築復興鐵橋啟用耗資2億餘元修復| 地方
- 新聞提到「永昌堂暨浯陽小學校」：百年古蹟永昌堂暨浯陽小學校修復上梁 融合中西建築特色再現僑鄉歷史風華
- 新聞提到「鹿港文武廟」：彰化縣定古蹟鹿港文武廟修復竣工- 社會新聞
- 新聞提到「鹿港文武廟」：再現古蹟風華 鹿港文武廟修復啟用
- 新聞提到「鹿港文武廟」：鹿港文武廟修復完成兩百年歷史古蹟重現昔日風采| 台灣好新聞
- 新聞提到「永昌堂暨浯陽小學校」：陽翟 永昌堂暨浯陽小學校修復工程舉行上梁儀式 老建築新生帶動聚落發展 陳福海期許風華再現
- 新聞提到「鹿港文武廟」：彰化縣定古蹟鹿港文武廟修復竣工
- 新聞提到「鹿港文武廟」：提早半年完工 鹿港文武廟再現風華
- 新聞提到「鹿港文武廟」：鹿港文武廟修復完成 兩百年歷史古蹟重現昔日風采
- 新聞提到「鹿港文武廟」：（有影片）／新舊共存、修舊如故 鹿港文武廟重現歷史風華
- 新聞提到「臺中州廳」：百年建築藏綠色智慧！ 台中州廳修復融合現代永續設計- 社會新聞
- 新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：百年復興鐵橋修復啟用！678公尺鐵道景觀步道串聯雲嘉觀光
- 新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：百年復興鐵橋修復完工啟用 斥資2.27億元串聯北港新港
- 新聞提到「臺中州廳」：百年建築打造綠色建築智慧空間 台中州廳修復融合現代永續設計
- 新聞提到「臺中州廳」：百年建築藏綠色智慧 台中州廳修復融合現代永續設計 | 中廣新聞網
- 新聞提到「臺中州廳」：台中州廳修復延續百年綠建築智慧 融合現代永續設計
- 新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：北港溪復興鐵橋風華再現！百年歷史建築修復點燈
- 新聞提到「中興新村文化景觀」：蚊子園區／中興新村15億計畫難激活 立委批「點有亮、面還沒有活」
- 新聞提到「新竹國小百齡樓」：竹市建功高中新建校舍、新竹國小百齡樓修復榮獲第26屆「公共工程金質獎」
