# Research website

Static HTML/CSS for GitHub Pages. No build step or external font dependencies.

- `index.html`: research project listing.
- `EVD/index.html`: paper title, overview, qualitative figures for SCARED, C3VD, Hamlyn, and SimCol3D, and AbsRel results across four datasets.
- `RC-EndoDepth/index.html`: depth and reconstruction result figures and compressed demo videos.
- `assets/site.css`: shared desktop and mobile styling.
- `papers.html`: existing paper reader.

## Preview

Run `python3 -m http.server 8000` in the repository, then open http://localhost:8000.

## Result assets

EVD's displayed figure comes from
`VEndo/cvpr/submission/evd-cvpr2027/figures/qual12_scared_d8_k1_grid.png`.
Additional comparisons come from the same directory:
`qual12_c3vd_trans_t1_b_grid.png`, `qual12_hamlyn_r04_grid.png`, and
`qual12_simcol_B5_grid.png`, referenced in the paper's supplementary material.
All four complete figures are stored as lossless WebP copies at their original resolution.
The homepage uses six crops from this same figure (input and student rows at
frames 0, 429, and 944). Student denotes EVD-B with scale tracking. No earlier
experimental videos or method figures are displayed on the EVD page.
The AbsRel table is transcribed from manuscript tables `02.tex` and `03.tex`.

RC-EndoDepth uses WebP copies of the existing depth and reconstruction figures.
The original PNG files remain in the repository.

## Compressed RC videos

RC-EndoDepth embeds its two compressed videos with poster images and loads them on demand.
Both were converted from 4096×2160 to 1920×1012, retaining 30 fps and audio:

```sh
ffmpeg -i input.mp4 -vf 'scale=1920:-2' -c:v libx264 -preset slow -crf 25 \
  -pix_fmt yuv420p -c:a aac -b:a 96k -movflags +faststart output.mp4
```

- `ours.mp4`: 20,518,271 → 2,401,904 bytes (88.3% smaller).
- `others.mp4`: 20,519,983 → 3,181,364 bytes (84.5% smaller).

The original videos remain recoverable from Git history.

## Design reference

The academic project-page structure is inspired by
[Academic Project Page Template](https://github.com/eliahuhorwitz/Academic-project-page-template).
The site's HTML and CSS are custom; no template framework is required.
