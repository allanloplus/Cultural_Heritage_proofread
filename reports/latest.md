# 文資網站健檢報告　2026-12-11

- 檢測等級：每週｜執行項目：official、integrity、live、links、news、system｜耗時 372 秒
- 範圍：22 個縣市、3,036 處有形文化資產、626 項無形文化資產、559 件古物、11,326 個不重複網址
- 網頁版報告（可篩選）：`index.html`｜試算表：`reports/latest.csv`

## 摘要

| 優先度 | 件數 | 處理期限 |
|---|---|---|
| 高 | 0 | 7 天內 |
| 中 | 4 | 30 天內 |
| 低 | 0 | 90 天內 |
| 參考 | 96 | 看過即可 |

本次新發現 21 項｜已解決 24 項｜逾期 0 項｜列為例外 12 項

## 各網站

| 網站 | 狀態 | 高 | 中 | 低 | 參考 |
|---|---|---|---|---|---|
| [文資知識網站（第一網站）](https://cultural.123hi.org/) | 留意 | 0 | 1 | 0 | 29 |
| [文資知識網站（第二網站）](https://cultural2.123hi.org/) | 留意 | 0 | 3 | 0 | 65 |
| [文資達人訪查](https://cultural-visit.123hi.org/) | 良好 | 0 | 0 | 0 | 0 |
| [文資地圖集](https://cultural-atlas.123hi.org/) | 良好 | 0 | 0 | 0 | 0 |
| [鄉鎮文資性格卡](https://cultural-town.123hi.org/) | 良好 | 0 | 0 | 0 | 0 |
| [鐵道文資](https://cultural-rail.123hi.org/) | 良好 | 0 | 0 | 0 | 0 |
| [從海口到山頂](https://cultural-ascent.123hi.org/) | 良好 | 0 | 0 | 0 | 1 |

## 官方資料比對（2）

與文化部文化資產局開放資料逐筆比對：有沒有新指定或登錄、廢止、升格、改名、新公告。

### 官方新公告（2）

建議：看公告內容。常見的是範圍變更、名稱修正、類別變更、保存者異動；只影響地籍範圍的通常不用改網站。

更新方法：

1. 打開官方頁，看最新一筆公告的說明。
2. 需要改的欄位直接改該縣市 data/sites-official.json（名稱、類別、announced）或 ich.json（保存者、哪裡看得到）。
3. 介紹文字若提到舊資訊，一併改 sites-content.json；改到雙人對話就要重跑 python3 tools/gen_audio.py。
4. 在主網站執行 python3 tools/build_data.py（重新產生各縣市 js/data.js），再執行 python3 tools/build_search.py（全站搜尋索引）。
5. 不需要改網站的，在本 repo 的 config/ignore.json 記一筆並寫原因。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 中・新 | 臺北市 | [「建國啤酒廠」有新的官方公告（變更/修正）](https://nchdb.boch.gov.tw/assets/advanceSearch/monument/20120329000001)<br><sub>公告：2026-11-18 變更/修正 北市文化二字第11530416231號<br>請到國家文化資產網看公告內容（範圍變更、名稱修正、保存者異動、廢止等），再決定網站介紹是否要改。</sub> | 2026-12-11 | 2027-01-10 |
| 中・新 | 臺北市 | [「建國啤酒廠」有新的官方公告（變更/修正）](https://nchdb.boch.gov.tw/assets/advanceSearch/monument/20120329000001)<br><sub>公告：2026-10-30 變更/修正 北市文化二字第11530402611號<br>請到國家文化資產網看公告內容（範圍變更、名稱修正、保存者異動、廢止等），再決定網站介紹是否要改。</sub> | 2026-12-11 | 2027-01-10 |


## 連結（5）

網站裡每一個對外連結是否還打得開、有沒有搬家；照片在維基共享資源是否還在。

### 連結失效（2）

建議：找新網址取代；找不到就改連到該機關首頁、網站時光機（web.archive.org）的存檔，或拿掉連結並保留出處文字。

更新方法：

1. 用瀏覽器打開確認真的失效（有些網站只擋自動檢查）。
2. 搜尋頁面標題找新網址。
3. 修改「出現在」列出的檔案（多半是 data/eras.json 的 sources 或 config.json）。
4. 在主網站執行 python3 tools/build_data.py（重新產生各縣市 js/data.js），再執行 python3 tools/build_search.py（全站搜尋索引）。
5. 確認沒問題但檢測一直誤報的，加到 config/ignore.json。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 中 | 屏東縣 | [連結連續 6 次連不上：www.cultural.pthg.gov.tw/vipzone/Default.aspx](https://www.cultural.pthg.gov.tw/vipzone/Default.aspx)<br><sub>最近一次：URLError: <urlopen error [Errno 101] Network is unreachable>。可能是對方擋掉自動檢查，請用瀏覽器打開確認。<br>出現在：pingtung-county/data/sites-official.json：open</sub> | 2026-11-30 | 2026-12-30 |
| 中 | 桃園市 | [連結連續 6 次連不上：scft.taoyuancf.org.tw/](https://scft.taoyuancf.org.tw/)<br><sub>最近一次：URLError: <urlopen error [Errno -2] Name or service not known>。可能是對方擋掉自動檢查，請用瀏覽器打開確認。<br>出現在：taoyuan-city/data/sites-official.json：open</sub> | 2026-11-30 | 2026-12-30 |

### 連結未能確認（3）

建議：先不用處理。連續多次連不上才會升級成「連結失效」。

更新方法：

1. 想立刻確認的話，用瀏覽器打開看看。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 參考・新 |  | [對方擋自動檢查，需人工確認：www.tgos.tw/MDE/VirtualDir_TC/Product/9981ede9-584a-4470-8c5c-dbe57…](https://www.tgos.tw/MDE/VirtualDir_TC/Product/9981ede9-584a-4470-8c5c-dbe579d4ecb4/)<br><sub>HTTP 403。這類回應代表網站拒絕自動程式，不代表網頁不存在；請偶爾用瀏覽器打開確認。<br>出現在：README.md</sub> | 2026-12-11 | — |
| 參考・新 | 桃園市 | [連結本次未能確認：www.zhongli.tycg.gov.tw/cp.aspx?n=6367](https://www.zhongli.tycg.gov.tw/cp.aspx?n=6367)<br><sub>TimeoutError: The read operation timed out。可能只是對方暫時忙碌；連續 3 次才會列為失效。<br>出現在：taoyuan-city/data/eras.json：sources.url</sub> | 2026-12-11 | — |
| 參考・新 | 宜蘭縣 | [對方擋自動檢查，需人工確認：www.moc.gov.tw/en/information_108_75034.html](https://www.moc.gov.tw/en/information_108_75034.html)<br><sub>HTTP 403。這類回應代表網站拒絕自動程式，不代表網頁不存在；請偶爾用瀏覽器打開確認。<br>出現在：yilan-county/data/eras.json：sources.url</sub> | 2026-12-11 | — |


## 新聞線索（93）

近期新聞標題是否提到網站收錄的文資，或出現新的指定、登錄。只是線索，要看過內容才能判斷。

### 可能有新的指定或登錄（1）

建議：記下來即可。官方開放資料更新後，「官方新增，網站未收錄」會自動出現，那時再新增。

更新方法：

1. 想搶先新增的話，流程同「官方新增，網站未收錄」。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 參考 |  | [可能有新的指定或登錄：總統賴清德贈匾彰化南瑤宮 盼升格國定古蹟延續百年香火](https://news.google.com/rss/articles/CBMiV0FVX3lxTFBGUkZ2ZTU3b2M2ZEdteVVuTWl5a25nd1dyYnJDS1dQSy01UWV6M3JxVF9PdDVzWnJCOW5UNlhzRU11LU9WQmRiTFpsTnlfQzZvQXIwQkR5dw?oc=5)<br><sub>觀傳媒・2026-11-19（關鍵字：升格國定古蹟）<br>官方開放資料通常晚幾週才更新；若確定是新指定／登錄，可先記下，等開放資料出現後一併新增。</sub> | 2026-11-22 | — |

### 新聞提到網站收錄的文資（92）

建議：看新聞內容。火災、倒塌、拆除、修復完工、重新開放、升格都值得更新介紹或開放資訊；一般活動報導可略過。

更新方法：

1. 需要更新：修改該縣市 data/sites-content.json 的 intro、openNote 或 funFact；改到對話要重跑 gen_audio.py。
2. 在主網站執行 python3 tools/build_data.py（重新產生各縣市 js/data.js），再執行 python3 tools/build_search.py（全站搜尋索引）。
3. 不需要更新：不用做任何事，這則線索 45 天後自動消失。

| 優先度 | 縣市 | 內容 | 首次發現 | 期限 |
|---|---|---|---|---|
| 參考 | 彰化縣 | [新聞提到「彰化中興莊」：彰化中興莊12月6日盛大開幕！金曲歌王殷正洋獻唱 眷村文化重現新生](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9Wc2VJN1UxbEtGRU05Sm5ZVUlFcWN5MTZTVktwc3B1SmM5bUViM2NPV09LMm91SUc4QVJ5Mk9QVmQwS2pjR0RBYjgyRkFJZXNQQ3c?oc=5)<br><sub>蕃新聞・2026-12-04（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考・新 | 彰化縣 | [新聞提到「彰化中興莊」：彰化中興莊12月6日盛大開幕！金曲歌王殷正洋獻唱眷村文化重現新生- 生活新聞](https://news.google.com/rss/articles/CBMiiwFBVV95cUxPR0JlZHFhUjJXUVNoQnlvXzZrV0kxQlBkbWdyZFBTcDlLU3RPZTl3Z1kwS19lM0Z3TnNYTHNPVlExQ2Jtc1Y3Wk5mbHBlREtrWWN1cFNETkptUEpyNERqdXJVMlJjSGJfMlF6QmZfdTkzSGVjdkxUaUdsYjFWNWplajlXTGxRVzRHSVRZ?oc=5)<br><sub>PChome Online 新聞・2026-12-04（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考・新 | 彰化縣 | [新聞提到「彰化新港十八庄送大爐」：「彰化新港十八庄送大爐」 登錄民俗類無形文化資產](https://news.google.com/rss/articles/CBMiVEFVX3lxTE1zLUMybXFDcEFyY1lnVFJsSkp6U3lyUDJUeGhNSzBqVlhnbi1OdHJScEItYk5ZX3pCT0FqaGpsOHZzTzV1QklSWUFsTjJrMmFjWHV0ag?oc=5)<br><sub>臺灣導報・2026-12-07（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 彰化縣 | [新聞提到「彰化新港十八庄送大爐」：傳承百年無形文化資產！彰化新港十八庄送大爐](https://news.google.com/rss/articles/CBMiuAJBVV95cUxOSXdXdzBRSURSeTVjYXFiNzhCVjBNLVdELVNHbFN6a3QtaGNFYl9wQTlCLTZCMWNLckdSZ3lLcDBNVlptY3YxTFpGaVRfbjZoX2hZRklTVk5JM1ZHXzVEMWkyd3JXb0U5Z3djM2JQbzhxNXNmb0dtZHlHbmRLQjh5Z1lISEZ4Y3NqcGItdEFBeFNmeUlsazVJN0dlb3poQVI5WTVrRUY4eHZsQ1dnZ1RINElXeHdlUVNYZlRJbGU4a3dSQ28tMUVSb3NuT1U5am9va1MwMkRUeUFJZXB3SnV3Qks3Mm1UTmJRQnZoUEFtLWx0Zm40Y1hQd184anFvUWtPVjV4VW4ydjVGaHhGTnZmOFBoc3dzSHRYMlVZWG5pV1ZEbmJFSTd6SlJoZkVvUmdyblFyNDFBcVc?oc=5)<br><sub>LIFE 生活網・2026-12-06（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 彰化縣 | [新聞提到「彰化新港十八庄送大爐」：彰化新港十八庄送大爐 傳承百年無形文化資產](https://news.google.com/rss/articles/CBMiuAJBVV95cUxPdjAtc3NYZ0N1MTUzMTlMX2tkX0lPQUQ1eFJQV3Zzb1dZZG1sUmZUYll2TzItLURMb25QTFN5Y19tNXhjN2dKblM1YmF5X0V2SkF4RWxsb0hDZzJSZUR4bEJFd0RNYXZsRENqYWNhN2FqY1V3ZlBSQ0I1WmVNUjlIMGQtc2tHZkR5NHRrc1BpSjQwZDR1WDRLNWMtc3U3TVYxTDJEbE1zMjJpVFRvT3Y0OXBUeE1EQWFRdlNNTVVBNWlkWjlVdi1XWDVpeWR6aHNIWEZ1eHFvMU5VU1E1aFQwTzB1SEh1enZWX0ctUkF2VF83c0tFa1VFM19tdmh1b3l1YnNLWE5TMWxqeTdCcWEtdWVlQkd6Y240TmxBRHh3bWsyODFzVUZ4aGNyLV9nblpfQ0U4X1dJWVE?oc=5)<br><sub>LIFE 生活網・2026-12-06（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考・新 | 彰化縣 | [新聞提到「彰化新港十八庄送大爐」：影／彰化新港十八庄送大爐 傳承百年無形文化資產](https://news.google.com/rss/articles/CBMiUkFVX3lxTE1tMGg2RGdOX2YyM1JLR1FjVTNXakdJcTdWNU5zSE1sbjZaNEJtZ3hRS3NLVU5xUzNhNVhoZUNKQlBFM3NBRkhKczhxaGVjOFZFdkE?oc=5)<br><sub>蕃新聞・2026-12-06（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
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
| 參考 | 彰化縣 | [新聞提到「鹿港街長宿舍」：鹿港街長宿舍修復開館 日式木造老建築重現風華](https://news.google.com/rss/articles/CBMiV0FVX3lxTE1QcVpFM2NQU1FTdlFwNjdQN2QxbjdGcDRXYnM2LTRwU1BrNWJIMWEySHlzY2Jja2I0WVZOSGNvZldYM2ZONGpaVElSS1NmOEZsOUxTTThTQQ?oc=5)<br><sub>觀傳媒・2026-11-14（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 彰化縣 | [新聞提到「鹿港長源醫院」：討論牆 ｜ 鹿港長源醫院獲得指定為古蹟及登錄歷史建築](https://news.google.com/rss/articles/CBMieEFVX3lxTE56T1Z2YWJXYzlWZ2p2bFZFeW5wVGNmckt6UFFSdjZzV0NFbjdHNkMweGd6ck9ZVEdZUURrcWVJcmR3WXpyeDhVRkFGR3FSRTd1eDl6VlB1NjFaLWwyNXVPRVZEVE1yUUtWVkRnR3huREUyR2R0UTlOZA?oc=5)<br><sub>LINE TODAY・2026-11-28（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 嘉義市 | [新聞提到「舊嘉義市公所」：【建築】舊嘉義市公所——從歷史見證 到現代藝文空間的重生 ｜2026](https://news.google.com/rss/articles/CBMi1AJBVV95cUxObGlzc3FOODZxMlhqQVR5bUpZNTcxSkl6RmhsMUxPUkY4Y1Z6d0F6WlZxSXJyWHJncWQ2VlV2OTJ1QVhRUFVBeVRJWHo2SHJhUG5iWmVFLUx0OHptRm43Q284NEd2dGFfR0N2YURSZ04yVkloYlc5RERGbXp1NmtDRUdaeE5TT19sWVJxdUhlR2hjaExvaVZtYjNaZHpmc1A0Z3ZmT2pTdlk3d2ZuN2hDeWpUaUNJcHVhM01KdFY3WnllbGU2TW5PdmVlZks2UFYtTV9tdTl0R2pkUTMtNF95VjFnbFMwQ3NmMWp5WndpZzNUbXZRTVp1M3FEajhvUjBFVEp0MFJ4a1FHNXpCQXN1Uzc2WnI0bUpsYm05eF8weGVNT3dudmhUa3ZvZU02LVBfdTJESTFhRjIwT2R6eUU5ekRpMVB6VGdBZHF3ZXdMQnVMUnpl?oc=5)<br><sub>The Culturist・2026-11-13（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 嘉義市 | [新聞提到「舊嘉義市公所」：舊嘉義市公所完成修復 名稱掀論戰](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5EOUFyVjgxbElTc3MtN3Znd1pjTnFXelRJWjhBa3FYX3FGOXg5MHNLek5fYk9BeG5KSi1WbVJMYjh2a181MG9QbFFFenJFRndGWWl6WVZwRTQ1V03SAWBBVV95cUxOYnVSVkZEam4yWlRVZ3J0a01vbDBPTU8ydnJ6eExyWTBVUGp5ZTFUczNkV2ZSd0h1X2J5TjRrVEVGQmtIYVp3Z3lDS3BxSHI4endjUEM3UFk1dVZzeFJJT1o?oc=5)<br><sub>自由時報・2026-10-30（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考・新 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：北港溪復興鐵橋風華再現！百年歷史建築修復點燈](https://news.google.com/rss/articles/CBMiZEFVX3lxTFBTaHY3dERPT0dKTTRTQzdUTTFFdWV1ZzYtdUtjQjJkV0NlaTBJaGNOQUpKNTVWQTJ0UG8xTXM0OWJiSVRPdkkzcjZyTi11RS1fMXBjXzd2dWNXd1hwd0dYelRaaHXSAWpBVV95cUxOZFdfMlByMFRXUEU1RTlKWFN0cndEUWhKOV8ySXRHTGkwcjZSaWJXR3JPV3l6NTBSa0ZFdW1nRG5rbDNzZnQ3em9oRDBnVGsxTWhLS1JTZHdjVmhicWpzb3IxeVFWMnd4Zkdn?oc=5)<br><sub>自由時報・2026-11-11（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：斥資2.7億元修復 橫跨雲嘉百年復興鐵橋啟用](https://news.google.com/rss/articles/CBMixgJBVV95cUxOVDhCTFh4eWdPYkdRZXNQcF9qZGlKSjNUWVZldzRaeGRPZHZqMXM3Rl9MamZSdGV4ZEUzVHdNSEpsY2dlYVJRVlZTOW1mMUx6MEVmZ0RlSnloblk4X2t2TTg5OUVxeTF5dzVWOGdVNXdmeVBBYlJGb0JQMi1XbDBjYUlTWHo1SmRfUFczUnE3MjZSZDM2b29BdmpubEozSlI0UzlGSi1ZMFdoN1pWQ0x1dWd0a055bDZDdWxxcndybXRXU0tYR05lTVlsS3JQeFdmZXBIVGNjejhtZ29RSVZJOThIeFdzRU9ySDRhTjQ5NFVzWFhIQ3JlWkVFWnpnWHJ3Z19oa2loTlNCVm9pcld0dVdSVnN6M0NJeU9sTW5NaExiODN1TFFFZk5wcmozOFpwLThsSkR1cWRubmstYktzMGM1MGtfdw?oc=5)<br><sub>新唐人亞太電視台・2026-11-13（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：橫跨雲嘉 百年歷史建築「復興鐵橋」完工啟用](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5NaS0tYk9yaFFZYWdFY0F6bGY2YV9mVTFhUTBYRklLVkJ5a3F1cE5QVHpBaDRFSkVPSmlxMnV0WDRuelNOcENqZE5fbGJ5ZWtDRnc?oc=5)<br><sub>蕃新聞・2026-11-12（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：橫跨雲嘉歷史建築復興鐵橋啟用耗資2億餘元修復｜ 地方](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5hTFNkTWliOWJwbExfc2VsTnJOWWFheE5yUGlQZTRfTjhoNDQtM1hmUTRZcnhSNnp0b3d4NlZQQmluTk13aXo1MU1HSjktM1R3eVhPNHFBVllzQTdFV3pr?oc=5)<br><sub>中央社 CNA・2026-11-11（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：百年復興鐵橋修復啟用！678公尺鐵道景觀步道串聯雲嘉觀光](https://news.google.com/rss/articles/CBMiV0FVX3lxTE1zQldLYW5xdFlyd2dRX1FtUzdnN0Q3Mmc1XzU0bjU5c2t2WUxGdnFvWHBHcEh2dG9QY2VpTWF1OHBJZXhIVjc2eGdLdDg4eVRSck13eWN6TQ?oc=5)<br><sub>焦點時報・2026-11-12（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：百年復興鐵橋修復啟用！678公尺鐵道景觀步道串聯雲嘉觀光- 社會新聞](https://news.google.com/rss/articles/CBMijAFBVV95cUxPNUhidVJBdExqZmhhdlRyZ0dZbUNFRk5GaVVyWTNabVBqaFVWSUNmamdFZGhMcDF0YjBRNlhoU3dYN0FVTk1qVlp1d2tUSFhRczJnejFsNmo1cDZHb2lYX0YtandwZFFXTUNtSlF5NXZQWGtlVTMzbEJZanJUZjNtSlFLcDIxQjV1SU1qTQ?oc=5)<br><sub>PChome Online 新聞・2026-11-12（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 嘉義縣 | [新聞提到「新港台糖復興鐵橋(原臺糖嘉北線五分仔鐵道暨北港溪鐵橋)」：百年復興鐵橋修復完工啟用 斥資2.27億元串聯北港新港](https://news.google.com/rss/articles/CBMi4gJBVV95cUxPTU9qZjNjcTJJdEVZLTMteFJMQ3VUYWlRUU5EMUszTVRFdEVTLTh4enAyd0VZZ0pzZHZVbEtvMVNnOFllNjFQM2tXcGpJeDFnS3VZYVZKUzRIS0RoVVFnYmZhOUU4OEgyZExETmI2ZUtxVkNDSzBmejV4U2dXUTB4ckZVaXZIVnY3SVFBYmpFTV9xdE5kSlFDYUZTdVJyQzB1R1hUd3czcXpsYjFpOFJxWUFaQk9uTm44a0F0NXVHZS1wLUFlTUM5eEw0X1o5bjhPdEs3VXBqSkFybmNqMjlSU2V3RHZ0LS1PNnpweDR6TGlKUE9IdmVvMHl3WjRiWGtzeFl4WFNKbmNSZThtVWx3LTVSUzZPcWhJNWR5NEFEcGxnQVBsUWRldHBxNUhBSW04NFQwc0xYVGpHaHY0NktqbkgtcUJRN2dJSGJ6OWNzZW9zXzNDay1YeU94dm9JQ1EtNHc?oc=5)<br><sub>報新聞 Mega News・2026-11-12（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 花蓮縣 | [新聞提到「台糖公司花蓮糖廠(舊名:鹽水港製糖株式會社花蓮港製糖所大和工場)」：花蓮糖廠串聯美食 甜進心坎 ｜ 青年日報](https://news.google.com/rss/articles/CBMiVkFVX3lxTE5TZ3RjVTM4WFlBbV9kSEF2Y2FlMFhlbUNCWTVsSXNwLUlUYzRQMjItSHVHWkp2M2hkSWhQbnFjb041eExFUjNXTDczMTU1Zk04cS1uZ0Jn?oc=5)<br><sub>LINE TODAY・2026-11-26（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 金門縣 | [新聞提到「永昌堂暨浯陽小學校」：百年古蹟永昌堂暨浯陽小學校修復上梁 融合中西建築特色再現僑鄉歷史風華](https://news.google.com/rss/articles/CBMif0FVX3lxTE5Lc2Ixb1pwX3hXdGNUTVFXZ3lTc0RoYnlOQkV0R0pZOXJnSVc0U2MtNUh0QnpHeFBMdUcwQkhpT0h0cEJ4Mm01U0ppZ1VpWnBJLWxMQ0c0bEszU0R0TEdFT3FKR3N2NHZVb2tEWmdOc3J4VGwyaTJCNG1YSDF5R0U?oc=5)<br><sub>金門GO資訊網・2026-11-10（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 金門縣 | [新聞提到「永昌堂暨浯陽小學校」：陽翟 永昌堂暨浯陽小學校修復工程舉行上梁儀式 老建築新生帶動聚落發展 陳福海期許風華再現](https://news.google.com/rss/articles/CBMiWkFVX3lxTFBLcmRFbVV4aUMtTDRyNmNaUjg5cHI3QWpWS3NQNkw5U1IwQjBvbGlTV2hLZDNWREtCY1lnaGtqSG9PSkc4WnQtTHdod3VLd0E0QXZSVEY3RmF1QQ?oc=5)<br><sub>金門日報・2026-11-10（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 連江縣 | [新聞提到「馬祖老酒文化」：馬祖老酒文化躍上紙本！《島嶼釀：馬祖老酒的記憶之路》11月14日新書發表](https://news.google.com/rss/articles/CBMiR0FVX3lxTE5oTU5COFJCZDNHLU1BUTdhTWZNZFNHaXdZb25Dd1JKSy0tYWpBSnlCTTl0cG1QdVpSNjFtOXhjM3Zac3Vkd3lj?oc=5)<br><sub>台灣新聞雲・2026-11-13（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 苗栗縣 | [新聞提到「南庄田美永和宮」：守護客家百年信仰資產 南庄田美永和宮修復工程啟動](https://news.google.com/rss/articles/CBMiVkFVX3lxTE5lU2NPWlJlZFlGMkE1T2c0TzdRaC1qeGVUZ1FoUm5aTEh3MG1iaVUxZERZSkNOU0MzLUExV09tMEhiZzFKQXpsWHpUNEt5QWJZbEFHOTV3?oc=5)<br><sub>中央社 CNA・2026-11-14（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 苗栗縣 | [新聞提到「南庄田美永和宮」：歷經10年溝通 南庄田美永和宮整修終於啟動](https://news.google.com/rss/articles/CBMiZkFVX3lxTFA4Yng3aVlyVDV1RUFRT19jQW05WlkwQnhCLUpSREx1NHdRTEhKb2YzaHlEd3pJY0ZKRl9VSWtyZ1ZtWWliczBTdXdVeTVXSlJ3Y19hWFQxcjNuZlhkVklORi0zcE5tQQ?oc=5)<br><sub>客家電視台・2026-11-14（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 苗栗縣 | [新聞提到「南庄田美永和宮」：百年歷史建築南庄田美永和宮開工修復 總經費5550萬盼重現風華](https://news.google.com/rss/articles/CBMiZEFVX3lxTE9PSndfREk4NlVReWdpVUtTSDU0dDVoZkQ4RWVVSDR3dzJfS01wUUgya3dmdkdCdV90OXZ1a0FoS09CZTE1QUM4dWhWNmE5bktWVGVGSkNVRW1ISzQ5dnM1dm1ZT1_SAWpBVV95cUxObm81ZE41XzN1ZWw3QWctaS13QmJyZE1mUEwyUGxMUERvcjFZVGJwaDJOSEZsYkNEdTg4bWZDSGgxZXBGUmd3NC1wOTMyUzRYaUNudTNvRGdtY1ZZRjZzQXBPWEpIUm5MUXRB?oc=5)<br><sub>自由時報・2026-11-13（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 苗栗縣 | [新聞提到「南庄田美永和宮」：邱俐俐為南庄田美永和宮修復工程祈福 預計117年3月竣工](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5jakNpRTBkNWw4S05XVlBsR011aHJTSjNoajFnQnhqeFdWdENzMmhnbHJEY08zYUs2UVRzUEdrLUdUM2gtbmlPSTZnTjk5QUlBc3c?oc=5)<br><sub>蕃新聞・2026-11-14（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 苗栗縣 | [新聞提到「通霄神社」：秒到日本！通霄神社列古蹟保留石燈龍.拜殿格局- 地方](https://news.google.com/rss/articles/CBMibkFVX3lxTE8xZ3duYWFfQ2xfdmJfcnNERVotNzhkY1AwXzBoVk9EMmkwMUlLaE92MENtQkpmWUpIbHBzeXdxZmFiRXhMLTVzZlhZS1hmV1ljOFpEOS1HUzNCZG5CN3J3NzlUWFYyUmtIV3Bldl9B?oc=5)<br><sub>華視新聞網・2026-11-18（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 苗栗縣 | [新聞提到「造橋車站暨附屬宿舍」：全面優化造橋車站周邊景觀 百年日式歷史建築群環境改造工程今動土](https://news.google.com/rss/articles/CBMiUEFVX3lxTE12WFlpUzdGUjU0TWJtNjBiUlk1c1dtbTJYc0xiNXl3NWtUdG1yU19Qd3lVUFBVT1lVTDZKMzVXTlIwN1dyS1l0a3h1alhsZ2dC0gFWQVVfeXFMT2tISXM1dTN0ZkpDTlBsRTc4UnBFSk5rRnI2eHhtc2FKTW1tdmcycmduNkc1MmZZeHU1TEJBOUpWZmVpQ0pKRXRQLTgzbkVtTWlmY1p1UWc?oc=5)<br><sub>UDN・2026-11-18（關鍵字：歷史建築 火警）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 苗栗縣 | [新聞提到「造橋車站暨附屬宿舍」：百年造橋車站周邊大改造 拆老舊宿舍闢157坪廣場](https://news.google.com/rss/articles/CBMibkFVX3lxTE5QYWJCTzdYci1KLURfZ3RLY0VrQWQ3XzFFNWhPM3o3b21SOGIxamtsUDd4R0hYbUJjSUFlT09lRmoxRnh5SGRVYWhjY1czaVQyOWhveGtaSmtFQlNjd0E3MzV2ejFTcFcwWUQwcGJB?oc=5)<br><sub>中時新聞網・2026-11-17（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考 | 苗栗縣 | [新聞提到「造橋車站暨附屬宿舍」：百年造橋車站迎新貌！串聯百年日式歷史建築群 打造157坪集會廣場](https://news.google.com/rss/articles/CBMiZEFVX3lxTE8za3Z0RFRHbDl4cjEtN1pXRk5aZXRsVlE4RXViWEpnQ1BFd1hNRXJTTHZhbWY4QklDbXk5MEs5Y2lnaURLUEZaNHlGQzBmMmdlOGdzM0lWY1BvZ3RFaFByX0owV27SAWpBVV95cUxQVkxRVXFRVmt4UzZJNjR2ZzVzejEtR3dnY2NHR1RfLWh1RlRLSWZKdHdPX3l6WFluX2ZiNHhWOU1BSmFmNnFjU2FweUYwd2N6YU9FV2tJTTd3SFZPQXNmc0xaT1djVTNYTW1R?oc=5)<br><sub>自由時報・2026-11-18（關鍵字：歷史建築 火警）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考・新 | 苗栗縣 | [新聞提到「魚藤坪斷橋」：空拍看台灣／兩度見證大地震「龍騰斷橋」百年紅磚橋成三義知名地景｜ 生活](https://news.google.com/rss/articles/CBMiSkFVX3lxTE5hcDU5S2M2aXQzWGZBNE0wVTZDNUk5WndNbzFLZ2tWbVNKSFR6NWVTNkN4NlNvZ0hWeW9tOHFWR3J5NFJGZ0R6ZFZ3?oc=5)<br><sub>聯合影音・2026-12-08（關鍵字：指定古蹟 公告）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 南投縣 | [新聞提到「草鞋墩雅舍」：歷史建物草鞋墩雅舍修復再利用工程 啟動](https://news.google.com/rss/articles/CBMirAJBVV95cUxNdlNmZ3lqbWpKT1h3X1duUUR1Sm51eGMwVldhOHVSUnZWOU1HOG5lRWhQNDhaa0JLSkh1Tm1GWWV0bV9kUlFLMXdWYmJrdDJOcFh6Y20zLUVtWkZYekt3X1lBN25ZVTd1ZEdJZ0kyT3RJbXFlV3NGTGV3bk9vb201Qk1MLVpvVkNzZmEwNzhWWkpRUTZKdHNuX2hoMG43SzlsOF9Jd2lMeXd2SGRsSjk1N2RDbU9xZXVQd3pRa0ZoOHZzOTA1S3VyOVMyZ0ROT1pvdFRKbXFyX1U2TW82UndNMWJiT3RlOVFwRTBSR0l0MEhoT05xektNNE1pLWdtTVJrVllVYXJFUGVXTGZYRjVYTW5pbTBMU3FPU25XUDdUMExhUkJTX1hndnltV0s?oc=5)<br><sub>Yahoo新聞・2026-11-24（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考・新 | 南投縣 | [新聞提到「草鞋墩雅舍」：草鞋墩雅舍修復工程啟動 重現草屯木造官舍風華](https://news.google.com/rss/articles/CBMiUkFVX3lxTE1pMTVvamhVRl9xbi00VW1zemc0dENMYTNDQU5DRDdoNlJXZ1BGWmhueHNMdmRjTjJka3ktaWVqY3ZZalg0UUtvSEJZaDZOZkY0Zmc?oc=5)<br><sub>蕃新聞・2026-11-24（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 南投縣 | [新聞提到「草鞋墩雅舍」：草鞋墩雅舍修復工程啟動 重現草屯木造官舍風華 ｜ 台灣好新聞](https://news.google.com/rss/articles/CBMiVkFVX3lxTE4zNVUxVWdaNmpkUG01LXJnYldJZEFLSl9BU1ZqUE8zaDRQb2E4SG9JM2ltX19Pdk9oWTJPY183ZldHNzVoNU04aUlwUnJjLUp0Qlo0VFNB?oc=5)<br><sub>LINE TODAY・2026-11-24（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 南投縣 | [新聞提到「草鞋墩雅舍」：見證80年林業史　草屯日式木造「草鞋墩雅舍」啟動修復](https://news.google.com/rss/articles/CBMiXkFVX3lxTFB1aGFWVm5xZmltMmRaVUtncGNnQ0JuTWlIS3VuampIZ0liWk1lWWJycXZOOWZLd0NsUnExTkNyM1VwUXR1UXhtbU5qYUh3eU1XZVRBWnllQjFob3N1VHfSAUtBVV95cUxQM05JN0t5LUVGVUcxWWJJUlEzQzZyWUpKeDl6VmRRV2R1STZnUktXZURhUWRkV2J3SmlUNkJ3RVJyb3U0cU5QWWJCMTQ?oc=5)<br><sub>ETtoday新聞雲・2026-11-26（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考・新 | 南投縣 | [新聞提到「草鞋墩雅舍」：重現草屯木造官舍風華 啟動歷史建物草鞋墩雅舍修復再利用工程](https://news.google.com/rss/articles/CBMiQkFVX3lxTE1jc0d2RHdGekFjTmZTQnBlbHFZd21ibkxRakd4Sjc2SnFGbHZrN05tWE5nMnJ4MjZ3T0RCRVhtbHJWUQ?oc=5)<br><sub>墨新聞-MORE News・2026-11-25（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 南投縣 | [新聞提到「草鞋墩雅舍」：黑瓦、雨淋板復舊！ 日式建築「草鞋墩雅舍」修復啟動](https://news.google.com/rss/articles/CBMiZEFVX3lxTE9YUDVKRUFzcnhFR0JLXzQ5NzN4eEhvWmxzbUVBVWtLRWtTdHh4N3ZhTnI2cFJLeGk4cHJBbHliTFM2eS03S2lfNUU3ZW1xTVB2Xy1pbHZQaXZEdHI5cWczWlZ4MEPSAWpBVV95cUxNWDB3UnJlRDJpdjlnamFyZlRrd2ItQ2hlUTE2M2FvamFYRC1ZeFBHczhuN3ZQcFdVbDVsODVyTWlrVV9hd2NkbVBLWUNDaWVjVHZtTzZQcEc1RTJfTU5LVk1mcXZLdlU2Qnln?oc=5)<br><sub>自由時報・2026-11-24（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 新北市 | [新聞提到「林口迓老祖」：林口迓老祖10月31日遶境！顯應祖師會媽祖 11月1日過火祈平安](https://news.google.com/rss/articles/CBMizwJBVV95cUxPeGZ6VXB6OTB1dlZicHUtZGdGOWhpMnQwMmJqYTVRSzdOTUswSTZoemEtMnJoMC00RFRqYWFlZGFHdkdGN2hLYXQ4SzVKTENrLW9PTjlXUk5GVm5hc1U0aTdycDBtSEtLWWZTUno1bmdNdjl2elI3dlpsMWY5RU1Ldzk1YmpTSDBDaS0zNlFNbGEyM1BLcEhLeGNOU2RtWEMtSUlTV0FlU29tZWlDYkd5MnREeVBTTVczTFdlRnlGSWtRQWo3dS1jRUFDY3VDaUREcm1PemdEdnJLUVBtOGVMdGcxYlJ4Y1lfam8wZ1BQZ3lDeUsxWDd3RDczeXk5WkRJMXY3X0FzcVJRajRoUGJWU2NfQlRUSklDWnZlX3BrajBlTGt1OHBDMktBSjR6TEFUWXRlVEE0TktNamx6Y2pGOVpYNi1HYTdrczBwZmFnbw?oc=5)<br><sub>LIFE 生活網・2026-10-29（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 新北市 | [新聞提到「淡水福佑宮」：淡水福佑宮250年古蹟重修圓滿 侯友宜、李四川親點起馬炮恭迎媽祖上轎](https://news.google.com/rss/articles/CBMiUEFVX3lxTE5NZjY3bUlHbFc2bXZnVWZzZ3BYRkpwV2d6SFRWYU52cFk3Rml6akkyYktxdFBxb3RhTkVCM1dLMHF6SkFBVWxuVE1oY0kxNksw0gFWQVVfeXFMTmQ2SEtYWWdrYzROZ2thZU5SWV9CQUVCeTVTVEl5Zmt0N3pnbnk2b1kyV1VhLXd2N2swLUNvRXhOaXNCMkZfOVpBcFFQTVNDOUNRZTkxamc?oc=5)<br><sub>UDN・2026-12-06（關鍵字：古蹟 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 新北市 | [新聞提到「淡水福佑宮」：淡水福佑宮3年修復完工 全台20多間媽祖廟齊聚會香](https://news.google.com/rss/articles/CBMi3wJBVV95cUxOekV2bU1xVmhEWVRaaW1ybm5ldkpTVVRaWFQ4T1dJWjRLTG1xTE5xUmV1T0dYQkllZlIwVE53ZURCa1hTeXEtMkM4RzhXME8zLTFDNkhRRGNnbXNGNnZmTHFuMDdnSzNMQV9aY0dSSS1tTW9Dc05hX3NUVDNpVy0wVzBySk44QzlEUFdmZ2FIZVNSem9MblpMN0pGRGFFdENEb0xGcHA0bml5VXk5TV9PQ0dBaF8tVHo2aV9fa3YxNlAyNjM3R2txZFpNb0ZkYzlrSTVaRm91SXZiRUNqSUk3cW82T3VjakNLWHlQRmxlTUJ1eGN3MUt6MnNKV3Q5UllKV19Xd1RFeUFDX2NBY1gzU1FjNWM5SWFGLUxuQXRYS3pqSWRTNlNybG9oaHNKSGtvN1hTcHpYTk5tSHUxaUVHblM2bmIzMl9kUzg4MVFTVnc2cm5NRkVoTDJ6ZGxwaTQ?oc=5)<br><sub>報新聞 Mega News・2026-12-06（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 新北市 | [新聞提到「淡水福佑宮」：淡水福佑宮舉辦巡香遶境活動 侯友宜贈匾祈求平安](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9UTlhXX1dPSHIxMm1vc3BjTUlONzlSdmMxTzRIclVxcHdycEx4VGVuSUlScHU5cjNTbmJUVFZYM2VFZFp3VXlqX2pGNzdRSlFzYlE?oc=5)<br><sub>蕃新聞・2026-12-06（關鍵字：古蹟 火災）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考・新 | 新北市 | [新聞提到「瑞芳瑞三鑛業（本體為整煤廠、運煤橋、整煤廠辦公室暨倉庫、廢水處理廠）」：猴硐瑞三鑛業整煤廠二期修復工程 榮獲金優質獎雙項肯定](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9PMGZ6UnNqSm51Yk5lMWNVMkVteUpDR0tMd3ZveTZrYzRheTlqQ3FpdTREcklNZmdIN1EtSVlERkxWMXRZZkhFRVgybTZpeEt5TkE?oc=5)<br><sub>蕃新聞・2026-12-05（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考・新 | 屏東縣 | [新聞提到「盤花與花包」：傳承85年！屏東內埔福善堂「盤花與花包」登錄無形文化資產](https://news.google.com/rss/articles/CBMidEFVX3lxTE1CTEJ5M2otSTkwYm9jX0YyQlN0MjVYWGJ4c3RfbmZ4NVhqS2lCS1pLRm52R21qbm5KdGxVeUJHbDU5Z1JkeUMyRjRUOTZ4WEFGOVpjOFk2NmFiM3ZKamFWQnppWGRUcXFUWDFkVV93OGwxMl8y?oc=5)<br><sub>彪網媒・2026-12-08（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 屏東縣 | [新聞提到「盤花與花包」：內埔盤花與花包列無形文化資產](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5GYmc5cVVfcGJhQ1E1X3dONkZ3NGRSdnlaeWdHSnZtV2ttVmVkNUtsTzdkR0Y2RWg0YzVmRTFFaVlNLWtNcDk1OWNsUzMxS3ViQ0E?oc=5)<br><sub>中華新聞雲／中華日報・2026-12-06（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考・新 | 屏東縣 | [新聞提到「盤花與花包」：內埔福善堂「盤花與花包」 登錄無形文化資產](https://news.google.com/rss/articles/CBMiZkFVX3lxTE0tSGVTUHFybkNfQWlIMFNQaXJORW1CclRNZDdzZXl1YlF1UDFOckNzY2k5TjR0XzJuYTJ1MUxOcnBBZnJwVHhvVGMzdGlZT1M5RGd0bk80UE93dXlxZ0ZIWVNaeHBRQQ?oc=5)<br><sub>客家電視台・2026-12-08（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 屏東縣 | [新聞提到「盤花與花包」：六堆客家盤花與花包 登錄無形文化資產](https://news.google.com/rss/articles/CBMickFVX3lxTE1zZ3gyNjFodlVDVU45M29iMDlwNkZrN0dROVkteFlQT3JCQVNwRGczQ1lQVklOZzhLemdlTHU3RnZ2dmRINUlPVDBiTkMwRy1KVDBTV1A2RURKdnpBZDZ0OWlZR0lNdEUyV1VTYVNHbUVPZw?oc=5)<br><sub>國語日報社・2026-12-06（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 屏東縣 | [新聞提到「盤花與花包」：屏縣府攜手無形文化資產「盤花與花包」保存團體福善堂 走進校園傳藝](https://news.google.com/rss/articles/CBMiYEFVX3lxTFB6YVhGa3E1YjRXQ3g3YXZFSlAzNHNsUjhhWjN1MTRJR2JDeS1xZ0dsOEF1RHpFNVpMc0Z0ODE2dmNwRzF2RWFTUlRVTk94WGtVVzdZSGluaFZlNVU1eWZredIBZkFVX3lxTFA2THFyU0txVkt5MjR0eFpkZDJxQ2ExNmRMMmV2bGxlVmE3SG9LMXd0cHVXR2RlVWs4anFMWHNHd1prajRWSVBLNmZ5TzNIODV0bmhHRFJBVGJNSGVzZmw0WTQ0Snlqdw?oc=5)<br><sub>自由藝文網・2026-12-06（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 臺中市 | [新聞提到「翁子公學校校舍暨宿舍」：翁子公學校修復落成：老校舍續教學，日式宿舍規劃客語館](https://news.google.com/rss/articles/CBMiYkFVX3lxTE1ua0Q2UE12dGROQjlSekk1QTNIcnR6b2NFejFtZHh4OGxGeU00OUtwV085dXpTZldtWGxCUlVISE41VzRRZy1QcTdxeXU2UTdsY1M2LVI3UkpwSVowVVBZblpB?oc=5)<br><sub>moonvoke.com・2026-11-21（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 臺中市 | [新聞提到「翁子公學校校舍暨宿舍」：翁子公學校修復落成：老校舍續教學，日式宿舍規劃客語館｜喚月部落格](https://news.google.com/rss/articles/CBMiYkFVX3lxTE1ua0Q2UE12dGROQjlSekk1QTNIcnR6b2NFejFtZHh4OGxGeU00OUtwV085dXpTZldtWGxCUlVISE41VzRRZy1QcTdxeXU2UTdsY1M2LVI3UkpwSVowVVBZblpB?oc=5)<br><sub>moonvoke.com・2026-11-22（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：台中州廳6年整修斥資6億！盧秀燕市政會議移師百年古蹟 打造文化新地標](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5fU0JIY2J6elJrVmxNbDVEOHU2RUFhTHQyM2pCRFRuOC0wVG5nRG44S2Z6QlAzS1d3b2VIQ0twTjZNZ3NuNW1zSG9PMFB4OFNoRVE?oc=5)<br><sub>蕃新聞・2026-11-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：台中州廳修復亮點曝光！建築師親自導覽 專家齊探百年古蹟新生命](https://news.google.com/rss/articles/CBMiUkFVX3lxTFBLUkpnSkVnOF9OVVNGNEl3N0xTWnR2alBTY2VZR3BkeFlXUERuUTdnUkVzSlNTS2lQMEVnaS1EOURSTWpYTGpONXlaWE0yVzF2TFE?oc=5)<br><sub>蕃新聞・2026-12-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：台中州廳修復完工！盧秀燕市政會議移師百年古蹟：修好了就要活用](https://news.google.com/rss/articles/CBMiZ0FVX3lxTE05OXZ4M0xqRXVjZGM3VHhWWDhhTktVenJzWVNGX2RGY2FjNU1GMkR3NHFnODlrUkFHbXFIM2xkQWdEY25qbHZGWC1ZUl83MGpyNWZtV0h6ZUZzWGFfVDVCOHlDdmh5dXM?oc=5)<br><sub>新華報導・2026-11-03（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：台中州廳修復延續百年綠建築智慧 融合現代永續設計](https://news.google.com/rss/articles/CBMiUkFVX3lxTFBVeXAyOXpoZTdLbng4Z1VCcElIVExTRXhKLVVLNGVBSVVyM2VNYm1vZzI5TDJmcmpqdzdfbUpmdERIYTNPQVFuNTZrUFJYT2JmYXc?oc=5)<br><sub>蕃新聞・2026-11-12（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：台中州廳斥資6億修復完工 盧秀燕移師百年古蹟開市政會議](https://news.google.com/rss/articles/CBMiUkFVX3lxTE1FSEgyMUllRXJFcWtucktMaXFhYjNOd1laWTJTVGhuVnI2OThBM2pqSk9JSk50SXhQc0JyNElCYXI3R2djdnFURmFiWnpfdmg2a1E?oc=5)<br><sub>蕃新聞・2026-11-03（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：台中州廳百年古蹟華麗重生！建築師郭俊沛親自導覽揭開老建築修復背後的故事- 生活新聞](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPY3RUaFNneDFLQVh2SjZVanUxTHYwMUhlSWNNWVZTNzFubFRCcF8tS0FtaV84QkxxNFFOSWtlUllzRjhiQ05FcDY3Um54aEpYWTZ0ZUtGblZDX0tzY3NISENNY1VuaDdGM0xQV2trWTZreUtWaXYyT19fTWRCb2FhNmhzNFlsMkRU?oc=5)<br><sub>PChome Online 新聞・2026-12-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考・新 | 臺中市 | [新聞提到「臺中州廳」：從官署到文化園區 台中州廳特展帶你讀懂百年城市變遷](https://news.google.com/rss/articles/CBMiaEFVX3lxTE5vY2pDcnNsUkI1NGVSdWVROXJaWlpUdW5LQmxXSmVpUnIxVEpHbU5RZ0ZDc2JicTNpQ0t6OTdHSUhZWXRZX1ZwUFNQNENoM2VfMGwtb0tITXRfdk5GLXpSVEFCVmtycl81?oc=5)<br><sub>新華報導・2026-11-23（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：從官署到文化園區！「台中州廳的前世今生特展」邀您走進百年城市記憶](https://news.google.com/rss/articles/CBMiTkFVX3lxTFBoMFA0R1NrRkRxeUEzVFpkUTRoanZCWGp4VVRSODhYR29MSG1WSUpaRDQ4UFZ6azhkeWFGaXlocDlpYXBka0RrUmxwSzl6QQ?oc=5)<br><sub>享新聞・2026-11-29（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：從官署到文化園區！「台中州廳的前世今生特展」邀您走進百年城市記憶- 娛樂新聞](https://news.google.com/rss/articles/CBMikAFBVV95cUxOSi1WMU1aU2tVc0pxVEFUSEhsaENtdjloYW1vaG02T1dZTEpCYnltWTdpYnpVZXh4cXNkb0MzWlNUMVJNMWRqcVR2TEgtNWpFbndfUW5vUXc4Um5ISU9IancxUi1FUDJYMGtzR3FyNHJrOFJLUjJzZURKYzlxLXVDNGpNSDM2amQ1WnBTRmZURVQ?oc=5)<br><sub>PChome Online 新聞・2026-11-29（關鍵字：升格國定古蹟）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：百年台中州廳修復啟用盧秀燕：讓古蹟重現風華- 政府消息新聞](https://news.google.com/rss/articles/CBMiigFBVV95cUxOTWtFRFdCZlpEcldvVnI2TC1vV3ZJZXo2aVVZenFyNk9KT05DZmlwT3UxUElzNUthTDhVdUdCQmlWbmNXV25zMEx1anM3N0hJQmJzSEhydWNzanJ3Q3N2a1JGSF9tZ2s5RFRTdlItN1lQZmlUTk5TRjdRT1JodVNEUUZRa2stZ25UMFE?oc=5)<br><sub>PChome Online 新聞・2026-11-03（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：百年建築打造綠色建築智慧空間 台中州廳修復融合現代永續設計](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9mSTdNeE1BY3RKSVhTWjc1UzJQOVFzNkg3MEo1ZnFoMzRFZEx5cUJnbWd6MFJidFRFcnRublprdkNMdHlEblpHaTIzQmU4TkxvdVE?oc=5)<br><sub>蕃新聞・2026-11-12（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：百年建築藏綠色智慧 台中州廳修復融合現代永續設計 ｜ 中廣新聞網](https://news.google.com/rss/articles/CBMiVkFVX3lxTE9aRzBmOXNCV3ViTlhUU2FHdHppal80QW0taDNybU1QbVlHbHQyS2dNSXM2YTR4aVYtYy1kYVowOTRseXZHQlFNX044RlBFTXNuWkp5cnhR?oc=5)<br><sub>LINE TODAY・2026-11-12（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：百年建築藏綠色智慧！ 台中州廳修復融合現代永續設計- 社會新聞](https://news.google.com/rss/articles/CBMijAFBVV95cUxNMkdLUmp1dkpRWENPbUozdDBiQ3dQSl9taEh2VVViYXF4QXFmVjctY1VDcUM1NWc3enNZX2tRVGFyWkF1NEZ3M0pzeXhTSkp3LUpxLW5pdEM1dU95aG5ZRk02N2xlMWR5X0xBVUR3X2JGdm9vZEJtQjRHXzJoR1VCVEMzVTRUaVNlQ2dFSA?oc=5)<br><sub>PChome Online 新聞・2026-11-12（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-23 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：百年建築藏綠色智慧！台中州廳修復融合現代永續設計](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5IcU9kTzN1aVRLUkJPcXI4VnBXS2p5aVItbU9Tc2pUZGhxVDJpZG1UVWdxb2w0cTRpMGxzRkFPUlloSmZQaGNKQnZfZ01vZXRwU2VKVVREVUpYVVhQM0dv?oc=5)<br><sub>臺中市政府全球資訊網・2026-11-27（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：綠建築是現代發明？ 台中州廳早在百年前就做到了](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5yZjZ5MnZWVEEtanpqRzFGMUkxMGx6S1hnT1RpZHBLVGVHbGEwbUl0Q3FicnowVWREandIMUdKWF9TM3B0XzFLTDZzYVptbnNhUnc?oc=5)<br><sub>蕃新聞・2026-11-12（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：臺中州廳修復 融合現代永續設計 ｜ 青年日報](https://news.google.com/rss/articles/CBMiVkFVX3lxTE5adlM3clBMeXpseGNmUlBoTUo1Uml0YzBBVUZ2RWtNTG1KNzNTMExHem0xbWVHeGxJLV9EeURNcDhENHdBTkpxWERuejh6M3pqVFZldmpn?oc=5)<br><sub>LINE TODAY・2026-11-17（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 臺中市 | [新聞提到「臺中州廳」：見證百年古蹟重生！郭俊沛建築師領路導覽台中州廳修復亮點](https://news.google.com/rss/articles/CBMiX0FVX3lxTFA4TDVBMkw3UFFpZWR3QjhCaGxLXzdxZ0d4dWU1V1F6VC1MU3pSWHExejMzeWxFT0VlMkFGQl91SWdLOW1wSGN1VFZpeEoyOU1vaFlINE9sU2hCZVlfc0xv?oc=5)<br><sub>臺中市政府全球資訊網・2026-12-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 臺中市 | [新聞提到「頭汴坑警察官吏派出所」：中市太平兩里新建活動中心啟用 頭汴坑警察官吏派出所風貌重現](https://news.google.com/rss/articles/CBMiUEFVX3lxTE1SU1c0djgxYldNTEg3NGR0NDJyV2hPWGFFVl9WaWljc2pSVG9kSkFiYzA1Z2J1bFFaUHYzNTBIa1B0UjN0WE91aTNFZUh0NjAt0gFWQVVfeXFMTjNwai1FVW4tbUY3U2xQNlRCQ3pkTVRLRXZFWXFyOE9pbWhfREVKa0R0UU5LeTB0MXItd3owNUpOZlJyeHhQb0IwcGdrLW1WMkRmbk16U0E?oc=5)<br><sub>UDN・2026-11-19（關鍵字：歷史建築 修復 啟用）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 臺中市 | [新聞提到「頭汴坑警察官吏派出所」：頭汴坑警察官吏派出所修復完工 再現百年風華](https://news.google.com/rss/articles/CBMiUEFVX3lxTE5jZ2JiZUtKRktfQ0s3Um9Cc0s2cXF2MXFPUF9GZmpWNjUtNWh0OF93TGxadFcxZFZxYjktb3hVZmNlZ1Fuc1hMU25zME8zNGhR?oc=5)<br><sub>台灣生活新聞・2026-11-19（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考・新 | 臺南市 | [新聞提到「原新化街役場」：台南新化街役場古蹟餐坊｜在歷史建築裡享用排餐，順遊新化老街](https://news.google.com/rss/articles/CBMiTkFVX3lxTE9YdDczS2t0WVozaEl6eUN6dDZwekR4UkwyTWpPTW9XSVVta0ZlUWpJeHl1cV9sMnNqOVRXTkl1NHoyT3RINTVhZVpxUThOQQ?oc=5)<br><sub>輕旅行・2026-12-10（關鍵字：古蹟 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 桃園市 | [新聞提到「大溪蘭室」：桃園文化資產保存展豐碩成果 景福宮、大溪蘭室勇奪國家級殊榮 ｜ 桃園電子報](https://news.google.com/rss/articles/CBMiVkFVX3lxTFBHa3BDWDQ5R2ZTeGhaMUZJY1FmZXNNREx1X0NONzFCMjN3NFA5aWJKRWZESDZPTnR0X3FtNDhWZEVLdy1WN2d6QmpPOXdRdVNGSEFMYVR3?oc=5)<br><sub>LINE TODAY・2026-11-25（關鍵字：重要古物 指定）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-03 | — |
| 參考 | 桃園市 | [新聞提到「桃園景福宮」：桃園市副市長蘇俊賓主持會議 桃園景福宮、大溪蘭室獲國家文化資產保存獎](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9xcjNyZFlqZVdhX1hsMG9rd3l5WGN1VE84VENWdDlYWFY2b3Y4RGRBdmVhZzk0TDQ2NlBvd3Y3UlNOX1dicWtfZHFiUnZVWlhfU3c?oc=5)<br><sub>蕃新聞・2026-11-25（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考 | 桃園市 | [新聞提到「桃園景福宮」：桃園景福宮、大溪蘭室雙獲國家級肯定 蘇俊賓：公私協力發掘桃園精彩文資](https://news.google.com/rss/articles/CBMi3gNBVV95cUxPZm81Wlc4TmpFOW4tdFA3RExiRjdTNlNqYmdKUFgyNTBXN2tpUGo5aHhGc0p6VWpsNGNsMGhNTUQ1Ml91cHBSV0ZuU2xucU1Vc1ExeXhOTXdjb1MtR3oxUUFvSHlsY1BDSGQ4NzdtWm5vMDRpV2ZkdnU0U3ozYnJFV2hfeG5ueE54TGNPd1lBMzd2RnQ1dGRsa2dMczdoU3I1Vl9mVmI0eXlCYlg1dWMwMUI0aXJCekFCTTJmTFpNdGpTTG1pNjJVdXNLQkZiOV9LR2lvbU12TWpqZ1ZvMHhGQXZWZE13aFZtT0U4Vkd4Undad3pYY2swUWxTLW1rSnJZcGxUcE9WT2ItdjNkamdPbnJ1bmN3UnFZbXBteTNRNWpjWGhEN24wamROSkpJWjd2YzM1Y1U1Y0owd2JORm5teDJpT0MtbVV5dU1qMTVVOUlfeV9aTzdaN3hzUW1xamx3NWNIRGotTUFWWWhyZ2tWbHpER29DNk1YeWRKd245N1Zwby1fTjRsWU1IN3gyQzFhOFhPdHdsNFljcWJFT0VyWWpmZmd6eWZPc0NZYUxiSGlHeWx3V092Z1JkdXdsaHBrM2VsQXRkT0dnYllmZk9nTERJN2oxMFNGOWxSXy13?oc=5)<br><sub>台灣好新聞・2026-11-25（關鍵字：文化資產審議 通過）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-30 | — |
| 參考・新 | 桃園市 | [新聞提到「桃園景福宮」：桃園景福宮、大溪蘭室雙獲國家級肯定蘇俊賓：公私協力發掘桃園精彩文資- 政府消息新聞](https://news.google.com/rss/articles/CBMijAFBVV95cUxOSGNZYW9ROTR1cThORDVlc1BNUEVkbGY5RTJtdXBrNW1hcDFJMXJKYjVPZ3hhXzkxbUFFdkN6X0c3ZjNfc05VZDhrUEFXRUVIeERVbHhWdHpiQXQ2Tk01RWVJcUd5NkZYaS1HNmhMbUNKUmVqSURwVDVGcUd6T25uenlpV0ZzN0ExNTE2Ng?oc=5)<br><sub>PChome Online 新聞・2026-11-25（關鍵字：重要古物 指定）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考・新 | 桃園市 | [新聞提到「竹圍福海宮」：主委遭槍殺震撼地方！揭密桃園大園百年「竹圍福海宮」 飛輦轎成全台唯一民俗奇觀](https://news.google.com/rss/articles/CBMiU0FVX3lxTE1UX3pBSG93SzA4eGhmb2p0T0ppZFAzQWNRaUJ2TnBYZFZOcVFUbU5IVWdybDc2OUdodkpyS0ZqQkZRbllWcDAxRG4yMmM4eGl6UnJR?oc=5)<br><sub>鏡報・2026-12-05（關鍵字：登錄無形文化資產）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 雲林縣 | [新聞提到「北港糖廠」：北港糖廠登錄歷史建築 倉庫群修復活化盼帶動觀光](https://news.google.com/rss/articles/CBMiT0FVX3lxTE94NnFUNGJSRERNY3hYRERsSFYtdElYbW54bUVURFlLaWJpenI3NVIwQ2RTemV2ZGxYbzZwTmx1bHgxMGtBdHh2cDl0SkY2TG8?oc=5)<br><sub>公視新聞・2026-10-27（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-11-22 | — |
| 參考 | 雲林縣 | [新聞提到「原北港武德殿附屬建築」：原北港武德殿附屬建築坍塌 修復動工](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9kWmd4eXdUU1BhNzBIWmRMSDVENFA1YTh5Z1p3Z2V3a0FLeUtzWGVUUktYTmhFRUpibGYzX0doY2NfNENLRWw3ZTJzS0JFVF9ObGhoOTVRNzdLSU3SAWBBVV95cUxOR1M1TjE5X0FHdmUycXhzYS1ucFB5SnZpUVVGU2VjSUFsdWdxX1F5OWFENmxKcVhFbzZaaHdIVktKQThFWUNlMTA5T2xwUFVuSTVpVDMycEc5S1ZEM1F2NHY?oc=5)<br><sub>自由時報・2026-12-03（關鍵字：古蹟 倒塌）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考・新 | 雲林縣 | [新聞提到「原北港武德殿附屬建築」：斥資3500萬修復！原北港武德殿附屬建築動工 將變身北港好食館 ｜ 中華日報](https://news.google.com/rss/articles/CBMiVkFVX3lxTFBRRW0wdzhWa3hYS0FDbExGMmNOYnIwWElWaTV2cTRlS1E5UTdVYlRXNGxfakpkVG96SzNtODJkVWJCUzJONWl4cUo0eENabU5ULTRRaXln?oc=5)<br><sub>LINE TODAY・2026-12-03（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 雲林縣 | [新聞提到「原北港武德殿附屬建築」：武德殿附屬建築修復打造北港好食館 串聯文化觀光與在地美食](https://news.google.com/rss/articles/CBMijANBVV95cUxPVG1MS1YtQzRZZ1ljOWpzRUZpLXd2ZTN5NFU5b0E1Mmd4dzc1TjBPX2EyWEhFLVFXZHRiZkFEWVpFNlVhSkNkOG9Pd1E5a1hwUVEtSERZYWFVLTcxSHFuOVhKWi1EdXZPdXBVdWxDb1M5TlNIQ2hfUTNSVjlMcDg2R0ZoOElHWTlsSGpVeDFLSWxqX2xLVVdqU05SSFZnSXRrRXNPT05UN2J5UTVqN0ZrOXdyTjBtX3dMZ3hpLUlJNmtONHVqWXVhWGdOYmE2VlZPeDEyZkpFOGhWekRqYnJHTnJ0WWVFWkJGcDYtWEtSYmc1YVRBV1JjcDBaYWxtZ0ZtaGIyVGFXNEg3TjhGakVVa0xnTGlyaTlXRkhiTjBpTWFNMDc1Y0J0SXdleHpTUzFScWtxMHBjanNETm1NTFlVVVdXUEdFX1Fyd1Z0SmxEUXh3VE1OVFVGOHRCWXRzSkxPLUlDVy1RUGUtczExei04aTBtNE80QUZqdjFsUXJiaDV5RmU2V1c2R1dJcXI?oc=5)<br><sub>LIFE 生活網・2026-12-04（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考・新 | 雲林縣 | [新聞提到「原北港武德殿附屬建築」：百年歷史建築華麗轉身雲林啟動「原北港武德殿附屬建築」修復工程- 社會新聞](https://news.google.com/rss/articles/CBMijwFBVV95cUxNUnJYWjg3aEREMWZoUHBGN1dWTV94QUd6YmRwODRMQTF6ZF8wQW1zUEtKMS11c3VfZjR2eF9UTkNyblhKRUZQZkUzYUVQZW9Cc2JWS0R4d05vRmFvTDNaM3ZnSzh2dWtZSlFxVXVyQzdiUUl1WTJzZy12UFU5MVF3TkttdW5ERm9aNlNXRWZncw?oc=5)<br><sub>PChome Online 新聞・2026-12-03（關鍵字：歷史建築 拆除）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-11 | — |
| 參考 | 雲林縣 | [新聞提到「原北港武德殿附屬建築」：雲林北港武德殿附屬建築開工 3500萬元修復打造北港好食館](https://news.google.com/rss/articles/CBMiUkFVX3lxTE15ejRUOURrYi1SaHpvSVotMlJSc0JJWTFDdllaUlcwSUNwWGVRdjJpMG9PZm9jYlhJSHN5bjlVVFl6bXM3Q0JFX3ZTMUt2V3l2YkE?oc=5)<br><sub>蕃新聞・2026-12-04（關鍵字：登錄歷史建築）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 雲林縣 | [新聞提到「虎尾糖廠鐵橋」：虎尾糖廠鐵橋啟動修復 英日鋼構建材印記見證歷史](https://news.google.com/rss/articles/CBMi0AJBVV95cUxONnZvY3dyMFRDQ3o4ZHZ6NURhcG13NE83VlpYbHB5aUlENXNSUTFjWXhSd0lGaXdyRXB4T21iS3ZwM0c1eXJtNUIxSDdhOC12UUVfalFrZVhtZ1AyVWQ5UE1iZEpBVXVFeWRGdk5pM3JfNzUtZkJxRjhDelVZRDZJQi14bFU4UFYxcVVjT19mVlpJQVdrRHF2bG9SUDdFc2JmWXYwU2FjbGdlR2tBV2Z5cEdZT3NEXzRMZDdJc3VzbWZHX0cxcGI3OEVlVEl0SVI2WlNvekIwWmhYWXUzX252el8zRXhoUDNVZ1Z3bHlsb3hzanE3YmhCeDNtZFYtaFFac1hGRFNFeVFlbGphTnV2d2pyTkVBTzUybnEwbUJhTWNUdWhIUHV4SXdHYmtaRFVmcUJGcFRVb3dreF9OYTAxcC03X0hidDNzaWZ4dEVYNHM?oc=5)<br><sub>LIFE 生活網・2026-12-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 雲林縣 | [新聞提到「虎尾糖廠鐵橋」：虎尾糖廠鐵橋斥資2000萬緊急搶修 驚現1887年清代英國鋼構件、雲林縣府將爭取國定古蹟](https://news.google.com/rss/articles/CBMiV0FVX3lxTFBlNks3YnJOazJCQzJFbmFldGh3d1pQbmtCLS1CWE4tRU0zN3oxcHhKWGJDTHhYTnltU09WanBHcXRKSkZSUTZqOHFKek02V1pqRU52UTY3QQ?oc=5)<br><sub>觀傳媒・2026-12-04（關鍵字：升格國定古蹟）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |
| 參考 | 雲林縣 | [新聞提到「虎尾糖廠鐵橋」：雲林縣定古蹟虎尾糖廠鐵橋開工修復串聯虎尾文化廊帶再現風華- 社會新聞](https://news.google.com/rss/articles/CBMijwFBVV95cUxNMi1hTVRuQTBvZEw4WElTTzRoZ2JsdmZmQWVHN2E2VTU5am80NEllclFhMmF2VXc0WF93d0hkLU9uSFgxWDVlQWJBYTlEaHl6akJJZ1VBN1RCY3JTYkRnOHRqYVpoOFh4YjZ1MlpkVHgwRG9ZeXFxM1ZqTjVWX3BfczJHLWNsbGVSWWppYWIzTQ?oc=5)<br><sub>PChome Online 新聞・2026-12-04（關鍵字：古蹟 修復 完工）<br>請看內容是否影響網站介紹：災損、修復完工、重新開放、升格、範圍變更等。</sub> | 2026-12-07 | — |

## 已解決（24）

- 「原日本第八飛行聯隊隊長官舍」的官方代表圖與官方資料不同
- 「原屏東水道水源地」的官方代表圖與官方資料不同
- 「內埔鄉謝氏宗祠」的官方代表圖與官方資料不同
- 「五溝水劉氏宗祠」的官方代表圖與官方資料不同
- 「萬巒成德京兆堂宋氏宗祠」的官方代表圖與官方資料不同
- 「聯福磚窯」的官方代表圖與官方資料不同
- 「赤嵌樓」的所有權與官方資料不同
- 「原新埔照門派出所」的開放時間與官方資料不同
- 「臺中市警察局第一分局(舊稱：臺中警察署廳舍)」的名稱與官方資料不同
- 「石岡消防值班臺暨宿舍」的開放時間與官方資料不同
- 「原東勢公學校宿舍」的開放時間與官方資料不同
- 「大南劉家祖厝」的開放時間與官方資料不同
- 官方有「桃園楊氏家廟」，網站還沒有收錄
- 官方有「青田街11巷3號」，網站還沒有收錄
- 官方有「湖口車站宿舍群 」，網站還沒有收錄
- 無形文資「水林番薯寮媽元宵夜巡」的名稱與官方資料不同
- 官方有無形文資「Mabcik-雅美族 Tao 貝灰文化」，網站還沒有收錄
- 連結連續 5 次連不上：www.moc.gov.tw/en/information_108_75034.html
- 連結連續 5 次連不上：www.tgos.tw/MDE/VirtualDir_TC/Product/9981ede9-584a-4470-8c5c-dbe57…
- 新聞提到「北港糖廠」：百年北港糖廠變身文化新地標！1911好庫開園 三大展覽一次看
- 新聞提到「屏東憲光十村」：屏東獲再造歷史現場2.0補助4.76億 修復憲光十村潮州東港
- 新聞提到「北港糖廠」：不只到朝天宮進香！北港糖廠變身文化園區 年底前都能逛
- 「赤嵌樓」有新的官方公告（變更/修正）
- 「臺中市警察局第一分局(舊稱：臺中警察署廳舍)」有新的官方公告（變更/修正）
