# Writing Assistant website

A one-page download site for the Windows app. Plain HTML and CSS, no build step,
no external resources (it also works opened straight from the folder).

```
website/
  index.html          the page
  styles.css          styles (follows the visitor's light/dark mode)
  assets/             screenshots, favicon
  downloads/          the installer the Download buttons point to
```

The app's source code is **not** in this folder; it lives in `../writing-assistant`.

## Preview locally

Double-click `index.html`, or run a small local server:

```powershell
cd C:\Users\dell\Desktop\benchmark\website
py -m http.server 8000
```
Then open http://localhost:8000

## Put it online

Upload the **whole `website` folder** to any static hosting service (for example
GitHub Pages, Netlify or Cloudflare Pages). The installer is about 15 MB, so check
the host's maximum file size. You can also keep the installer on another storage
service and change the two download links in `index.html` to its URL.

## Publish a new version

1. Build the new installer in `../writing-assistant` (`build.ps1`).
2. Copy `dist\WritingAssistant-Setup-<version>.exe` into `downloads\` (delete the old one).
3. In `index.html`, update:
   - both download links (`href="downloads/..."`),
   - the version and size next to the hero button and in the Download section,
   - the SHA-256 checksum. Get it with:
     ```powershell
     Get-FileHash downloads\WritingAssistant-Setup-<version>.exe -Algorithm SHA256
     ```
4. If the app's look changed, replace the screenshots in `assets\`.
