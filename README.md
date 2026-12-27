# AoE2 Portrait Colorizer — GitHub Pages

A client-side browser port of the AoE2 Portrait Colorizer. Files are processed locally in your browser; no portrait images are uploaded.

## Supported formats

- **DDS:** legacy DXT1/BC1, DXT3/BC2, DXT5/BC3, DX10 BC1/BC2/BC3, and uncompressed 32-bit RGBA.
- PNG, JPG/JPEG, WebP, BMP, and GIF (first frame), via the browser's image decoder.
- TGA is not currently supported.

DDS decoding is built into `index.html`; no server or build step is required. Recolored images are exported as PNG files in a ZIP, matching the desktop tool's export format.

## Publish with GitHub Pages

1. Create a GitHub repository.
2. Put `index.html` and `README.md` in the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose the `main` branch and `/(root)`, then save.
6. Wait for deployment. The site will be available at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

## Notes

- DDS mipmaps: the top-level image is decoded.
- BC7 and other DX10 compression formats are not yet supported; the app reports the compression format when it encounters one.
- ZIP export uses JSZip from a CDN, so an internet connection is needed for the export step. Image loading and recoloring work offline once the page is loaded.


Color-processing note: the browser version now follows the original Python implementation's median-based texture detection and correctly wraps negative HSV hue values. DDS decoding remains client-side.
