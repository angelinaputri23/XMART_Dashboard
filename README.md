# XMART Dashboards 艾克市 營運看板

One website for all XMART dashboards: https://angelinaputri23.github.io/XMART_Dashboard/

This is the only link you need to share. The icons on the left (at the bottom on a phone) move between the dashboards. The menu at the top moves between the pages of one dashboard.

| Page | Address | Google Sheet | Guide |
|---|---|---|---|
| Home 首頁 | `/` | – | this file |
| Sales 門市業績 | `sales.html` | Sales sheet | [guide-sales.md](guide-sales.md) |
| Stock & Promo 庫存與促銷 | `stock.html` | Stock & Promo sheet | [guide-stock.md](guide-stock.md) |
| Member & Points 會員與點數 | `member.html` | Member sheet | [guide-member.md](guide-member.md) |
| Delivery Slips 出貨單 | `delivery.html` | Stock & Promo sheet, tab `Delivery 出貨紀錄` | [guide-delivery.md](guide-delivery.md) |

## Home page 首頁

- **Data to update 待更新資料:** checks the three Google Sheets each time you open the page and lists what is not pasted yet. **Open sheet** goes straight to the right tab. Daily data is expected up to yesterday, weekly data (NEC sales, CMS sales, NEC phone cards) up to last Saturday, vouchers up to last month. If a store was closed or a day has no data, click **Holiday / no data?** and it is no longer asked for; click it again at the bottom of the list to undo. This is remembered in that browser only. The stock export has no date, so the page watches when its numbers change.
- **My day 今天:** the little person walks from the office to home through the break. Work starts at 09:00; to change it, search for `WORK_START` in `index.html`.
- **Reminders 提醒:** break 12:30, back to work 13:30, go home 18:00 (Taipei time). Click **Turn on reminders** once in each browser. They pop up while a dashboard is open. To change the times, search for `REMINDERS` in every `.html` file.

## Updating data 更新資料

Paste the new exports into the Google Sheet, open the page and click **Refresh data**. Nothing on GitHub needs to change.

## Files 檔案

```
index.html       Home page
sales.html       Sales dashboard
stock.html       Stock & Promo dashboard
member.html      Member & Points dashboard
delivery.html    Delivery slips and their history
snapshot.json    Backup copy of the data, used by Sales and Stock & Promo
                 only when a Google Sheet can't be read
README.md        This guide
guide-*.md       How to update each dashboard
```

All files sit next to each other, with no folders. Keep the file names as they are, because the pages link to each other by name.

## Links to one page 直接連結

Add `#` and the page name to open a page directly, for example `sales.html#weekcmp`, `stock.html#promo` or `member.html#lele`.

## Adding a dashboard 新增看板

1. Add a new page with its own name, for example `finance.html`.
2. In `index.html`, copy one `<div class="item"> ... </div>` block and change the link, title and text.
3. Add the link to `<nav class="rail-g">` in every `.html` file.

## Publishing on GitHub Pages 發佈

Settings → Pages → Source: **Deploy from a branch**, Branch: **main** / **(root)** → Save. Changes go live 1–2 minutes after each commit.

## Privacy 隱私

If this repo is public, anyone can open `snapshot.json`, which includes cost prices (成本). Do not put personal data here.
