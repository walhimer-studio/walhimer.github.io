# Translucent Cubes

**Studio direction:** [Artwork pipeline](https://mark-walhimer.com/practice/artwork-pipeline.html) · [../STUDIO-DIRECTION.md](../STUDIO-DIRECTION.md)

| Field | Value |
|-------|--------|
| Series | Translucent Cubes |
| Catalog path | `catalog/translucent-cubes/` |
| WIP sketches | `sketches/translucent-cubes/` |

## Invisible Layer, Inside One Cube

The camera rides inside one of two glass cubes, looking out at a white room. The view turns once per swing, facing the other cube at both ends, and the other cube passes through the camera when they cross. The glass colors the light like stained glass, in pink, yellow, orange, blue and purple. The hidden layer from Two Cubes is still there: each cube leaves its outline in it, and the marks print like ink and slowly fade back to white. December 30, 2026.

A dark version keeps the same view and colors in a dark room, where the glass and the marks glow instead of printing like ink.

## Invisible Layer, Two Cubes

Two glass cubes swing through each other above a polished floor. As they move, each one leaves its outline in a hidden layer on the GPU, in its own colors. Two buffers take turns: one is read, the other is written, then they trade places. The marks drift by their own color and fade slowly, down to about a third after nine seconds, so every swing passes through what is left of the last one. December 30, 2026.

## Works

| Work | File | Date |
|------|------|------|
| Invisible Layer, Inside One Cube | `sketches/translucent-cubes/invisible-layer-inside-white.html` | December 30, 2026 |
| Invisible Layer, Inside One Cube (dark) | `sketches/translucent-cubes/invisible-layer-inside-dark.html` | December 30, 2026 |
| Invisible Layer, Two Cubes | `sketches/translucent-cubes/invisible-layer-cubes.html` | December 30, 2026 |

## Live URL

https://mark-walhimer.com/sketches/translucent-cubes/invisible-layer-inside-white.html

https://mark-walhimer.com/sketches/translucent-cubes/invisible-layer-inside-dark.html

https://mark-walhimer.com/sketches/translucent-cubes/invisible-layer-cubes.html

## Technical

| Field | Value |
|-------|--------|
| Body | browser · three.js TSL · WebGPU |
| Hidden layer | two GPU buffers, ping-pong every frame |
| Size | fills the window · URL `?size=4k` for 3840×2160 |
| Key | hold L to dim the hidden layer |
| Mouse | Inside One Cube: drag to look around |
| Seed | none |
| Life | continuous, no lifeline |
| Sound | silent |

## Related

- [Invisible Layer](../invisible-layer/README.md)

## Publish checklist

1. Update this README
2. Files under `sketches/translucent-cubes/`
3. Register catalog links in `sketches/index.html` SERIES
4. `python3 _scripts/refresh_catalog.py`
5. `python3 _scripts/check_self_contained.py` (full repo, exit 0)
