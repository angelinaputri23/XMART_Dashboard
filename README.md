# XMART Dashboards 艾克市 營運看板

One website for all XMART dashboards: https://angelinaputri23.github.io/XMART_Dashboard/

This is the only link you need to share. The purple bar at the top moves between the pages.

| Page | Address | Google Sheet | Guide |
|---|---|---|---|
| Home 首頁 | `/` | – | this file |
| Sales 門市業績 | `sales.html` | Sales sheet | [guide-sales.md](guide-sales.md) |
| Stock & Promo 庫存與促銷 | `stock.html` | Stock & Promo sheet | [guide-stock.md](guide-stock.md) |
| Member & Points 會員與點數 | `member.html` | Member sheet | [guide-member.md](guide-member.md) |

## Updating data 更新資料

Paste the new exports into the Google Sheet, open the page and click **Refresh data**. Nothing on GitHub needs to change.

## Files 檔案

```
index.html       Home page
sales.html       Sales dashboard
stock.html       Stock & Promo dashboard
member.html      Member & Points dashboard
snapshot.json    Backup copy of the data, used by Sales and Stock & Promo
                 only when a Google Sheet can't be read
README.md        This guide
guide-*.md       How to update each dashboard
```

All files sit next to each other, with no folders. Keep the file names as they are, because the pages link to each other by name.

## Adding a dashboard 新增看板

1. Add a new page with its own name, for example `finance.html`.
2. In `index.html`, copy one `<a class="item" ...> ... </a>` block and change the link, title and text.
3. Add the link to `<nav class="suite">` in every `.html` file.

## Publishing on GitHub Pages 發佈

Settings → Pages → Source: **Deploy from a branch**, Branch: **main** / **(root)** → Save. Changes go live 1–2 minutes after each commit.

## Privacy 隱私

If this repo is public, anyone can open `snapshot.json`, which includes cost prices (成本). Do not put personal data here.
