# Your Name in Mold — GitHub Pages + installable PWA

## Publish it with GitHub

1. Create a new **public** GitHub repository, for example `your-name-in-mold`.
2. Upload the contents of this folder to the repository root (make sure `.github/workflows/deploy.yml` is included).
3. Commit the files to the `main` branch.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment → Source**, select **GitHub Actions**.
6. Open the **Actions** tab and wait for **Deploy Your Name in Mold to GitHub Pages** to finish.
7. Your site URL will look like `https://YOUR-USERNAME.github.io/your-name-in-mold/`.

## Install it as an app

- Open the published HTTPS link in Chrome on Android.
- Use the browser menu and choose **Install app** or **Add to Home screen**.
- On desktop Chrome/Edge, use the install icon in the address bar or the browser menu.

This is a Progressive Web App (PWA): it opens in an app-like standalone window. It is not an APK and does not require the Play Store.

## What works offline

The app shell is cached so the page can reopen after it has loaded once. Searching Wikimedia Commons and loading remote mold photos still require internet access.

## Important data behavior

- Your alphabet assignments are stored in that browser's local storage. They are private to that browser/device and are not shared with other visitors.
- Wikimedia Commons images are searched live. Check each image's source and license before reusing it.
- This prototype does not automatically identify letters; you curate the A–Z library yourself.

## Local testing

Run `python -m http.server 8000` from this folder and open `http://localhost:8000`.
