# wimnelen.com

## Folder structure

    index.html      Works page
    about.html      About page
    sitemap.xml     Page list for search engines
    robots.txt      Tells search engines where the sitemap is
    README.md       This file
    images/         Paintings
    videos/         Optional

## Adding a painting

1. Save the picture in `images/`, for example `New-Title.jpg` (no spaces or accents; capitals must match).
2. In `index.html`, copy a block from `<figure` to `</figure>` and paste it where it should appear.
3. Change the width (`--w`, e.g. 100% or 70%), image file, `alt` description, `aria-label`, title, details and text.

For a video, replace the `<button>...</button>` line with:

    <video controls playsinline preload="metadata" src="videos/name.mp4" poster="images/name.jpg"></video>

## Changing text

- Short site description: `description` and `og:description` near the top of `index.html`.
- Biography: between `<main>` and `</main>` in `about.html`.
- Menu and footer links: change them in both pages.

## Preview on your computer

Open `index.html` in a browser. If images or video don't load, run this in the site folder and visit http://localhost:8000:

    python3 -m http.server

## Images and video

- Images: JPG or PNG, about 3000 px on the long side so zooming shows detail. Compress large files.
- Video: MP4 (H.264), ideally under 20 MB. It plays with controls, with sound if the clip has any.

## Publishing (GitHub Pages)

Back up first. In your existing site folder, add or replace the files, keeping any `CNAME` file (it connects wimnelen.com). Then:

    git add .
    git commit -m "Refresh website"
    git push

The live site updates within a few minutes. Check it on a computer and a phone.
Settings are on GitHub under Settings > Pages (branch `main`, folder `/ (root)`).

If you add a new page, add it to `sitemap.xml`.
