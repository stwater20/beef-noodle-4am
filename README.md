# 04:00 牛肉麵 — 別吵醒任何人

半夜四點的廚房小遊戲。顧火、撈麵、擺料，同時撐住自己的眼皮，還要不吵醒室友。
純 HTML/CSS/JS 單檔，無相依套件，手機可玩。

## 玩法

| 關卡 | 你要做的事 |
|---|---|
| 熱湯 | 按住「開火」，把白線壓在綠色區間，累積熱度到 100。超過 95 度湯會滾出來，噪音直接跳一大格。 |
| 撈麵 | 三把麵。白線進入琥珀色區間時撈起來，區間會越來越窄、跑得越來越快。 |
| 擺料 | 點掉落的食材放進碗裡。點到不是食物的東西會撞出聲音，讓食材掉到地上也會。 |

兩條命線：

- **睡意** 一直往上漲，超過某個點眼皮會闔下來，這時候點畫面（或按空白鍵）撐住。完全闔上就結束。
- **噪音** 滿了室友就會醒，遊戲直接結束。畫面右邊那道光就是他房門的門縫。

分數 = 湯 30% + 麵 40% + 料 30% − 噪音懲罰。

鍵盤：空白鍵 = 按住開火 / 撈麵 / 撐住眼皮。

## 本機開

```bash
open index.html      # macOS
# 或
python3 -m http.server 8000
```

## 部署到 GitHub Pages

```bash
git init
git add .
git commit -m "04:00 牛肉麵"
git branch -M main
git remote add origin git@github.com:<你的帳號>/<repo 名稱>.git
git push -u origin main
```

然後在 repo 的 **Settings → Pages** 把 Source 設成 `Deploy from a branch`、
branch 選 `main` / 資料夾 `/ (root)`，存檔。一兩分鐘後網址會是：

```
https://<你的帳號>.github.io/<repo 名稱>/
```

裝了 GitHub CLI 的話，前面那串可以縮成一行：

```bash
gh repo create <repo 名稱> --public --source=. --push
gh api -X POST repos/{owner}/<repo 名稱>/pages -f 'source[branch]=main' -f 'source[path]=/'
```
