# keniel123.github.io

Personal site of **Keniel Peart**, PhD researcher in AI at the University of Southampton.
Served at <https://keniel123.github.io>.

A single static page with no build step: plain HTML, CSS and a little JavaScript for the
light/dark toggle. `.nojekyll` tells GitHub Pages to serve the files as they are.

| Path | Content |
| --- | --- |
| `index.html` | All page content: about, news, research, publications, projects, experience, contact |
| `assets/css/site.css` | Styles, including the light and dark palettes |
| `assets/js/site.js` | Theme toggle and active-section highlighting |
| `assets/img/` | Profile photo and paper figures |
| `404.html` | Redirects links from the old Academic Pages site to the matching section |
| `files/` | CV PDF |
| `images/` | Favicons |

Project pages for individual papers (`/cadence/`, `/pathway-tracing/`) are served from those
repositories, not from here.

## Local preview

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.
