# Trading Performance Journal

Monthly XAUUSD and BTCUSDT trade journal. Installable web app, no build step, no server.

## Files
    netlify.toml                  Netlify settings
    README.md                     This guide
    public/index.html             The app
    public/manifest.webmanifest   Makes it installable
    public/sw.js                  Offline support
    public/icons/                 App icons

## 1. Put it on GitHub
1. Unzip the download.
2. On github.com choose **New repository**, name it `trading-journal`, and create it.
3. Click **uploading an existing file**.
4. Open the unzipped `trading-journal` folder and drag **its contents** (`public`, `netlify.toml`, `README.md`) into the page.
5. Click **Commit changes**.

`netlify.toml` must be at the top level of the repository, not inside another folder.

## 2. Deploy on Netlify
1. Sign in at app.netlify.com with GitHub.
2. Choose **Add new project** (or **Add new site**), then **Import an existing project**.
3. Pick GitHub and select `trading-journal`.
4. Leave the build command empty. Publish directory is `public`.
5. Click **Deploy**. You get an address ending in `.netlify.app`.

## 3. Install from Chrome
- Computer: open the address, then click the install icon in the address bar, or menu > Cast, save and share > Install page as app.
- Android: open the address, then menu > Add to Home screen > Install.

Menu wording differs a little between Chrome versions.

## Your data
- Trades are saved only in the browser on the device you use. They are not uploaded to GitHub or Netlify.
- Devices do not sync. To move data, use **Settings > Download backup**, then **Restore backup** on the other device.
- Clearing Chrome's site data erases your trades. Download a backup regularly.
- Changing the site address (for example a new domain) starts an empty journal. Back up first and restore after.
- Anyone with the address can open the app, but they see only their own data, not yours.

## Updating
Edit `public/index.html` on GitHub and commit. Netlify redeploys automatically.
