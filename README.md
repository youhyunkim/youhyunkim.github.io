# youhyunkim.com

Personal site — plain HTML, CSS, and vanilla JS. No framework, no build step.

## Structure

```
index.html        Home
about/index.html  About
contact/index.html Contact
css/style.css      Styles
js/script.js       Nav toggle, scroll reveal, copy-to-clipboard
assets/            Favicon, etc.
```

## Run locally

Any static file server works, e.g.:

```
python3 -m http.server 8000
```

Then open http://localhost:8000

## Deploy

Pushes to `master` deploy automatically to GitHub Pages via
`.github/workflows/deploy.yml`.
