# 半夜四點牛肉麵

凌晨四點的廚房小遊戲，加一份「現在還開著的牛肉麵」名單。純靜態單頁，無框架、無後端、無追蹤。

線上玩：https://stwater20.github.io/beef-noodle-4am/

## 玩法

| 步驟 | 你要做的事 |
|---|---|
| 熱湯 | 按住開火，把白線壓在綠色區間累積熱度。超過 95 度湯會滾出來，噪音一次跳一大格。 |
| 撈麵 | 三把麵。白線進入琥珀色區間時撈起，區間越來越窄、跑得越來越快。 |
| 擺料 | 點掉落的食材進碗。點到不是食物的東西會撞出聲音，讓食材掉到地上也會。 |

兩條命線與一支手機：

- **睡意** 一直漲，超過門檻眼皮會闔下來，點畫面（或空白鍵）撐住，完全闔上就結束。
- **噪音** 滿了室友會醒，直接結束。
- **手機** 半夜會有人傳訊息催你煮麵。已讀不回有加分、睡意還會下降；回他則睡意暴增、扣分，而且他會馬上再傳一句。

分數 = 湯 26% + 麵 34% + 料 26% + 已讀不回加分 − 回訊扣分 − 噪音懲罰。

## 內容與 SEO

- `<title>` / description / OG / Twitter card 都鎖「半夜四點牛肉麵」「凌晨四點牛肉麵」「24 小時牛肉麵」等關鍵字
- JSON-LD：`VideoGame` + `FAQPage`（FAQ 有機會吃到 Google 的問答結構化摘要）
- `og.png` 1200×630 深夜燈箱版分享圖
- `robots.txt` + `sitemap.xml`
- 台灣牛肉麵知識段（紅燒／清燉／半筋半肉／麵體／岡山眷村起源）是真的可爬內容，不是關鍵字堆疊
- 台北深夜牛肉麵名單 + `navigator.geolocation` 一鍵開 Google 地圖找附近（座標不離開瀏覽器）
- 頁尾與結算畫面導流回 sectools.tw/tools 與其他工具

### 換網址時要改的地方

如果之後掛到自訂網域（例如 `beef-noodle.sectools.tw`），把這幾處的 `https://stwater20.github.io/beef-noodle-4am/` 換掉：

- `index.html`：`<link rel="canonical">`、`og:url`、`og:image`、`twitter:image`、JSON-LD 的 `url` 與 `image`、複製戰績用的分享網址
- `robots.txt` 的 Sitemap 行
- `sitemap.xml` 的 `<loc>`

## 本機開

```bash
python3 -m http.server 8000   # 然後開 http://localhost:8000
```

## 部署到 GitHub Pages

Settings → Pages → Source 選 `Deploy from a branch`、branch `main`、資料夾 `/ (root)`。

## 免責

店家資訊與營業時間取自公開地圖資料，僅供參考，請以店家公告為準。本站不隸屬於任何店家，也不指涉任何新聞當事人。
