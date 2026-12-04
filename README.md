# Getwell Locum Payment Tracker

GitHub Pages frontend + Google Apps Script / Google Sheets shared database.

## Files
- `index.html` — tracker website (GitHub Pages entry point)
- `Google_Apps_Script_Locum_Backup.gs` — backend code to paste into Google Apps Script
- `README.md` — deployment instructions

## Part A — Create the Google Sheet backend
1. Sign in to the Google account that will own the clinic's spreadsheet.
2. Create a new Google Sheet, e.g. `Getwell Locum Payment Database`.
3. In the Sheet, open **Extensions → Apps Script**.
4. In the Apps Script editor, open `Code.gs`, select all starter code and replace it with the full contents of `Google_Apps_Script_Locum_Backup.gs`.
5. Save the project. Give it a clear name, e.g. `Getwell Locum Tracker Backend`.
6. Select **Deploy → New deployment**.
7. Select the gear/type menu and choose **Web app**.
8. Set **Execute as** to **Me** (the spreadsheet owner).
9. Set **Who has access** to the narrowest option that works for your clinic. If your clinic has Google Workspace, prefer users in your organisation. Do not choose public access for payroll/bank data unless you have first added proper authentication and understand the exposure.
10. Click **Deploy**, complete Google's authorisation prompts, and copy the Web app URL ending in `/exec`.
11. Keep the spreadsheet shared only with authorised clinic personnel. Do not put patient or payroll data in GitHub.

The script creates two tabs automatically on first connection: `LocumRecords` and `Doctors`.

## Part B — Publish the website on GitHub Pages
1. Open GitHub and sign in.
2. Click **New repository**.
3. Name it `getwell-locum-tracker`.
4. For the simplest GitHub Pages setup, set the repository to **Public**. Do not upload any actual payroll records, bank details, exported JSON backups, or the Apps Script deployment URL.
5. Create the repository.
6. On the repository page, choose **Add file → Upload files**.
7. Upload `index.html` from this folder. You may also upload this README. Do not upload data exports or the Google Sheet.
8. Commit the files to the `main` branch.
9. Open **Settings → Pages**.
10. Under **Build and deployment**, choose **Deploy from a branch**.
11. Choose branch `main` and folder `/(root)`, then click **Save**.
12. Wait for GitHub Pages to publish. The site URL will look like `https://YOUR-GITHUB-USERNAME.github.io/getwell-locum-tracker/`.

## Part C — Connect each computer
1. Open the GitHub Pages URL in Chrome on Computer 1.
2. Open **Settings & Backup** in the tracker.
3. Enter a staff display name (for example, the staff member's name) and paste the same Apps Script `/exec` URL.
4. Click **Save settings & connect**.
5. Click **Sync now** and check that the tracker reports a successful cloud sync.
6. Repeat on Computer 2 using the same website URL and the same Apps Script URL. Enter that computer's staff display name.
7. Add one clearly labelled TEST record. Wait for the other computer to sync (the app polls every 20 seconds), then check that the record appears there too. Change its status on the second computer and verify that the first computer receives the change.
8. Delete the test record when finished.

## Storage and synchronisation
- Each browser/device has its own Local Storage copy.
- Google Sheets is the shared cloud database.
- The app syncs after edits and polls the cloud every 20 seconds while open; it also syncs when the browser tab regains focus.
- Use the same deployed `/exec` URL on both computers.
- Keep a regular JSON export as an additional backup.

## Important security limitation
The current app's staff name is an audit label, **not verified login/authentication**. The Apps Script endpoint in this version does not enforce per-staff identity or role-based permissions. Anyone who can access an unrestricted deployment URL may be able to read or modify the payroll records. Restrict deployment and spreadsheet access to authorised clinic accounts wherever possible. Before using real bank/payroll data with multiple staff, add proper authentication and server-side authorisation (for example, Firebase Authentication with role checks) and test the deployment with your actual staff accounts. A public GitHub Pages site does not make the data private.

## Updating the website later
When you make a website change, upload the replacement `index.html` to the same repository root and commit it. GitHub Pages republishes the site. The Google Sheet data is separate and is not overwritten by updating the website.
