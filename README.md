# Myworth

Manual personal portfolio tracker with a white and bordeaux interface.

## Price updates
Use the **Price updates** page to enter latest prices for multiple saved assets in one place. Choose the effective date, enter prices for the assets you want to update, and save. Blank fields are skipped. Every saved price is retained in that asset's price history with the entered date and a recorded-at timestamp. The current price used in portfolio valuation is updated at the same time.

Price history is stored in the same local app data and is included automatically in the complete JSON backup and restore flow in Settings. Existing current prices from older app versions are retained; historical entries begin when a price is saved through the new price-update flow (or the existing Edit price action).

## Data storage
Data is stored in this browser/app's local storage. Export a complete JSON backup regularly and before replacing or reinstalling the app. Restoring a backup replaces the data currently on the device.

## Notes
- All asset prices and balances are entered manually.
- No bank, broker, crypto exchange, or automatic market-price integrations are used.
- Incoming records are tracked separately and are not added again to net worth.
- Expenses are tracked separately and are not deducted from net worth.
