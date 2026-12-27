# STACKS

Studies of buildings, each made from published reference images: a model, an exploded view, sections and a page that walks through them.

| Page | File |
|---|---|
| Case 1: tower | `index.html` (drawings: `drawings.html`) |
| Case 2: extension of the National Archaeological Museum, Athens (design by David Chipperfield Architects; this is a study after their published images, not their work) | `museum.html` (section: `museum-section.html`) |

## What this repository is

The built site only: plain static files, no build step. Any static host can serve the root folder as it is. All links are relative, so it also works under a sub-path.

- `assets/`: the page code, built and minified. Do not edit it by hand.
- `tower.glb`, `museum/model.glb`: the models. `draco/`: the decoder they need.
- `stills/`, `museum/stills/`: rendered images shown when the camera rests.
- `museum/project.json`: stops, texts, layers and cameras of the museum page.

## To change a page

The source is not here. It lives in the private repository `raidingdiomedes/rhino-ai`, folder `web/` (Vite and three.js). Start there with `CLAUDE.md`, `knowledge/stacks/README.md`, `web/NOTES.md` and `scripts/cases/<name>/README.md`. This repository is written by `web/tools/deploy.sh`, which replaces everything in it with a fresh build.
