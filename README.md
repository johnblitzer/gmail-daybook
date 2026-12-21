# Gmail Daybook

A private, single-file daily calendar web app hosted on GitHub Pages.

- **Live app:** `https://johnblitzer.github.io/gmail-daybook/`
- **App code:** `index.html` (all HTML, CSS, and JavaScript live in this single file)
- **Schedule data:** Loaded privately from each signed-in user's own `gmail-daybook-events.json` file in Google Drive (never stored in this repo).

## How to Edit the Web App

### Option 1: Edit directly in GitHub
1. Open `index.html` on the **`gh-pages`** branch (or **`main`** if GitHub Pages has been switched to `main`).
2. Click the **pencil icon** (Edit this file), make your changes, and click **Commit changes**.
3. Wait 1–2 minutes and refresh the live app.

### Option 2: Edit with Gemini
1. Open `index.html` on GitHub and click **Copy raw file** (or download it).
2. Paste or upload `index.html` into Gemini and describe the design or feature changes you want.
3. Paste Gemini's updated `index.html` back into GitHub (on `gh-pages`, or `main` if Pages deploys from `main`) and commit.
4. *(Optional)* If you want Gemini to push changes for you automatically, create a fine-grained GitHub Personal Access Token scoped to `johnblitzer/gmail-daybook` with **Contents: Read and write** permission.

## Notes
- **Google Sign-In:** The Google OAuth Client ID is already built into `index.html`—keep it intact when editing so Google Drive sign-in continues to work.
- **Keep both branches in sync:** Until GitHub Pages (**Settings -> Pages -> Branch**) is switched from `gh-pages` to `main`, changes must be committed to `gh-pages` to appear on the live site.
