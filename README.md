# XMART Dashboards 艾克市 營運看板

The main page that links to all XMART dashboards: https://angelinaputri23.github.io/XMART_Dashboard/

Bookmark this one page to reach every dashboard from a single link. Each dashboard has a **🏠 Home** button (top-right) that brings you back here.

## Dashboards 看板

| Card | Link | Data source (Google Sheet) |
|---|---|---|
| 📈 Sales Dashboard 門市業績儀表板 | https://angelinaputri23.github.io/XMARTStoreAnalysis/ | Sales sheet |
| 📦 Stock & Promo 庫存與促銷 | https://angelinaputri23.github.io/XMARTStockAnalysis/ | Stock & Promo sheet |
| ⭐ Member · LELE · Points 會員 · LELE · 點數 | https://angelinaputri23.github.io/xmart-member-lele-points/ | Member sheet |

### What each one shows

- **Sales**: store sales from CMS and NEC, weekly comparison with a calendar picker (week, 2 weeks, month, custom), branch sales, new products and the data check.
- **Stock & Promo**: stock per branch from NEC, products that are empty at every branch, promo calculator and promo tracker.
- **Member · LELE · Points**: member join progress, member list, LELE top-up orders (CMS vs NEC) and point redemption (redeemed, unused, expired vouchers).

## Files 檔案

| File | What it is |
|---|---|
| `index.html` | The main page (one file, no other files needed) |
| `README.md` | This guide |

## Changing a link 修改連結

If a dashboard moves to a different repo, open `index.html`, search for the old repo name (for example `XMARTStockAnalysis`) and replace it with the new one. Each card is one `<a class="card" href="...">` block.

## Adding a dashboard 新增看板

Copy one whole `<a class="card" ...> ... </a>` block inside `<div class="grid">`, then change:
- the `href` link,
- the title in `<h2>` (English in `class="en"`, 中文 in `class="zh"`),
- the short text in `<p>` and the chips.

Also update the line at the bottom ("all three dashboards / 三個看板") if the number changes.

## Language 語言

The EN / 中文 switch at the top-right remembers the last choice on each browser.

## Publishing on GitHub Pages

Settings → Pages → Source: **Deploy from a branch**, Branch: **main** / **(root)** → Save. Changes go live 1–2 minutes after each commit.
