# Picabia Machine

**Studio direction:** [Artwork pipeline](https://mark-walhimer.com/practice/artwork-pipeline.html) · [../STUDIO-DIRECTION.md](../STUDIO-DIRECTION.md)

| Field | Value |
|-------|--------|
| Series | Picabia Machine |
| Catalog path | `catalog/picabia-machine/` |
| WIP sketches | `sketches/picabia-machine/` |

## Picabia Machine — umbrella woman

A seeded, real-time animated painted figure, drawn in the browser. The seed sets the palette, the umbrella, the face, the pattern fills and the stipple. Everything on screen is a function of seed and time. HTML, 2D canvas, p5.

Formats: 1080×1350 stage (4:5) in the window; `?format=square|portrait|landscape` exports 2160×2160, 2160×3840 or 3840×2160 with the stage centered, never stretched. Record at 60 fps, `?seconds=60`.

#MachineDNA #Machine_DNA

## Works

| Work | File |
|------|------|
| Picabia Machine — umbrella woman (HTML) | `sketches/picabia-machine/picabia-machine.html` |

Statement: [picabia-machine.md](./picabia-machine.md)

## Publish checklist

1. Update this README
2. WIP under `sketches/picabia-machine/`
3. Register catalog links in `sketches/index.html` SERIES
4. `python3 _scripts/reorder_series_by_index_mtime.py`
5. `python3 _scripts/refresh_catalog.py`
6. `python3 _scripts/check_self_contained.py` (full repo, exit 0)
