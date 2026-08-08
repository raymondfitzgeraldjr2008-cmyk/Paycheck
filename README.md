# Paycheck Splitter — putting it online and pinning it

Everything in this folder is the app. No build step, no dependencies. You upload
these files as-is and you get a real web address you can install and pin.

## Part 1 — Put it online (about 5 minutes, free, forever)

1. Make a free account at **github.com** if you don't have one.
2. Click the **+** in the top-right → **New repository**.
3. Name it `paycheck` (lowercase, no spaces).
4. Set it to **Public** — GitHub Pages only works on public repos with a free account.
5. Click **Create repository**.
6. On the next page click **uploading an existing file**.
7. Drag in **every file from this folder**: `index.html`, `manifest.webmanifest`,
   `sw.js`, and all five `icon-*.png` files. Do not put them in a subfolder.
8. Click **Commit changes**.
9. Go to the repo's **Settings** tab → **Pages** in the left sidebar.
10. Under *Build and deployment* → *Source*, pick **Deploy from a branch**.
11. Set the branch to **main** and the folder to **/ (root)**. Click **Save**.
12. Wait 1–5 minutes, then refresh that page. It will show your live address:

    `https://YOUR-USERNAME.github.io/paycheck/`

That link now works from any browser, anywhere, and it is yours permanently.

## Part 2 — Install it and pin it to the taskbar

1. Open your new address in **Chrome**.
2. Click the **Install app** button in the top-right corner of the page itself.
   (It appears automatically once the site is on a real https address.)
   - If you don't see it, look for the install icon on the right side of Chrome's
     address bar, or use the three-dot menu → **Cast, save and share** →
     **Install page as app**.
3. Confirm **Install**. It opens in its own window with no browser tabs or address bar.
4. **Windows:** right-click its icon in the taskbar → **Pin to taskbar**.
   **Mac:** right-click it in the Dock → **Options** → **Keep in Dock**.

Done. It launches like any other app and works offline after the first visit.

## Updating it later

Edit `index.html`, upload the new version to the repo the same way, and bump
`CACHE = "paycheck-splitter-v1"` at the top of `sw.js` to `v2`. That version bump
is what tells already-installed copies to pull the new one.

## What each file does

| File | Purpose |
|---|---|
| `index.html` | The whole calculator — all HTML, CSS and JavaScript in one file |
| `manifest.webmanifest` | Tells Chrome the app's name, icon and colors so it can be installed |
| `sw.js` | Service worker — caches the app so it opens offline |
| `icon-*.png` | Icons for the taskbar, dock and app window |
