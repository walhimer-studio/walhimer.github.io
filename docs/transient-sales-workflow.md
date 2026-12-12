# Transient sales workflow

Updated December 12, 2026. What was learned minting, listing and planning Orbs 2026 and Marfa 2026.
Binding rule: `.cursor/rules/transient-batch-mint.mdc`.

## Current state

| | Orbs 2026 | Marfa 2026 |
|---|---|---|
| Chain | Ethereum | Base |
| Contract (ERC721TL) | `0x5d0d446e0ad9cb9ac1814ea255081ab224578037` | `0x9eceddab43c9f9042c7a4f4388c33ca162e80a84` |
| Minted | 15 of 15 (December 6, 2026) | 1 of 100 (token #1, in the artist wallet) |
| Sale | All 15 listed Buy Now, 0.015 ETH (December 11, 2026) | Planned: Mint Page for the 99 unminted pieces |
| Hub | https://mark-walhimer.com/orbs-2026/ | https://mark-walhimer.com/marfa-2026/ |
| OpenSea | "Transactions are disabled" | "Transactions are disabled" |

- Artist wallet: `markwalhimer.eth` — `0xcE555E797420617D3b3843F36bFDb7FE42cA951D`
- Both contracts run Transient's implementation `0xEA573D90cFD624bed1344a7a7eb44785ae1AD540`.
- Transient sales contract (TLAuctionHouse, Ethereum): `0x6f66b95a0C512f3497FB46660E0BC3B94B989F8d`

## Orbs 2026: token → Orb

Token IDs follow mint order, not Orb number. Titles are `Orbs 2026 seed N`; attributes are `Seed` and `Colors`.

| Orb | Token | Orb | Token | Orb | Token |
|---|---|---|---|---|---|
| 1 | 1 | 6 | 4 | 11 | 7 |
| 2 | 2 | 7 | 15 | 12 | 14 |
| 3 | 3 | 8 | 10 | 13 | 13 |
| 4 | 6 | 9 | 9 | 14 | 12 |
| 5 | 5 | 10 | 8 | 15 | 11 |

The hub's `BUY_URL` in `sketches/orbs-2026/index.html` uses this map.

## How Transient behaves (confirmed)

- **Listing minted 1/1s is one token at a time.** The Lab lets you select several, but List for Sale asks you to reduce the selection to one.
- **A Buy Now listing moves the token** from the artist wallet into TLAuctionHouse until it sells. Each listing is its own wallet transaction (about $0.85 gas on Ethereum, December 2026). OpenSea then shows TLAuctionHouse as a holder. **That is not a sale.**
- **A real sale** shows on Etherscan as a transfer from TLAuctionHouse to the buyer, with payment to the payout wallet. Check Etherscan, not OpenSea's holder list.
- **Scheduling:** only auctions take a future start time. A fixed-price listing goes live when confirmed.
- **Fee:** 2.5% on 1/1 sales.
- **Card payments:** none found. Crypto only (cross-chain ETH on Mint Pages).
- **Update Metadata** after minting costs gas per token and has no tags field.

## Next series: random drop (Mint Page)

Buyers see the whole series on the hub but get a random piece when they collect.

- Pieces are uploaded as **drafts** (lazy minting). The collector's purchase mints a random draft.
- One price, optional start time and allowlist phase, no per-token listing, no artist gas. Collector pays about 0.0009 ETH mint fee.
- Only works for **unminted** pieces. Already-minted tokens can only be listed one at a time.
- Every draft needs its final title, attributes and tags before the page opens.
- The hub keeps the full grid, with one "Collect a random …" button pointing to the Mint Page.

**Marfa 2026:** 99 pieces are unminted, so Marfa can launch this way. Token #1 can stay with the artist or be listed on its own. To check in The Lab: are the 99 already drafts, and do they have final metadata?

## Batch package (one pass, before upload)

- Files named for order and title: `001_Orb 1.html` + `001_Orb 1.png` (same name pairs the still).
- HTML self-contained (`python3 _scripts/check_self_contained.py`); stills canvas only.
- Batch Upload JSON in the description box: per token title, description, attributes, tags, read from the piece's code.
- Exact JSON layout: Transient's CodePen (https://codepen.io/mpeyfuss/full/PwopMjv). Still unconfirmed; ask once for a sample.

## OpenSea

- Every Ethereum and Base contract shows up on OpenSea automatically. Claim the page by signing in to OpenSea Studio with the contract-owner wallet.
- OpenSea bulk listing (one signature, token stays in the wallet) would avoid Transient's one-at-a-time listing. **Blocked for now:** both collections show "Transactions are disabled for this item."
- OpenSea support suggested a `DefaultLocked(true)` event. Transient's contract has no such event or function, so that answer doesn't apply. Reply with the contract addresses and the implementation address.
- Ask Transient whether the contract's **transfer validator** (`setTransferValidator`, likely Royalty Guard) blocks OpenSea.
- Support is reached through the chat on support.opensea.io or the Support button on opensea.io when signed in.
- A token listed on Transient is held by TLAuctionHouse and can't also be listed on OpenSea.

## Buying on mark-walhimer.com without leaving the site

Possible but not built. Crypto only for this first test.

- A custom Buy button calling TLAuctionHouse directly. The buyer connects a wallet and stays on the site. Needs a wallet library vendored in the repo and `AUTHORIZE EDIT` for the hub.
- Risks: site security (a hijacked page could point at a scam contract), buyer trust, Transient changing contracts. The contract enforces the listed price.
- Card buyers: sell by Stripe or Shopify and transfer by hand (manual, buyer still needs a wallet, chargeback risk), or use Manifold with Crossmint on a future series.

## Platforms compared

| | Transient Labs | Manifold | Highlight |
|---|---|---|---|
| Contract | Artist-owned | Artist-owned | Artist wallet is owner; Highlight keeps upgrade/mint powers unless frozen |
| Single-file HTML 1/1s | Yes (Orbs) | Yes; batch CSV upload had HTML bugs (2024) | No; needs `hl-gen.js` and `hl.random()` |
| Random drop of curated pieces | Mint Pages | Claim pages | Blind generative mint (fxhash model) |
| Physical NFC | TRACE chips | No | No |
| Card payments | Not found | Via Crossmint | Via Crossmint |
| Buy widget for own site | No | Yes (docs marked deprecated) | Not checked |

Decision (December 12, 2026): stay on Transient for Marfa and the next series. Revisit Manifold when card payments matter, starting with one small series. Each series has its own contract, so this can change per series.

## Before launching any series

1. Every piece: final title, attributes, tags in one batch package.
2. HTML self-contained; stills rendered.
3. Upload as drafts; Mint Page for random drops, or mint and list one at a time.
4. Verify sales on Etherscan or Basescan.
5. Hub buy links: one edit, mapped by piece number.
6. Record each sale for taxes: date, ETH, USD value that day.
