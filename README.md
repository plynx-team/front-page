# PLynx homepage

The site uses static HTML, CSS and local images. No frontend build is required.

Preview from the repository root with `python3 -m http.server 8000 --bind 127.0.0.1`, then open [localhost:8000](http://localhost:8000). Alternatively, use `make build` and `make run` for the nginx container.

The screenshots and poster in `landing/images/` come from `docs/images/` in the PLynx repository. Keep the images local so they load independently of GitHub. Check that workflow links exist on the PLynx default branch before publishing.

nginx caches stylesheets for a year. Change the stylesheet URL in `index.html` when releasing CSS changes.
