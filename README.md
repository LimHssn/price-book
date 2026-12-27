# Price Book

A small offline web app for keeping supplier prices. Enter a price from any quotation and it works out the price per kg, litre, piece, or any unit you type in. Then you can search an item and see which vendor is cheapest.

- Works offline once it has been opened.
- Data stays on your device in the browser's local storage. There is no server, no account and no tracking.
- Settings let you set the currency code and the tax rate, and choose whether prices are shown with or without tax.
- Tax can be switched off or set to a different rate for each price, for items that carry no tax.
- Arrows show when a vendor's price has gone up or down since their last quote.
- Categories, such as Dairy or Packaging, group the list and work as filters.
- A shopping list groups the items you need under their cheapest vendor, with totals, ready to share on WhatsApp.
- A reminder appears if you haven't exported a backup in 14 days.
- Appearance settings let you change the display name, the colour and the logo, so you can brand the app for yourself or a business.
- Backups can be exported and imported as JSON, and the list can be exported as CSV for spreadsheets.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `manifest.webmanifest` | App name, colours and icons, used when the app is added to a home screen |
| `sw.js` | Service worker that caches the app so it opens offline |
| `icons/` | App icons, including `apple-touch-icon.png` for iPhone |

## Hosting on GitHub Pages

1. Create a new **public** repository on github.com, for example `price-book`.
2. Upload every file in this folder, keeping the `icons` folder.
3. In the repository, go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose the `main` branch and the `/ (root)` folder, then click **Save**.
4. After a minute or so the app is live at `https://<your-username>.github.io/price-book/`.

## Adding it to an iPhone home screen

1. Open the GitHub Pages address in **Safari**.
2. Tap **Share**, then **Add to Home Screen**, then **Add**.
3. Open Price Book from its home screen icon from then on. It runs full screen and works offline.

> **Note:** the home screen app and Safari keep separate storage. Always open the app from the home screen icon, or your prices will appear to be missing.

## Custom name, colour and logo

Go to **Settings → Appearance**. Changes show in the app straight away. The home screen icon and name are fixed when you tap *Add to Home Screen*. To update them, export a backup, remove the app from the home screen, add it again from Safari, then import the backup if your prices are missing. Branding is included in backups.

## Backups

Your data lives only on that phone. Go to **Settings → Export backup** now and then and choose **Save to Files** (iCloud Drive is a good place). To move the data to a new phone, or to restore it, use **Import backup**. Importing merges the file with what is already on the phone and never deletes anything.

## Updating the app

After changing any file, open `sw.js` and bump `VERSION` (for example `price-book-v2`), then upload the files again. Phones pick up the new version the next time the app is opened while online.

## Licence

Use it however you like.
