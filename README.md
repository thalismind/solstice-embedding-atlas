# Solstice Embedding Atlas

An interactive map of how 3,032 pixel-art prompts land in the text-embedding space of
[Solstice 62M](https://huggingface.co/ThalisAI/solstice-62m-pixel-art). It compares T5Gemma 2B (the Solstice text encoder)
with the distilled [Prism 60M](https://huggingface.co/ThalisAI/solstice-prism-60m-t5gemma2b) and
[Prism 140M](https://huggingface.co/ThalisAI/solstice-prism-140m-t5gemma2b) encoders.

- **Map:** UMAP, PCA or any two attribute directions, coloured by prompt group, by projection on a direction, or by how
  closely Prism agrees with T5Gemma. Hover a point for its sprite, click to pin it in the inspector.
- **Directions:** colour, facing, view, size, material, mood, day / night and era directions, each averaged over clean
  pairs that differ in one attribute word, with consistency and data-caption AUC.
- **Arithmetic:** A - B + C (plus an optional direction) with cosine neighbours, e.g. *red car - red umbrella + blue umbrella*.

Sprites are drawn by the d62-1211 teacher of Solstice 62M (seed 0, 300 prompts). You can try the model in your browser in the
[WebGPU playground](https://huggingface.co/spaces/ThalisAI/solstice-62m-webgpu).

## Files

| file | what |
|---|---|
| `index.html` | the whole page (inline CSS and JS, Google Fonts only) |
| `data.json` | prompts, directions, per-encoder layouts, projections and int8 PCA vectors |
| `atlas.png` | 32 px sprite thumbnails, 20 per row (`atlas_cols`), indexed by each prompt's `th` |
| `favicon.svg` | tab icon |
| `.nojekyll` | serve the files as they are |

All URLs are relative, so the page works from any path, including `https://<user>.github.io/<repo>/`.

## Run locally

    python3 -m http.server 8000
    # open http://localhost:8000/

`fetch()` does not work from `file://`, so open the page through a local server.

## Updating the data

The builder scripts (`prompts.py`, `encode.py`, `build.py`) live with the Solstice training tools and are not part
of this repo. They write a `site/` folder holding `data.json` and `atlas.png` in the format this page reads. To update:

1. Run the builder: `prompts.py` builds the prompt list, `encode.py` pools every prompt through each encoder (and with
   `--render` draws the thumbnails with the Solstice teacher), and `build.py` computes directions, stats, PCA and UMAP.
2. Copy `site/data.json` and `site/atlas.png` over the files here. Keep `index.html` from this repo, because it has the
   standalone head, links and footer.
3. Serve locally and check the page, then commit and push. Pages redeploys on push.

Nothing in the page is hard-coded to the current prompt set except the default axis and colour directions
(`facing left -> right`, `cute -> scary`, `red`) and the arithmetic example. If a rebuild renames those, update them in
`boot()` and the arithmetic inputs.

## Publishing on GitHub Pages

The repo is set up for **deploy from a branch**, so it needs no workflow:

1. Push this repo to GitHub.
2. Go to **Settings > Pages > Build and deployment**, set **Source** to *Deploy from a branch*, then choose `main` and `/ (root)`.
3. The page appears at `https://<user>.github.io/<repo>/` a minute or so later.

With the GitHub CLI, step 2 is:

    gh api -X POST repos/<owner>/<repo>/pages -f 'source[branch]=main' -f 'source[path]=/'

## License

Apache-2.0, see [LICENSE](LICENSE).
