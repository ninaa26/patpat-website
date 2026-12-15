# Pat Pat Satellite website

ECE 4760 final project site for Pat Pat Satellite: a desktop satellite that turns to face a light with a reaction wheel, tilts its solar panels, and reacts to pats with an animated face.

Live: https://ninaa26.github.io/patpat-website/

- **Meet Pat Pat** – introduction and a simulator that runs the real flight firmware (compiled to WebAssembly) next to the real ground-station pages.
- **Report** – the full project report.

Plain static files, no build step: `index.html`, `style.css`, `site.js`, `hero.js`, `sim/`, `images/`.
To view locally: `python3 -m http.server` in this folder, then open http://localhost:8000.
