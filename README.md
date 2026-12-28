# PLynx homepage

The site uses static HTML, CSS and local images. No frontend build is required.

Preview from the repository root with `python3 -m http.server 8000 --bind 127.0.0.1`, then open [localhost:8000](http://localhost:8000).

The screenshots and poster in `landing/images/` come from `docs/images/` in the PLynx repository. Keep the images local so they load independently of GitHub. Check that workflow links exist on the PLynx default branch before publishing.

Deployed via GitHub Pages from the `master` branch (`/` root) to `https://plynx.com/`.

The first workflow guide lives in `docs/index.html`. Keep the canonical URLs in `sitemap.xml` in sync with published pages.

The video thumbnail is a WebP copy of the PLynx screenshot. To refresh it from a sibling checkout, run
`cwebp -q 90 -m 6 -resize 1440 0 -sharp_yuv ../plynx/docs/images/video-clip-selector.png -o landing/images/video-clip-selector.webp`
and check the dimensions in `index.html`.
