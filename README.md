# Maya Marine & Logistics — Website

Static website for Maya Marine & Logistics. No build step is needed to host it: open `index.html` or serve the folder from any static host.

## Files

- `index.html` — page shell, fonts and styles
- `app.js` — the page (bundled React; includes the 3D globe, animations, carousels and forms)
- `assets/` — logos, photos, client logos and video thumbnails
- `.nojekyll` — tells GitHub Pages to serve the files as-is

## Publish on GitHub Pages

1. Upload every file in this folder (including `.nojekyll` and the `assets` folder) to the root of the repository's `main` branch.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://armaan42.github.io/Maya-Marine-logistics/`.

## Still to connect

- The inquiry and emergency forms do not send anywhere yet; connect them to email or a form service (for example Formspree) before launch.
- Social, Terms & Conditions, Privacy Policy and cookie "Learn More" links are placeholders (`#`).
- Video cards open the YouTube channel; replace each card's link with its own video URL.
