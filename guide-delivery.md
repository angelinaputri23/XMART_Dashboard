# Delivery Slips 出貨單

Page: `delivery.html`. Makes the 出貨單 for the stores and keeps a history of everything that was sent.

## New slips 建立出貨單

1. Pick the shipment date and check the stores.
2. Add each item once with its quantity and notes. It goes to every checked store. **Paste many items at once** takes 3 columns from Excel.
3. Choose the cargo company and type the tracking number. It can stay blank and be filled in later.
4. Click **Download Excel** or **Print**. The slip is added to the history at the same moment. Doing it again updates the same slip.

## History & tracking 出貨紀錄

- **On the way / Arrived:** click **Mark as arrived** when the store has the goods. The date can be changed. Slips sent as *Direct to store* count as arrived.
- **Track 查詢:** copies the tracking number and opens the page of Maple (便利帶), T-Cat (黑貓) or HCT (新竹物流). Paste the number there.
- **Use again:** starts a new slip with the same items. **Edit:** changes the old slip.
- The Home page reminds you of slips from yesterday or earlier that are not marked as arrived.

## Items sent 商品統計

What each store received, added up per item. Click an item to see every date it was sent, how much went to each store, the notes, and whether it has arrived. Typing part of a name, for example `tayas`, opens all matching items at once. **Download this list** saves what is on the screen as Excel.

Quantities are added up per unit, so `pcs` and `bundles` stay separate. Use the same unit for the same item to get one total.

## Where the history is kept 紀錄存放位置

Every slip is saved in the browser you use. To keep it safe and see it on other computers, put it in the Google Sheet too:

1. Once only: in the **Stock & Promo** sheet, add a tab named exactly `Delivery 出貨紀錄`.
2. On the page, open the history and click **Copy … for Google Sheet**.
3. Paste in the tab: cell A1 the first time (the headers come along), later the first empty row, column A.

The page reads that tab by itself. When a slip changes later, copy and paste again below the old rows: the newest row of the same slip counts. Do not change the column **Slip ID 系統編號**.

`Download history` saves the list as Excel, and `Upload file` reads such a file back in.

## Changing stores, items or cargo companies

Open `delivery.html`, search for `DELIVERY SLIPS: change stores`, and edit the lists below it.
