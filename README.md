# etmaca5.github.io

A personal academic site written in plain HTML and CSS, with no build step. It follows the same idea as the
single-page sites many ML researchers use (for example Jon Barron's template), so you can edit
`index.html` directly.

## Files
- `index.html`: all of the page content (bio, papers, soccer photos)
- `style.css`: styling, based on Jon Barron's template
- `images/profile.jpg`: your headshot
- `images/soccer-*.jpg`: the photos at the bottom of the page
- `images/priors.png`, `images/stitch.png`, `images/truth.png`: paper figures. Add these and they show up beside each paper automatically

## Publish on GitHub Pages
1. Create a public repo named exactly **`etmaca5.github.io`**.
2. Push these files to the `main` branch.
3. In the repo, go to Settings → Pages → Source: *Deploy from a branch* → `main` / root.
4. The site goes live at https://etmaca5.github.io within a minute or two.

## Preview locally
    python3 -m http.server 8000   # then open http://localhost:8000

## TODO
Each item also has a `TODO` comment in `index.html` showing where it goes.
- Link preview image (Open Graph tags) so shared links show a thumbnail
- Google Scholar link once you have a profile
- Short dated News section above Research
- Favicon (options in `favicon-options/`)
