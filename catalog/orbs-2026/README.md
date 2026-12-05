<!-- catalog-mirror: auto -->
# Orbs 2026

**Studio direction:** [Artwork pipeline](https://mark-walhimer.com/practice/artwork-pipeline.html) · [../STUDIO-DIRECTION.md](../STUDIO-DIRECTION.md)

| Field | Value |
|-------|--------|
| Series | Orbs 2026 |
| Catalog path | `catalog/orbs-2026/` |
| WIP sketches | `sketches/orbs-2026/` |

Fifteen seeded, breathing orbs. Orb 1 to Orb 15, each its own seed: its own subset of the palette (orange, yellow, pink, blue, red), its own band positions and softness, and its own breath. Each lives sixty seconds and its cycles close the loop without a seam. Each printed Orb carries an NTAG213 sticker that opens the hub with that Orb's number set. Digital editions are ERC721 1/1s on Transient Labs; the buy link is added to the hub as each Orb mints.

Made with p5.js (WEBGL) and a GLSL fragment shader. Seeded with Machine DNA (splitmix32 + sfc32). Recorded with the August 29 save-first, frame-step 60 fps path.

## Works

| Work | File | Date |
|------|------|------|
| Orbs 2026 — hub · enter your Orb number | `sketches/orbs-2026/index.html` | December 4, 2026 |
| Orbs 2026 — the living Orb | `sketches/orbs-2026/orbs-2026.html` | December 4, 2026 |

## Live URLs

- https://mark-walhimer.com/orbs-2026/
- https://mark-walhimer.com/sketches/orbs-2026/orbs-2026.html

Sticker URL for Orb n: `https://mark-walhimer.com/orbs-2026/?n=n`

## Publish checklist

1. Update this README and any `{artwork}.md` in this folder
2. WIP under matching `sketches/{path}/`
3. Register catalog links in `sketches/index.html` SERIES
4. `python3 _scripts/reorder_series_by_index_mtime.py`
5. `python3 _scripts/refresh_catalog.py`
6. `python3 _scripts/check_self_contained.py` (full repo, exit 0)
