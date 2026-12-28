# XMART Sales Dashboard 門市業績儀表板

Weekly and monthly store sales from CMS and NEC.
Live page: https://angelinaputri23.github.io/XMART_Dashboard/sales.html · Main page: https://angelinaputri23.github.io/XMART_Dashboard/

## Weekly update 每週更新

1. Open the Sales Google Sheet (button **Google Sheet** on the dashboard).
2. Paste the new exports into the tabs below.
3. Open the dashboard and click **Refresh data**.

Nothing on GitHub needs to change when you update data.

| Tab | What to paste |
|---|---|
| `Paste_Weekly_Sales` | NEC 商品彙總銷售報表, one store and one week per block. Choose the store in column A, paste from column B. The date is read from the 資料日期 line. If the same store and week are pasted twice, the last one is used. |
| `Paste_CMS` | CMS export, all stores at once. Choose the period in column A, paste from column B. |
| `Stock_Report` | In the **Stock & Promo** Google Sheet, not the Sales one. NEC 庫存查詢. Clear A:K, then paste at A1. 大分類名稱 and 中分類名稱 fill in by themselves. |
| `Paste_Promo` | 促銷情報分析報表, pasted daily into the **Stock & Promo** Google Sheet. Days that are only in the Sales sheet are read too. The date comes from 資料日期 or column A. |
| `Promo_Watch` | Promo code patterns to follow (e.g. `26XMAS`, `SOFTBUNNY`). |
| `New_Categories` | Categories for new products, and corrections. These win over `Category_Map`. |
| `Category_Map` | Master category list, sorted by code. Do not insert or re-sort rows. |
| `Start`, `Weekly_Summary`, `By_Category`, `Settings` | Used inside the sheet: weekly checklist, summaries and store / period lists. |

The Sheet must be shared as **Anyone with the link → Viewer**, or the dashboard can't read it.

## Pages 頁面

| Page | What it shows |
|---|---|
| **Summary 總覽** | This week vs last week, best branch, and what needs attention: out of stock, down, growing, promo chance. |
| **Weekly Comparison 每週比較** | Two periods side by side by branch, category and product, plus every week next to the one before. |
| **Branch Sales 門市業績** | Sales by branch and category, new products, best and low sellers, rising and falling products. |
| **Stock & Promo 庫存與促銷** | Stock per branch, products to restock, promo candidates. |
| **Promo Calculator 促銷試算** | A price cut 降價, B bundle 組合價, C add-on purchase 加價購, D buy X get Y free 買X送Y. |
| **Promo Tracker 促銷追蹤** | Sales, sets and discount per tracked promo, per day and per branch. |
| **Data Check 資料比對** | NEC vs CMS per week and branch: match, differs (beyond ±2%), missing, partial week. |

## How the numbers are worked out 計算方式

- **Weeks** run Sunday to Saturday and are counted from 1 Nov 2026 (`MONTH_START` in `CONFIG`).
- **Data source:** *Auto* uses CMS for month totals and NEC for weeks. *CMS* or *NEC* uses that source only. Transactions, member and voucher numbers exist only in CMS.
- **Net sales** = sales minus returns.
- **Weekly Comparison** only compares branches that have data in both weeks. If the weeks have a different number of days, it compares the average per day (change this in *Basis*).
- **Rising / falling products** compare the selected week with the week before it.
- **Negative stock** counts as 0 and is shown in "Negative stock records".

## Buttons 按鈕

- **Download format** gives an empty Excel file with the right tabs. Fill in the orange tabs, save, then click **Upload file**. The rows are added to the Google Sheet data on your screen: same store and same period, your file wins. Uploads are not saved to the Google Sheet and disappear when you close the page, so paste the rows there too if you want to keep them.
  **下載格式**：取得空白 Excel，填寫橘色分頁後按「上傳檔案」。資料只加到目前畫面，不會寫入 Google 試算表。
- **Print / PDF:** prints the open page on A4 landscape. Choose "Save as PDF" for a file.
- **Light / Dark / Auto** and **EN / 中文 / EN+中** (Light / Dark on the left, language at the top right): remembered on each browser.
- **Filter tables:** type a product or branch to show only matching rows.
- **Show explanations:** shows a short note under each table.
- Click a card title to fold it, and a column heading to sort.

## Settings in `sales.html` 設定

Search for `CONFIGURATION` near the top of the script.

| Setting | Meaning |
|---|---|
| `SHEET_ID` | The Google Sheet (the part between `/d/` and `/edit` in its link). To try another sheet without editing, add `?sheet=<Sheet ID>` to the page address. |
| `STORE_CODES`, `STORE_ALIAS` | Store names. `MF` Minghu, `DW` Dewei, `TN` Tainan, `DT` Daxue, `FN` Hunei. |
| `HEALTHY_X` | Healthy stock = safety stock × this number (2). |
| `SLOW_COVER_DAYS` | Stock that lasts longer than this many days is a promo candidate (45). |

## Privacy 隱私

The Sheet and this repo can be opened by anyone who has the link, including cost prices (成本). Do not paste personal data here.
