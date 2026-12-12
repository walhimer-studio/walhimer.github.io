<!-- catalog-mirror: auto -->
# Orbs 2026

**Studio direction:** [Artwork pipeline](https://mark-walhimer.com/practice/artwork-pipeline.html) · [../STUDIO-DIRECTION.md](../STUDIO-DIRECTION.md)

| Field | Value |
|-------|--------|
| Series | Orbs 2026 |
| Catalog path | `catalog/orbs-2026/` |
| WIP sketches | `sketches/orbs-2026/` |

Fifteen seeded, breathing orbs. Orb 1 to Orb 15, each its own seed: its own subset of the palette (orange, yellow, pink, blue, red), its own band positions and softness, and its own breath. Each lives sixty seconds and its cycles close the loop without a seam. Each printed Orb carries an NTAG213 sticker that opens the hub with that Orb's number set. Digital editions are ERC721 1/1s on Transient Labs, all fifteen minted and listed for sale; each Orb on the hub links to its token.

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

## Sales

| Field | Value |
|-------|--------|
| Platform | Transient Labs |
| Contract | ERC721TL `0x5d0d446e0ad9cb9ac1814ea255081ab224578037` (Ethereum) |
| Minted | December 6, 2026 — 15 tokens |
| Listed | December 11, 2026 — all 15, Buy Now, 0.015 ETH |
| Token files | `sketches/orbs-2026/orbs-2026-1.html` … `orbs-2026-15.html` (self-contained, seed fixed per file) |
| Stills | `sketches/orbs-2026/orbs-2026-1.png` … `orbs-2026-15.png` (first frame, 2160×2160) |
| Token title | `Orbs 2026 seed N` · attributes `Seed`, `Colors` |
| Collection page | https://www.transient.xyz/nfts/ethereum/0x5d0d446e0ad9cb9ac1814ea255081ab224578037 |

Token IDs follow mint order, not Orb number:

| Orb | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|-----|---|---|---|---|---|---|---|---|---|----|----|----|----|----|----|
| Token | 1 | 2 | 3 | 6 | 5 | 4 | 15 | 10 | 9 | 8 | 7 | 14 | 13 | 12 | 11 |

A listed Orb is held by Transient's sales contract until it sells. Check sales on Etherscan, not OpenSea's holder list. Workflow: [../../docs/transient-sales-workflow.md](../../docs/transient-sales-workflow.md).

## Publish checklist

1. Update this README and any `{artwork}.md` in this folder
2. WIP under matching `sketches/{path}/`
3. Register catalog links in `sketches/index.html` SERIES
4. `python3 _scripts/reorder_series_by_index_mtime.py`
5. `python3 _scripts/refresh_catalog.py`
6. `python3 _scripts/check_self_contained.py` (full repo, exit 0)
