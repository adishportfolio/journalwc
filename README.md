# Order Flow Trading Journal

A simple browser-based trading journal for recording:
- ID Candle Entry
- Absorption Entry
- Buy / Sell direction
- Entry and exit prices, lot size, and P/L
- Notes and lessons learned
- CSV export and print-to-PDF export

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish your site; open the URL shown there.

## Data storage note

Trades are stored in the browser's local storage on the device/browser where they are entered. They do not automatically sync across devices or browsers. Export CSV regularly as a backup.
