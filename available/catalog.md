# Available — catalog

Source of truth for [mark-walhimer.com/available/](https://mark-walhimer.com/available/). The page reads **`catalog.json`**.

**Statuses:** `past` · `available` · `upcoming`  
**date:** `YYYY-MM-DD` (newest → oldest in the grid)  
**video:** short muted web preview only (`media/*-preview.mp4`) — not masters  
**buyUrl:** Objkt, Blackdove, Transient Labs, or Shopify (one checkout per work — live on site, buy off-site)

Updated: 2026-12-04

### Launch pages → Available (standing rule)

Every public launch hub (`/{name}/` redirect → matching series folder under the site sketches tree) gets an **Available** entry the same day the hub ships:

- **liveUrl:** the public hub (`https://mark-walhimer.com/{name}/`)
- **video / image:** short preview in `available/media/`
- **buyUrl:** marketplace listing when it exists; leave `null` until then — grid still shows **View live**
- One row for the launch (not one row per edition). Per-card checkout stays on the hub via `BUY_URL` / NFC.

---

## Series

- Orbs 2026
- Marfa 2026
- Saudade
- Artificial Flowers
- Invisible Layer
- Surrender Machines
- One Row
- Centered
- Witness Mirror
- Machine Aesthetic

---

## Upcoming drops

### Artificial Flowers — plotter drawing · 2026-10-01
- **id:** `af-plotter-unframed-01` · 11×17 unframed · 2000 MXN

### Artificial Flowers — framed plotter · 2026-10-15
- **id:** `af-plotter-framed-01` · Framed · 5000 MXN

### Invisible Layer — 27″ display · 2026-12-01
- **id:** `il-27-monitor-01` · After plotter validation

---

## Available (grid, newest first)

### Orbs 2026 · 2026-12-04
- **id:** `orbs-2026`
- **series:** Orbs 2026
- **medium:** Interactive HTML / p5.js WebGL · GLSL · Base (Transient Labs)
- **status:** available
- **video:** none
- **liveUrl:** https://mark-walhimer.com/orbs-2026/
- **buyUrl:** null — paste Transient listing URL when token sales go live
- **notes:** 15 breathing orbs, 60 s loop, 15 × 1/1 (Orb n = seed n). Each token is the live HTML artwork with its seed fixed. Hub opens Orb n; NFC sticker links to `?n=N`.

### Invisible Layer — Marfa 2026 · 2026-10-11
- **id:** `marfa-2026-invisible-layer`
- **series:** Marfa 2026
- **medium:** Free signed cards 1/100 · optional digital twins on Base (Transient Labs)
- **status:** available · Art Blocks Marfa Weekend
- **video:** `media/marfa-2026-preview.mp4` (20s)
- **liveUrl:** https://mark-walhimer.com/marfa-2026/
- **buyUrl:** null — paste Transient listing URL when token sales go live (~Oct 20)
- **notes:** Cards free at Marfa. Digital twins ~$10 Fixed Price 1/1s. Hub opens card n = seed n. Checkout on Transient — same pattern as Objkt.

### Sampled Arc (seed 760559126) · 2026-09-22
- **id:** `saudade-sampled-arc-760559126`
- **series:** Saudade
- **medium:** Coupled AV / Tezos NFT
- **status:** available · group show (ACTZ / Saudade)
- **video:** `media/saudade-arc-preview.mp4` (20s)
- **liveUrl:** https://mark-walhimer.com/sketches/coupled-av-portal/sampled-arc.html?format=square&seconds=60&seed=760559126
- **buyUrl:** https://objkt.com/tokens/KT19beXXFz7Zk1sxDyhiRq7YYo8YWdnBx1vz/12
- **notes:** Not Shopify — checkout on Objkt.

### Invisible Layer — Searching for Balance · 2026-09-20
- **id:** `il-searching-for-balance-77823`
- **series:** Invisible Layer
- **exhibition:** Searching for Balance · ACCOMPART'S
- **video:** `media/invisible-layer-preview.mp4` (20s)
- **liveUrl:** https://mark-walhimer.com/sketches/invisible-layer/invisible-layer-searching-for-balance.html?seed=77823
- **buyUrl:** https://objkt.com/tokens/KT19wRN6ozmy7nzC5drKi8RLyNvodsVqeS2T/7
- **notes:** Make offer on Objkt.

### april-28-2026 · 2026-09-19 · **Available #3**
- **id:** `machine-aesthetic-april-28-2026`
- **series:** Machine Aesthetic
- **medium:** p5.js WebGL + HTML · Roland S-1 MIDI · Tezos NFT
- **video:** `media/april-28-2026-preview.mp4` (20s)
- **buyUrl:** https://objkt.com/tokens/KT1U23eh2JWRVVSPv6wdAJ2tc6s2ynp6XHrr/0
- **notes:** Full ~2:22 on Objkt.

### One Column Landscape (seed 201997397) · 2026-09-18 · Available #4
- **id:** `centered-one-column-landscape-201997397`
- **series:** Centered
- **medium:** p5.js / WebGL · Blackdove digital canvas
- **format:** 4K vertical · 2160×3840 HEVC
- **buyUrl:** https://app.blackdove.com/artwork/dc415e98-f3be-4708-a9ba-a130c7494b50
- **liveUrl:** https://mark-walhimer.com/sketches/blackdove/centered/one-row-v2-record-60-with-soundscape.html?format=portrait&seed=201997397
- **video:** `media/one-column-preview.mp4` (20s)
- **notes:** Blackdove listing — not Shopify.

### Studio wall piece (placeholder) · 2026-07-01
- **id:** `placeholder-available-01` · Inquire · add `image` + `buyUrl` later

### Plotter study (placeholder) · 2026-06-15
- **id:** `placeholder-available-02` · Inquire

---

## Past (after available, newest → oldest)

### Surrender Machines — exhibition · 2026-05-31
- **id:** `sm-show-archive-01`

### One Row — catalog work · 2026-03-01
- **id:** `one-row-archive-01`
