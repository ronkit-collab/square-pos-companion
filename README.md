# Square-Integrated Retail POS Companion

I built and support an auxiliary point-of-sale application for a multi-location retailer. Square remains the primary POS and shared source for product, inventory, customer, and loyalty data. The companion supports store-specific workflows and keeps a register-level cash journal for reconciliation and bookkeeping.

## What it does

| Feature | How it works |
| --- | --- |
| Checkout and cash sales | Staff use the Square product catalogue to build a sale. The companion records the transaction, discounts, tax, and staff attribution in its register journal. It synchronizes applicable stock and loyalty changes with Square and queues eligible updates for retry if connectivity drops. |
| Inventory transfers | Staff can select items and quantities, move stock between locations, and update the corresponding Square inventory counts. Transfer history and spreadsheet exports give both locations an auditable record of what moved. |
| Inventory overview | Staff can look up product variants and review stock counts across locations. The companion synchronizes catalogue and inventory data with Square. |
| Cash drawer reconciliation | Staff record the opening float and the closing count. The system calculates expected cash from the opening float and recorded activity, flags discrepancies, and retains drawer history for bookkeeping and review. |
| Custom reporting | Store and cross-store views cover gross and net sales, refunds, tax, discount history, item-level quantities and revenue, and cash-drawer sessions. Custom exports and scheduled daily PDF reports support periodic review. |
| Customer lookup and loyalty | Staff can look up Square customer and loyalty accounts, see the available rewards, award points on eligible sales, and deduct points when a reward is redeemed. |
| Custom discounts | Staff can apply percentage discounts and manually entered monetary adjustments at item or basket level. Discount details are logged for reporting and review. |
| Tax calculations | The cart supports item-level tax treatment and calculates tax after eligible discounts. Reporting records the tax charged alongside sales and adjustments. |
| Refunds and transaction history | Staff can review transaction and customer purchase history, record returns, and update stock or loyalty points when applicable. |

## Implementation

Python and FastAPI serve the application, SQLite stores the register journal and operational records, and Square APIs connect shared catalogue, inventory, customer, and loyalty workflows. The separate bookkeeping journal gives staff a clear audit trail for cash totals, adjustments, and reconciliation against the main POS.
