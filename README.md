# tarepsh.github.io

A one-page site, built with Jekyll and deployed to GitHub Pages by
`.github/workflows/build-jekyll.yml` on every push to `master`.

- **Content:** `_data/career.yml`. Organisations, numbers, ventures, route,
  education and programmes. Edit this file, nothing else.
- **Intro text and links:** `_config.yml` and the top of `index.html`.
- **Logos:** `img/logos/`, square transparent PNG or SVG. An entry with no
  logo shows the letters in `mono` instead.
- **Design:** `_layouts/default.html` and `css/site.css`. No frameworks.
- **Documents:** `assets/pdf/`, linked from ventures through `doc:`.

Preview locally: `bundle install && bundle exec jekyll serve`.
