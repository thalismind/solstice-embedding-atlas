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
- **Tokenizer:** how the T5Gemma tokenizer splits a prompt, with the `pixel art, 32px, ` prefix that Solstice adds, the
  64-token limit (tokens past it are marked as dropped), words that split into many pieces, unknown and byte-fallback
  tokens (emoji or scripts the vocabulary does not know), and a compare mode for two prompts. Click a word to find it on
  the map, or open any pinned prompt in the viewer from the inspector.

Sprites are drawn by the d62-1211 teacher of Solstice 62M (seed 0, 300 prompts). You can try the model in your browser in the
[WebGPU playground](https://huggingface.co/spaces/ThalisAI/solstice-62m-webgpu).

## Files

| file | what |
|---|---|
| `index.html` | the whole page (inline CSS and JS; Google Fonts, plus the tokenizer files below at runtime) |
| `data.json` | prompts, directions, per-encoder layouts, projections and int8 PCA vectors |
| `atlas.png` | 32 px sprite thumbnails, 20 per row (`atlas_cols`), indexed by each prompt's `th` |
| `favicon.svg` | tab icon |
| `.nojekyll` | serve the files as they are |

### Tokenizer files

The tokenizer viewer does not ship any tokenizer files. When the panel is first shown, the page downloads:

- `tokenizer.json` and `tokenizer_config.json` from
  [ThalisAI/solstice-prism-60m-t5gemma2b](https://huggingface.co/ThalisAI/solstice-prism-60m-t5gemma2b), pinned to the
  same revision that Solstice's `generate.py` uses. The Prism encoders ship the same tokenizer as T5Gemma 2B, whose own
  repo is gated. These files are Gemma model files under the [Gemma Terms of Use](https://ai.google.dev/gemma/terms),
  which is why they are loaded from Hugging Face and not copied into this Apache-2.0 repo. `tokenizer.json` is about
  33 MB; the page keeps it in the browser's Cache Storage after the first download.
- [tokenizers.js](https://github.com/huggingface/tokenizers.js) (`@huggingface/tokenizers`, Apache-2.0), pinned to an
  exact version on jsDelivr and checked against a SHA-384 hash before it runs.

Prompts are tokenized in the browser; nothing typed is sent anywhere. With data saver on, the page waits for a click
before downloading. Offline, the viewer works if the files were cached on an earlier visit, otherwise it shows an error
with a retry button.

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
