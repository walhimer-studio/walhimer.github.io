# Picabia Machine — umbrella woman

| Field | Value |
|-------|--------|
| Title | Picabia Machine — umbrella woman |
| Studio pipeline | [Artwork pipeline](https://mark-walhimer.com/practice/artwork-pipeline.html) · [../STUDIO-DIRECTION.md](../STUDIO-DIRECTION.md) |
| Species | Picabia Machine |
| Seed | URL `?seed=N` (any integer); `N` / `P` step the seed |
| Format | `?format=square|portrait|landscape` (omit → 4:5 stage fills the window) |
| Mode | Live loop · pure function of seed and time |
| Bodies | browser · 2D canvas · p5 |
| Sound | None |
| Record | Frame-step **60fps** · save-first WebM → **ffmpeg `setpts=N/(60*TB)`** → H.265 MP4 (deliverable) |

## Description

A seeded painted figure that moves. One seed sets the palette, the umbrella (ribs, panel colors, roses), the face (eyes, mouth, hair), the pattern fills (lattice, dots, stripes) and the stipple fields. Heavy black outlines redraw as they move, so the line stays alive; the hair, roses, beads and stipple move on their own clocks.

Machine DNA: seeded with splitmix32 + sfc32 (`makeSeededRandom`). No random call is made per frame.

URL: `?seed=N` · `?format=square|portrait|landscape` · `?seconds=60` (5–120) · `?t=` start time · `?speed=`. Keys: N next seed · P previous · Space pause · S save PNG · H hint · R record.

Record (**R**): save-first WebM (`?seconds=60` → 3600 frames), restarting from time 0 on the same seed. **Deliverable:** offline ffmpeg with frame-index timing — `setpts=N/(60*TB) -r 60` → HEVC MP4 (see `.cursor/MACHINE_DNA_CANON.md`).

## WIP

`sketches/picabia-machine/picabia-machine.html`
