# Portfolio: Science made simple, one Short at a time

A one-page portfolio site (plain HTML/CSS, no build step), ready for free hosting on GitHub Pages.

## Files
- `index.html`: the whole site
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Editing your content
- **Videos:** in `index.html`, find `data-video="PASTE_LINK_HERE_1"` (through `_4`) and paste each YouTube Short link between the quotes. Links like `youtube.com/shorts/…`, `youtube.com/watch?v=…` and `youtu.be/…` all work.
- **Email:** replace both `YOUR_EMAIL_HERE`.
- **Fiverr:** replace `YOUR_FIVERR_LINK_HERE` with your profile or gig URL.

## Publishing on GitHub Pages (free)
1. Sign in at github.com and create a new **public** repository, for example `portfolio`.
   (Naming it `<your-username>.github.io` makes the site live at `https://<your-username>.github.io/`.)
2. Upload `index.html` and `.nojekyll`: on the repo page click **Add file → Upload files**, drag them in, then **Commit changes**.
   (If `.nojekyll` is hidden on your computer, you can skip it; the site still works.)
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/portfolio/`.

To update the site later, edit `index.html` on GitHub (pencil icon) and commit. The live site refreshes within a minute or two.
