# NOACH Connect

A standalone, static QR landing page for NOACH Transport Services. It has no backend, database, API, runtime dependencies, or connection to the existing NOACH website project.

## Customer links

- Website: <https://noachtransport.in/>
- WhatsApp: <https://wa.me/918501834926>
- Email: <mailto:noach.transport@noach.com>

## QR code

The QR code is generated programmatically with high error correction (H), dark-brown modules, a cream background, and a four-module quiet zone. It points to:

<https://ajayofficial15.github.io/noach-connect/>

Files are in `assets/qr/`:

- `noach-connect-qr.png` — high-resolution PNG for printing
- `noach-connect-qr.svg` — scalable vector artwork

Keep the full light-colored margin around the code when printing. Do not crop or stretch it.

## Deploy on GitHub Pages

This project is prepared for a **separate public GitHub repository** named `noach-connect`. These steps do not require changes to the existing NOACH website repository or its hosting.

1. Create a new public repository named `noach-connect` under the GitHub account `ajayofficial15`. Leave it empty when creating it.
2. Upload the contents of this project folder to the repository root. `index.html`, `README.md`, and `assets/` should appear at the top level.
3. In that repository, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and the `/(root)` folder, then save.
5. Wait for the Pages deployment to finish. The QR destination will then open `https://ajayofficial15.github.io/noach-connect/`.

Until that repository is published and GitHub Pages finishes deploying, the QR destination will not have a live page.
