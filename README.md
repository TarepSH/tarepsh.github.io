# tarepsh.github.io

A one-page site, built with Jekyll and deployed to GitHub Pages by
`.github/workflows/build-jekyll.yml` on every push to `master`.

- **Content:** `_data/career.yml`. Impact stories, projects, organisations,
  ventures, route, awards, education and programmes.
- **Route map:** `img/route.svg`, based on Natural Earth 1:110m land.
  Keep its markers in sync with `route` in `_data/career.yml`. Set
  `remote: true` for remote assignments and use an open marker on the map.
- **Intro text and links:** `_config.yml` and the top of `index.html`.
- **Logos:** `img/logos/`, square transparent PNG or SVG. An entry with no
  logo shows the letters in `mono` instead.
- **Design:** `_layouts/default.html` and `css/site.css`. No frameworks.

Preview locally: `bundle install && bundle exec jekyll serve`.
