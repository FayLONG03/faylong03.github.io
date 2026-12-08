# Yufei (Fay) Long — personal website

Static academic homepage for GitHub Pages. No build step.

## Deploy
1. Create a public GitHub repo named exactly `<your-username>.github.io`.
2. Upload `index.html` and `cv.pdf` to the repo root (Add file → Upload files → Commit).
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. After a minute or two, the site is live at `https://<your-username>.github.io`.

## Customize
- **Photo:** replace `photos/profile-cropped.jpg` (3:4 portrait; the uncropped original is `photos/profile.jpg`).
- **More links:** uncomment the Google Scholar / GitHub lines in the `.links` block.
- **News:** add a new `<li>` at the top of the News list.
- **CV:** overwrite `cv.pdf` with the newer version.
