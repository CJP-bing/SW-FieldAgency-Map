# Field Placement Explorer v2: agency list from a Google Sheet

v2 is the same map as v1. The difference is where the agency list comes from: v2 reads it from a Google Sheet that the Field Team edits, so adding, hiding, or editing agencies no longer needs a GitHub upload.

v1 (the files at the top of this repository) is unchanged and stays live as the fallback.

## Files in this folder

| File | What it is |
|---|---|
| `index.html` | The v2 map. It also contains a built-in copy of the agency list (December 16, 2026), used whenever the sheet can't be read. |
| `config.js` | One setting: the sheet's "Publish to web" link. This is the only file you edit. |
| `README.md` | This guide. |

## One-time setup

### 1. Put the sheet in Google Drive
1. Upload `Field_Placement_Agencies.xlsx` to Google Drive, ideally to a shared drive the Field Team can access, so the sheet doesn't depend on one person's account.
2. Open it and choose **File > Save as Google Sheets**. Use the new Google Sheets copy from here on (you can delete the .xlsx).
3. **Share** it with the Field Team as **Editors**. Nobody else needs access to edit it.

### 2. Publish the Agencies tab
1. In the Google Sheet: **File > Share > Publish to web**.
2. Under "Link", choose the **Agencies** tab (not "Entire document") and **Comma-separated values (.csv)**.
3. Select **Publish**, confirm, and copy the link. It looks like
   `https://docs.google.com/spreadsheets/d/e/…/pub?gid=…&single=true&output=csv`
4. Leave "Automatically republish when changes are made" turned on (it's under "Published content and settings").

Only the Agencies tab is published. Even so, treat the whole file as public: no private notes or contacts in it.

### 3. Add v2 to GitHub
1. In the repository, choose **Add file > Upload files** and drag in this whole `v2` folder. Commit.
2. Open `v2/config.js` on GitHub, select the pencil icon to edit, and paste the link between the quotes:
   ```js
   sheetCsvUrl: "https://docs.google.com/spreadsheets/d/e/…/pub?gid=…&single=true&output=csv",
   ```
   Commit the change.
3. After a minute or two, open `https://YOUR-USERNAME.github.io/field-placement-explorer/v2/#datacheck`.
   It should say **Showing the live Google Sheet**. If it says it's showing the built-in copy, the message underneath explains why.

### 4. Switch Brightspace to v2 (when you're ready)
Change the iframe address to end in `/v2/?v=1`. To go back to v1 at any time, remove `/v2` from the address.

### 5. Optional: exact map pins for new agencies
New rows without a map location show as a dashed pin at their ZIP code's center. To fill in exact locations from inside the sheet, install `map-tools.gs` (instructions are at the top of that file). It adds a **Map tools > Find exact map locations** menu.

## How it stays safe

- **Read-only.** The map only reads the sheet. Editing happens in Google Sheets, controlled by Google's sharing settings.
- **Only a Google Sheets link is accepted** in `config.js`. Any other address is ignored and the built-in copy is shown.
- **Every row is checked.** Rows with a missing name, city, or state, or an agency type that isn't on the list, are left off the map and listed on the Data check page. Text from the sheet is always shown as plain text, and only ordinary web links (http/https) are accepted as websites.
- **Automatic fallback.** If the sheet can't be reached, isn't published, has renamed column headings, or suddenly has fewer than 40% of the agencies in the built-in copy (a sign of accidental deletion), the map shows its built-in copy instead. Students always see agencies.

## Data check page

Add `#datacheck` to the end of the map's address. It shows whether the live sheet or the built-in copy is showing, how many rows are on the map or hidden, and which rows need fixing, with their sheet row numbers. It changes nothing and is safe for anyone to open.

## Updating the built-in copy

The built-in copy only matters if the sheet fails. Refresh it occasionally (for example, each semester) so the fallback stays close to the live list: download the Agencies tab as CSV and ask for a rebuilt `index.html`.
