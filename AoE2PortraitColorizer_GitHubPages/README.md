# AoE2 Portrait Colorizer — GitHub Pages version

This is a static browser-based port of the original Python/Tkinter tool. It runs entirely in the visitor’s browser; selected images are not uploaded to a server.

## Deploy to GitHub Pages

1. Create a GitHub repository (or use an existing one).
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for the Pages deployment and open the URL GitHub provides.

No Python, backend, build step, or GitHub Actions workflow is required.

## Supported images and limitations

Browsers can read PNG, JPEG, WebP, BMP, and GIF (the first frame). DDS and TGA are not supported by this browser-only build because browsers do not decode those formats natively. The ZIP export uses JSZip from a public CDN, so an internet connection is needed for ZIP downloads. The app itself otherwise runs locally in the browser.

## Local testing

Open `index.html` in a modern browser, or serve this folder with any static file server.
