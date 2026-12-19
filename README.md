# Ledger: personal double-entry accounts

An offline app for your phone. Your books are kept in a SQLite database, and that database stays only on the device you use the app on. The app makes no network calls and has no accounts, so nothing is sent anywhere.

## Put it on GitHub Pages (one time)

1. On github.com, create a new **public** repository named `ledger`.
2. Choose **Add file → Upload files**, then drag in everything from this folder, including the `vendor` folder. Commit the files.
3. Open **Settings → Pages**. Under "Build and deployment", pick **Deploy from a branch**, then **main** and **/ (root)**, and save.
4. After a minute or two the app is live at `https://spbuwa.github.io/ledger/`.

GitHub only hosts the app's code. Your entries never go to GitHub.

## Install it on your phone

- **Android (Chrome):** open the link, then go to **⋮ → Add to Home screen**, or tap **Install app** if it's offered.
- **iPhone (Safari):** open the link, then go to **Share → Add to Home Screen**.

Once you've opened it, it works offline. If you open the same link on a computer browser, you get a separate, empty set of books.

## Moving your books between the iPhone and the PC

The iPhone app and the PC file (`Ledger.html` with `Ledger.sqlite`) each keep their own copy, and they don't sync by themselves. Use one device as the main one.

- **PC to iPhone:** copy `Ledger.sqlite` to iCloud Drive or Google Drive. On the iPhone app, go to **Accounts → Restore from file** and pick it.
- **iPhone to PC:** on the iPhone app, tap **Accounts → Back up database (.sqlite)** and save the file to iCloud Drive or Google Drive. On the PC, open `Ledger.html` and choose **Open a .sqlite file**.

Restoring replaces the books on the receiving device.

On the iPhone, always open the app from its Home Screen icon. Safari can clear the storage of websites you haven't visited in a while, but apps added to the Home Screen keep their data.

## Keep it safe

- **Accounts → Back up database (.sqlite)** saves your whole database as a file. Keep that file in Google Drive or Files.
- **Accounts → Restore from file** loads a `.sqlite` backup. This replaces the books on that device. You can also use it to move your books to a new phone, or to look at them on a computer.
- If you clear the browser's data or uninstall the app, the books on that device are deleted, so back up regularly. The app reminds you when it has been more than 30 days since your last backup.

## Exports

On the **Reports** tab:

- **All reports for Google Sheets (.xlsx)** downloads a workbook with nine sheets:
  - Summary
  - Month by month
  - Income & spending
  - Balance sheet
  - Trial balance
  - Accounts
  - Journal
  - Ledgers
  - Monthly summary

  To open it in Google Sheets, use the Google Sheets app, or upload it to Drive and choose **Open with → Google Sheets**.
- **This report (.csv)** saves the report you're looking at as a CSV file.
- **Print or save PDF** prints the report you're looking at, or saves it as a PDF.

## Updating the app later

If you replace any of the files, change `ledger-v1` in `sw.js` to `ledger-v2` (and so on each time) so phones pick up the new version. Your data is not affected.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The app |
| `sw.js` | Lets the app work offline |
| `manifest.webmanifest`, `icon-*.png` | Let you install it on your Home Screen |
| `vendor/` | Open-source libraries bundled so the app works offline: sql.js (SQLite, MIT), SheetJS (Apache-2.0) and the Archivo font (OFL) |
