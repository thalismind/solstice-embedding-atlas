<img src="images/logo.png" alt="Prism logo: a glass pyramid prism with a rainbow" width="128" align="right">

# Solstice Embedding Atlas

An interactive map of how pixel-art prompts land in the text-embedding space of
[Solstice 62M 1.0](https://huggingface.co/ThalisAI/solstice-62m-pixel-art) (the Christmas edition). It compares T5Gemma 2B
(the Solstice text encoder) with the distilled [Prism 60M](https://huggingface.co/ThalisAI/solstice-prism-60m-t5gemma2b) and
[Prism 140M](https://huggingface.co/ThalisAI/solstice-prism-140m-t5gemma2b) encoders (version 3, trained on the same
caption strings as Solstice 62M 1.0).

- **Prompt sets:** a default set loads with the page: structured attribute families (objects in many colours, subjects
  facing each way including three-quarter and top views, sizes, materials, wear and grime, moods, day / night, eras,
  counts written as words, astronomy, the styles, accessories and scene settings that exist as Solstice LoRAs, and
  scenes) plus captions sampled from the Solstice 62M 1.0 training set: its lowercase full captions, one per design
  first (most designs hold 4 to 6 sprites).
  **Load full set** adds a much larger sample of training captions and wider structured grids, fetched in chunks with a
  progress bar. A prompt keeps its index in both sets, so links and pins carry over.
- **Map:** UMAP, PCA or any two attribute directions, coloured by prompt group, by projection on a direction, or by how
  closely Prism agrees with T5Gemma. Hover a point for its sprite, click to pin it in the inspector.
- **Directions:** colour, facing, view, size, material, condition, mood, day / night, era, count, setting and style directions, each
  averaged over clean pairs that differ in one attribute word, with consistency and data-caption AUC (on the captions of
  the loaded set).
- **Arithmetic tab** (`#arithmetic`): editable terms with + / − signs (plus an optional direction), presets such as
  *red car − red umbrella + blue umbrella*, and the result drawn to scale in the plane of the edit (the subtracted to
  added term) and what the first term keeps, or in a PCA of the result's neighbourhood. Beside it: the nearest prompts
  with cosine bars and sprites, how close the result stays to each term, and the same sum in all three encoders.
  Equations are linkable, e.g. `#arithmetic&t=%2Bscary%20frog&t=-cute%20frog&t=%2Bcute%20snake&enc=prism60`.
- **Tokenizer:** the atlas does not tokenize prompts itself; the inspector links each pinned prompt to the
  [Prompt checker](https://thalismind.github.io/solstice-prompt-library/#checker) in the Solstice Prompt Library, which
  shows the T5Gemma pieces, the 64-token limit and the tokens Prism does not know.
- **Links:** pinning a prompt puts it in the address, e.g. `#p=1234`, with `enc=prism60` or `enc=prism140`, `set=full`
  and `q=<search>` as needed. A link to a full-set prompt loads the full set first.

Sprites are drawn by the Solstice 62M 1.0 teacher (30 Heun steps, CFG 4, seed 0) for a sample of the default set. You can try the model
in your browser in the [WebGPU playground](https://huggingface.co/spaces/ThalisAI/solstice-62m-webgpu).

## Files

| file | what |
|---|---|
| `index.html` | the whole page (inline CSS and JS; Google Fonts) |
| `meta.json` | directions and their stats, per-encoder scales, PCA variance, direction vectors, and the list of row files |
| `data/d-*.bin` | the default set: `d-common.bin` (prompt text, group, thumbnail, token pieces) and one file per encoder |
| `data/f<i>-*.bin` | the rest of the full set in chunks, same layout; loaded only after **Load full set** (other encoders when picked) |
| `atlas.png` | 32 px sprite thumbnails, 20 per row (`atlas_cols`), indexed by each prompt's `th` |
| `favicon.svg` | tab icon |
| `.nojekyll` | serve the files as they are |

The default files are a few MB. The full set is about 40 MB for the first encoder and about 25 MB more for each other
encoder you pick; every file is far below the GitHub Pages file limit.

### Prism v3 against T5Gemma 2B

Measured when Prism v3 was released, on prompts held out from its training (higher is closer to T5Gemma 2B):

| | Prism 60M | Prism 140M |
|---|---|---|
| token cosine, 500 words Prism never trained on | 0.959 | 0.963 |
| token cosine, captions in capitals | 0.934 | 0.942 |
| token cosine, captions with typos | 0.946 | 0.954 |
| sprite overlap with T5Gemma, same noise | 0.894 | 0.908 |

Version 3 keeps the pieces of the training captions, of the 50,000 most common English words and 32 reserved LoRA
trigger tokens; the page's **Prism agreement** colouring shows the per-prompt cosine between Prism and T5Gemma pools.

### Row file format

Each `.bin` is laid out like a safetensors file: an unsigned 64-bit little-endian header length, a JSON header
`{name: {dtype, shape, data_offsets}, "__metadata__": {...}}`, then the tensors (offsets relative to the end of the
header; every tensor starts on an 8-byte boundary so the page can view it as a typed array without copying).

- common: `text` (U8, UTF-8) with `text_off` (U32, n + 1), `group` (U8, index into `meta.groups`), `th` (I16, thumbnail
  or -1), `tok` (U16, index into `__metadata__.pieces`) with `tok_off` (U32, n + 1): the first 64 tokens with the prefix.
- per encoder: `umap` (I16 [n, 2], default-set layout, default file only), `umapf` (I16 [n, 2], full-set layout), `pca`
  (I16 [n, 3]), `proj` (I8 [n, directions], standard deviations), `vec` (I8 [n, 160], PCA coordinates for neighbours),
  `tn` (U8, token-state norms aligned with `tok`), and for Prism `fid` (U16, cosine to the T5Gemma pool).

Scales for the quantised tensors are in `meta.json` (`umap_scale`, `umapf_scale`, `pca_scale`, `proj_scale`,
`vec_scale`, `tok_norm_max`).

All URLs are relative, so the page works from any path, including `https://<user>.github.io/<repo>/`.

## Run locally

    python3 -m http.server 8000
    # open http://localhost:8000/

`fetch()` does not work from `file://`, so open the page through a local server.

## Updating the data

The builder scripts (`prompts.py`, `encode.py`, `build.py`) live with the Solstice training tools and are not part
of this repo. They write a `site/` folder holding `meta.json`, `atlas.png` and `data/` in the format this page reads. To
update:

1. Run the builder: `prompts.py` builds the prompt list (default set first, then the rest of the full set; captions
   from the training split of the final training set, the same caption strings the model is trained on
   (the NSFW set left out), sampled one per design across every category), `encode.py` pools every prompt
   through each encoder (and with `--render` draws the thumbnails with the Solstice teacher), and `build.py` computes
   directions, stats, PCA, both UMAP layouts and the row files.
2. Replace `meta.json`, `atlas.png` and `data/` here with the new ones (delete the old `data/` first). Keep `index.html`
   from this repo, because it has the standalone head, links and footer.
3. Serve locally and check both sets, then commit and push. Pages redeploys on push.

Nothing in the page is hard-coded to the current prompt set except the default axis and colour directions
(`facing left -> right`, `cute -> scary`, `red`), the arithmetic example and the group names and colours. If a rebuild
renames those, update them in `boot()`, `GROUP_LABEL`, the `--g-*` colours and the arithmetic inputs.

## Publishing on GitHub Pages

The repo is set up for **deploy from a branch**, so it needs no workflow:

1. Push this repo to GitHub.
2. Go to **Settings > Pages > Build and deployment**, set **Source** to *Deploy from a branch*, then choose `main` and `/ (root)`.
3. The page appears at `https://<user>.github.io/<repo>/` a minute or so later.

With the GitHub CLI, step 2 is:

    gh api -X POST repos/<owner>/<repo>/pages -f 'source[branch]=main' -f 'source[path]=/'

## License

Apache-2.0, see [LICENSE](LICENSE).
