# Rifat Salman — GIS & LiDAR Specialist Portfolio

A responsive dark-technology portfolio website built with plain HTML, CSS and JavaScript. It is ready for GitHub Pages.

## Files
- `index.html` — website content
- `style.css` — responsive dark theme
- `script.js` — mobile navigation and current year
- `assets/Rifat_Salman_CV.pdf` — downloadable CV (if included)

## Publish with GitHub Pages
1. Sign in to GitHub and create a **public** repository named exactly `YOUR-USERNAME.github.io`.
2. Upload the contents of this folder (upload `index.html`, `style.css`, `script.js`, `README.md`, and the `assets` folder; do not upload only the ZIP).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then Save.
6. Wait for deployment. Your site will be at `https://YOUR-USERNAME.github.io`.

## Before publishing
- Replace the generic GitHub link in the Contact section with your actual GitHub profile URL.
- Add original project screenshots/videos. Current project art is CSS-generated placeholder artwork, not actual survey deliverables.
- Review the CV PDF and decide whether you want it publicly downloadable.
- Confirm project titles, locations and descriptions before publishing.
- Do not publish personal phone numbers or home address unless you intentionally want them public.

## Add project images
Create an `assets/projects/` folder and add images, for example `transmission-lidar.jpg`. In `index.html`, replace a project's `<div class="project-art ...">...</div>` with:
`<div class="project-art"><img src="assets/projects/transmission-lidar.jpg" alt="Transmission line LiDAR survey"></div>`
Then add `.project-art img{width:100%;height:100%;object-fit:cover}` to `style.css`.
