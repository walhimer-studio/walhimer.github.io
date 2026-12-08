# Computer Edition

A generative artwork that runs **live, in real time** on its own small computer and monitor. The artwork is self-contained and runs entirely on the machine. The internet is optional.

**Status (2026-12-07):** Three computers are built and running: 001 (the golden unit), 002 and 003, each copied from 001. All three are on the travel router's 5 GHz Wi-Fi, and the Mac logs into each with a key (no typed password). 001's setup is saved on the purple USB drive (the golden copy), which can build a new computer without 001 (Section 11, "Golden copy"). Not yet done: power-cut test, soak test, watchdog kill test, password and PIN change. See Sections 8 and 11.

Earlier status (2026-11-12): Computer 1 built and running *Invisible Layer August 29* live, full screen, logging in by itself, two restarts passed.

Related docs:
- `docs/wall-screen-edition/` — existing wall-screen work (offline appliance, buying guide, installer one-pager)
- `docs/computer-edition/artist-agreement-draft.md` — draft agreement (not reviewed by a lawyer)

---

## 1. The idea in one page

1. Sketch in Three.js / WebGL and test.
2. Publish a page on the website where people can buy the work.
3. Keep entering competitions and calls for entry.
4. Start selling **plotter drawings**, each with its **associated digital file**, sold together.
5. Offer a **ready-made computer and screen** running the work live.
6. Eventually sell **full installations (rooms)**.

Set up **one golden computer**, copy it for future units, and run several works on each machine in the studio until a unit is sold.

### Where things stand today

The works currently play on a Fire Stick running **AbleSign** (digital signage). The playlist (screenshot, 2026-11-11) plays recordings and still images:

8 items, 359 seconds in total.

| # | File | Type | Seconds |
|---|---|---|---|
| 1 | `invisible-layer.mp4` (AbleSign shows "Warn") | Video, landscape | 60 |
| 2 | `curved-marks-2-landscape-3840×2160-colors-5-percent-60-depth-seed-3019475570.png` | Image, landscape | 20 |
| 3 | `3-areas-not-a-pattern copy.jpg` | Image, portrait | 20 |
| 4 | `curved-marks-2-landscape-3840×2160-colors-5-percent-60-depth-seed-3019475570.png` (same file again) | Image, landscape | 10 |
| 5 | `seeded-flower-v5-landscape-seed663750501-60fps-60s.mp4` | Video, landscape | 60 |
| 6 | `invisible-layer-marfa-2026-screen-landscape-seed1-60fps-60s.mp4` | Video, landscape | 60 |
| 7 | `chutes-study-2026-08-25T03-30-58.mp4` | Video, landscape | 99 |
| 8 | `Untitled.mp4` (AbleSign shows "Warn") | Video, landscape | 30 |

**The computer replaces this.** The artwork runs live from the computer. No MP4s. The playlist is the old way of showing the work.

Not yet known: what the "Warn" labels mean in AbleSign, and what AbleSign does for you that the computer needs to replace (scheduling, remote control, etc.).

## 2. Principles

1. **Live, real time.** The artwork is generated on the machine, not played back from a recording.
2. **One mind.** The artwork runs on the machine and never depends on a network.
3. **Offline first.** Ship with networking off. The internet is an optional extra the owner can choose.
4. **Monitoring is separate from the art.** Any status reporting is a small program beside the piece. The piece never knows it exists.
5. **Freeze the software.** A fixed browser version, no auto-updates, so the piece looks the same years later.
6. **No changes to a sold work over the network.**
7. **Do not edit the artwork files to make any of this work.** The computer loads each piece as it is. Three.js needs a browser engine to run. No rewrite into native code unless explicitly requested.

## 3. The unit

- Small computer (AMD mini PC), **Linux Mint (Cinnamon edition)**, Google Chrome (the `.deb`, version pinned).
- Boots straight to the piece, full screen (kiosk mode), no desktop visible. Logs in automatically (no password prompt), and Chrome is told not to use the login keyring (otherwise it asks to unlock it at every start).
- BIOS set to power on automatically after an outage (the setting is chosen; the power-cut test is still pending).
- Sleep, screen timeout, and updates turned off.
- Pieces stored locally (they are already self-contained HTML, no CDN).
- One identical image copied to every unit. Only the piece and the unit ID differ.
- **Golden image rule:** a unit can hold several works while it is in the studio. Before it is sold, re-image it from the golden image so it holds only the sold work.

### Why Linux Mint (not Ubuntu)

- Same base as current Ubuntu LTS, so hardware support is essentially the same.
- No snap packages by default, which makes it easier to freeze the browser version.
- Clear controls for turning off automatic updates.
- Ubuntu is the better pick only if the most online guides matter more. It has no advantage for a kiosk.

### Open questions

- Which monitor, and do we ship it?
- Does any piece depend on the date or clock? (The unit has no internet time source.)
- Can the hardware hold the target frame rate at the monitor's resolution? (See Section 4.)

## 4. Our computers

**How many to start:** two. Computer 1 is the golden unit. Computer 2 tests the clone: copy the saved image onto it and confirm it behaves exactly like the first. The Mac stays the workstation. Build more when something sells (keep one spare), not before.

| Name | Model | Role | Network | Notes |
|---|---|---|---|---|
| Computer 1 | Etorli GT103 Mini PC, Ryzen 5 7430U, 16 GB RAM, 512 GB SSD, dual LAN | Golden unit (`walhimer-studio-001`) | Linux Mint 22.3, on the travel router's Wi-Fi only (hotel Wi-Fi removed), remote login on. | Specs read from the machine on 2026-11-12: Ryzen 5 7430U (6 cores, 12 threads, up to 4.39 GHz), AMD Radeon "Barcelo" graphics, 15 GB RAM, 477 GB NVMe SSD. |
| Computer 2 | Etorli GT103 | `walhimer-studio-002`, copied from 001 by Mark | Travel router's 5 GHz Wi-Fi (GL-MT3000-fb7-5G). Mac key login on. | 2026-12-07: was on with a blank screen; a restart fixed it. |
| Computer 3 | Etorli GT103 (same as 001) | `walhimer-studio-003`, artwork unit. Copied from the live 001 on 2026-12-07 | Travel router's 5 GHz Wi-Fi. Mac key login on. | Windows replaced with Mint from the white drive. Set up by `setup-003-from-001.sh` (artworks, tools, services, autostart, desktop settings, pinned Chrome, autologin). Considered for a local AI agent and decided against: Mark's documents and rules stay in Claude, so 003 is for artwork. |

All three are reached from the Mac at `http://walhimer-studio-00N.local:8088/` (status page and artwork player).

Mexico screens: a 55" and a 40" screen are already there. The plan is one unit for each, after the golden image is saved.

### Hardware notes

- Ryzen 5 7430U is a 6-core, 12-thread laptop-class chip (Zen 3) with older Radeon Vega integrated graphics.
- 16 GB RAM and a 512 GB SSD are plenty.
- **Tested 2026-11-12:** Invisible Layer August 29 (the heaviest piece, per Mark) runs full screen and looks smooth. Mark saw one possible glitch and was not sure it was real. A snapshot a few minutes in showed graphics about 64–69% busy, GPU about 59°C, CPU about 67–70°C, Chrome using about 85% of one core. Frame rate was not measured. A multi-hour test has not been done.
- Other pieces and other resolutions have not been tested.
- If it can't hold the frame rate: run at lower resolution, simplify the piece for this hardware (artist's decision), or use more powerful hardware for sold units.
- Check that the HDMI/DisplayPort output does 4K at 60 Hz (some mini PCs only do 4K at 30 Hz on one port), and that the monitor and cable do too.
- Check the BIOS has "Restore on AC power loss" (or similar). Smaller brands sometimes leave it out.
- Watch the temperature during a multi-hour test.
- **Fan (checked 2026-12-07 on 001):** the fan speed cannot be read. Linux sees temperature and power sensors only, no fan sensor; the fan is controlled inside the computer's own hardware. Use the CPU temperature on the status page instead. The fan runs hard with *Flower — 3D study V5* (processor about 79°C) and goes quiet with the Marfa screen piece (processor about 50°C, graphics about 43°C).

Still needed: a multi-hour test with the health log (Section 11), a power-cut test of the BIOS power setting (the setting is "Auto Power On"), and a check of the monitor's resolution and refresh rate.

## 5. Optional remote information

If a unit is connected to the internet, it can report:
- Uptime
- Temperature
- Which piece is running
- A screenshot of what is on screen

How: a private network (Tailscale) plus a small status script. Tailscale is not set up yet. If a unit is offline, it reports nothing, and that is fine.

Today on Computer 1: remote login (SSH) is on, and the Mac reaches it through the travel router by name (`walhimer-studio-001.local`). A small health logger writes one line every 5 minutes (CPU and GPU temperature, graphics load, system load, Chrome processes and memory) to `~/art-logs/health.log` on the unit. The logger and the watchdog both came back by themselves after two restarts. A fresh machine answers nothing from another computer until remote login is turned on at the machine.

## 6. Swap every 2–3 years

1. Build a new unit from the golden image.
2. Ship it with a prepaid return label.
3. The owner swaps it in and sends the old unit back.
4. We wipe and destroy the old unit and keep a record (unit ID, date, method).

Open questions: who pays for hardware and shipping, and how long the owner has to send the old unit back.

## 7. Sales and the referral fee

- A smart contract can split the sale (for example 95% to the artist, 5% to the person who helped), pay resale royalties, and record ownership.
- The physical swap, return, and destruction cannot be enforced on-chain. They live in the written agreement.
- Plan: smart contract for the sale, split, royalties, and ownership. Written agreement for the physical rules, with its hash recorded in the contract.
- An offline unit cannot check who holds the token.
- Open question: which chain and marketplace.
- Get a lawyer to review the agreement and the referral arrangement before selling.

### Sales channels (decided 2026-11-13: do both)

1. **Sell directly from the website** (as with Marfa 2026). Full sale price, own the buyer list and the relationship. You handle payment, tax, shipping, and support.
2. **Also list on platforms** for reach (for example Blackdove, which was contacted; contact is most likely Marc Billings, founder and CEO, to be confirmed). Before agreeing, check each platform's terms for exclusivity, commission, and who owns the buyer list.

Reference for the agreement: Rafaël Rozendaal's public Art Website Sales Contract (artwebsitesalescontract.com). The owner keeps the work publicly accessible, may resell it on the same terms, and the artist keeps the copyright. He sold directly and through galleries. Useful model for the owner obligations in `artist-agreement-draft.md`. Have a lawyer review any wording borrowed from it.

### Market note: how many artists do this (estimate, 2026-11-13)

No official count exists. These are rough estimates from platform counts, not measurements. Wallet addresses are not people, and many artists appear on more than one platform.

| Tier | Who | Estimate |
|---|---|---|
| 1 | Anyone who has sold generative or creative-code work at least once | about 5,000–10,000 |
| 2 | Artists selling steadily, with a curated platform or gallery behind them | about 300–800 |
| 3 | Gallery-fair and museum level (Rozendaal, Kim Asendorf, Andreas Gysin, Leander Herzog) | about 30–100 |
| 4 | Artists selling a computer and screen running live work | about 50–200; far fewer with a swap-and-service model |

Basis: fxhash lists 4,458 artists (seeded.art); Art Blocks had 229 artists as of December 2022, 68 of them Curated (DAOBase); Verse 91 artists and Objkt 59 (bitVerse); Zero 10 at Art Basel 2026 had 20 exhibitors. Tier 4 is a guess from the comparables below; no count was found. fxhash new projects fell from 13,442 in 2022 to 471 in 2025 (bitVerse), so the active number is lower than the totals. Casey Reas says tens of thousands of people are active in generative art (a wider group than sellers). 54% of surveyed high-net-worth collectors hold at least one digital work (Art Basel and UBS 2026).

### Price ladder (plan, 2026-11-12)

Build a collector base first. Raise prices only as sales come in. A year or two before the top step.

| Step | What | Price (target) |
|---|---|---|
| 1 | Series editions (digital) | about $100–$200 |
| 2 | Plotter drawings with the digital file | about $300 |
| 3 | Individual LED modules (maybe) | about $750–$1,000 each |
| 4 | Monitor pieces (computer, screen, camera) | $500–$1,000 at first, rising over time |
| 5 | Full monitor pieces at the long-term target | up to $10,000 |
| 6 | Rooms and full installations (corporate lobby, museum permanent install) | first at about $20,000–$30,000, then $50,000–$100,000. A five-year plan. Separate contract (Section 9). |

Notes:
- The monitor pieces are promoted slowly over the next year. The golden-unit work continues in the background.
- Comparables checked on 2026-11-12 (token and gallery prices, not exact matches): Kim Asendorf's Monogrid and Rainbow Grid; Leander Herzog's Richter and Gerhard editions of 500, and Infinite (Botanical) Garden at $9,000 (Art Basel Zero 10, 2026); Andreas Gysin at $4,500 each; Feral File Art Computer plus Art Panel at $3,000 for hardware; Blackdove Digital Canvas at $12,300; Gazelli's Infinite Glimpses at $40,600; bitforms editions with computer and screen at $35,000–$52,000.
- Step 3 is tentative and the price is not decided.

## 8. Next steps

Updated 2026-11-13. The artwork runs live, in real time. No MP4s.

**Done**
- [x] Buy two USB drives (32 GB): one is the Mint installer, one (formatted exFAT, named IMAGES) is for the saved image and holds the pinned Chrome file
- [x] Download Linux Mint 22.3 (Cinnamon) and verify its checksum
- [x] Make the Linux installer on the Mac
- [x] Install Linux Mint on Computer 1, replacing Windows
- [x] Install Google Chrome 157.0.8103.78 and hold it so system updates cannot change it
- [x] Turn off screen blank, sleep, and the lock screen
- [x] Copy *Invisible Layer August 29* and the `three.min.js` file it loads to the unit, unchanged (checksums match the originals)
- [x] Start the piece full screen (Chrome kiosk mode) at login
- [x] Hide the mouse pointer after 1 second of inactivity
- [x] Test the heaviest piece (looks smooth; one possible glitch, unconfirmed)
- [x] Start a 5-minute health log
- [x] BIOS: "Auto Power On" set to "Power On" (not yet proven by a power-cut test)
- [x] Automatic login (no password prompt at startup)
- [x] Stop the keyring prompt: Chrome started with `--password-store=basic`, empty login keyring removed
- [x] Hide the Linux Mint welcome screen
- [x] Put the unit on the travel router so it stays reachable from the Mac after restarts (first by cable; on 2026-11-13 it was moved to the router's Wi-Fi)
- [x] Remove the hotel Wi-Fi from the unit (it had joined that network on its own) and save the travel router's Wi-Fi with priority, so it only uses the router (2026-11-13)
- [x] Status report taken 2026-11-13: up 11 h 37 min, no Chrome restarts, CPU max 74°C, graphics max 62°C, Chrome memory 1.7 GB to 2.0 GB over about 13 hours, screen at 1920×1080
- [x] Reboot test, twice: the unit logs in, the piece starts full screen with no prompts, the health log and watchdog restart, and the unit is reachable from the Mac
- [x] Watchdog (relaunch the piece if Chrome exits) added and enabled at login. Not tested by killing Chrome yet.
- [x] Memory use added to the health log, and the log starts at login (confirmed across a reboot)
- [x] On-unit status screen (2026-11-14): press Ctrl+Alt+S on the unit and a full-screen status page covers the artwork (the artwork keeps running underneath). Press it again to close; it also closes itself after 3 minutes. Confirmed working by Mark. The same page opens from the Mac at `http://<computer name>.local:8088/`.
- [x] Status report taken 2026-11-14 11:32 AM: up 1 day 12 h, no Chrome restarts, watchdog log empty, CPU max 74°C, graphics max 62°C, Chrome memory 1.7 GB to 2.0 GB (max 2.27 GB), health log with no gaps

**Next, on Computer 1**
- [ ] **Beeping:** find the source. Chrome (the piece) is the only thing sending audio, and the unit has no internal speaker. A 30-second mute test was run; the result was not reported. Confirm whether the beeping is part of the piece's sound. Added 2026-11-13: the beeping starts again when the Ethernet cable is plugged in (reported by Mark). Chrome was still the only audio source, not muted, with the system volume at 70%. Cause not found yet. Finding 2026-11-13: the beeping stopped when the Ethernet cable was unplugged (reported by Mark; letting it run to confirm). While the cable was plugged straight into the Mac, the unit's wired connection kept failing to get an address and retrying about every 45 seconds. Whether that retrying causes the beeping is not confirmed.
- [ ] **Sound at start (decided 2026-11-13: the artwork should start with sound).** The piece keeps its volume off until the first click, arrow key, or M or R key (read from the code; the file was not changed). After a power cut it starts silent. This needs an edit to the artwork. Do it later, only with `AUTHORIZE EDIT @<path>: <exact change>`, and check each piece on the units for the same behavior.
- [ ] **Power-cut test:** unplug for 10 seconds, plug back in, confirm it starts by itself. This proves the BIOS setting.
- [ ] Check that HDMI sound is present after a cold start with the monitor (see Section 11 lessons)
- [ ] Run for several hours (ideally a 48–72 hour soak test) and read the health log
- [ ] Test the watchdog by quitting Chrome
- [ ] Change the password from the simple temporary one before copying the image
- [ ] Decide whether an optional nightly restart is needed. Check first whether a restart resets anything inside the piece. Read the health log over a day or two to see whether Chrome's memory keeps growing.
- [ ] Check the monitor's resolution and refresh rate. 2026-11-13: the unit runs this monitor at 1920×1080, 60 Hz. Confirm what the shipping monitor does.
- [x] Set up SSH keys from the Mac to the unit (no typed passwords). Done on 001, 002 and 003 (2026-12-07).
- [ ] Test the OAK machine learning camera on this unit (install the software, confirm it works offline). If it works, it goes into the golden image. The piece would need an authorized edit to react to it.
- [x] Save the golden copy to the purple drive (2026-12-07). The white drive is the Mint installer. See Section 11, "Golden copy".
- [x] Set up Computer 2 and Computer 3 from 001: own name each, router 5 GHz Wi-Fi saved on each (2026-12-07)
- [ ] Reserve each computer's address in the travel router, so the numeric address never changes (names already work through `.local`)
- [ ] Prove the purple drive by building a unit from it alone (`setup-new-unit.sh` has not been run on a new computer yet)
- [ ] Save the golden copy again whenever 001 changes (new artwork, new tools)

**Future: fleet dashboard** (not started; build when more units are out)
- [ ] One dashboard on the MacBook showing every computer at a glance: online or offline, which piece is running, uptime, CPU and GPU temperature, memory, last health-log line, and an alert when a unit stops reporting or runs hot. Today there are three computers. It gets hard to watch by hand once units are sold.
- [ ] Fields per unit (Mark): computer name, location, specifications, when it went online, whether it is running well, health, the owner, the artwork title, and the series name.
- [ ] Fields to consider adding: artwork and edition number, last time it was seen, last restart, how long it has been up, Chrome memory, disk space left, whether the screen is connected (and its resolution), whether sound is on, which Wi-Fi or cable it uses, software or image version, ship date and swap due date, owner contact, service notes, camera status, and alert limits (for example temperature or silence for more than an hour).
- [ ] Starting point (2026-11-14): every unit already serves its own status page with a data feed at `http://<computer name>.local:8088/data` (the same numbers as the on-unit status screen). The Mac dashboard can read that feed from each unit instead of logging in over SSH. Add the computer name, location, owner, artwork title, and series name to the feed or to the dashboard's own unit list.
- [ ] Needs first: SSH keys from the Mac to every unit (no typed passwords), a unit list with each name and artwork (Section 11), and a reliable network path to each unit (see Section 10). Units sold offline report nothing, and that is fine.

**Multiple artworks on a unit (internal testing tool)** (idea from Mark, 2026-11-14; built on Computer 1 the same day, live switching not yet tested)
- [x] Purpose: test several artworks on one computer, replacing the Amazon digital signage stick and AbleSign. Works offline. Each shipped unit still runs one artwork.
- [x] Built into the unit's status page (Section 11, "Artwork player"): a list of the artworks on the unit, "Play only this", "Rotate through all", an "in rotation" checkbox per piece, and how long each plays. Works on the unit's screen (Ctrl+Alt+S) and from the Mac at the unit's `.local:8088` address.
- [x] Control needs a PIN. Reading the status does not. The PIN is in `~/art-tools/pin.txt` on each unit (not written here).
- [ ] **Test it:** copy a second artwork into its own folder under `~/art/` on Computer 1 (with any files it loads), open the status page, press "Play only this", then try "Rotate through all". Report what happens, including the black gap between pieces.
- [ ] Change the PIN from the temporary one before copying the image, and decide whether each unit gets its own.
- [ ] Switching closes Chrome and relaunches it with the next artwork, so each piece starts clean and memory resets. Expect a second or two of black between pieces. Not seamless.
- [ ] Order: finish Computers 2 and 3 as single-artwork units first, prove the single piece (power-cut and soak tests), then use the player on them.
- [ ] Later, if a collector buys two pieces (Mark's idea): put the second artwork on the same unit instead of sending a second computer. Settle first: default is rotation or the collector's choice; price of the second piece (no hardware cost); each artwork keeps its own edition number and the 5% referral; how the second piece reaches an offline unit (USB stick or visit); both pieces move to the new unit at each swap; the dashboard's artwork title becomes a list per unit; the agreement wording.
- [ ] Every artwork added needs the sound-at-start edit (see Next, on Computer 1), each with its own `AUTHORIZE EDIT`.

**Future: benchmark list** (idea from Mark, 2026-11-13)
- [ ] Build a list of the top 100 artists working with real-time generative or creative-code work (start with Rozendaal, Kim Asendorf, Andreas Gysin, Leander Herzog), then compare Mark's work against theirs.
- [ ] Suggested columns: artist, what they sell (real-time, still, plotter, hardware unit), edition sizes, price range, where they sell (own site, platform, gallery), exhibitions, last 12 months of activity, whether they sell a computer and screen. Keep a short note on what each does well.
- [ ] Mark's stated difference: real-time work sold with its own computer and screen, kept running by a service plan, rather than a file sold through a platform. Real-time alone is not rare among top artists, so lead with the whole package.

**Decisions**
- [ ] Choose the monitor model
- [ ] Decide the swap rules: years between swaps, who pays, time allowed to return the old unit
- [ ] Choose a chain and marketplace for the sale and the 5% split
- [ ] Set edition sizes and prices for the first works

**After the first unit works**
- [x] Build a second unit from the image and confirm it matches the first (002 and 003, 2026-12-07)
- [ ] Fill in the remaining blanks in this README
- [ ] Lawyer review of the agreement and the referral arrangement
- [ ] Sell one to three units before building more

## 9. Business checklist

Added 2026-11-11. General checklist, not legal or tax advice.

- [ ] **Edition rules.** Edition size and numbering for each work. What "the artwork" is (code, file, or unit). Whether the plotter drawing, digital file, and screen sell as one bundle or separately. One price list, the same across channels.
- [ ] **Certificates.** One per sale: title, edition number, seed, unit ID, file checksum. The plotter drawing and its digital file name the same seed.
- [ ] **Gallery and dealer terms.** Commission and consignment terms in writing.
- [ ] **Business basics.** Sales tax or VAT, shipping insurance, customs for international shipments, returns and warranty policy, liability insurance.
- [ ] **Spare stock.** A few built units and spare monitors.
- [ ] **Display consistency.** Same monitor model, locked brightness and color settings, specified in the agreement.
- [ ] **Backups.** Source, golden image, and edition records in three places, one off-site.
- [ ] **Documentation for each piece.** Photos or video of it running, an install sheet, a one-page statement.
- [ ] **Plotter drawing details.** Archival paper and ink, signature and edition number, record of plot settings.
- [ ] **Rooms and full installations.** Separate contract: deposit and milestone payments, site requirements (power, ventilation, wall size), who installs, who services it afterward.
- [ ] **Pace.** Sell one to three units before building many.

## 10. Network notes

- A direct Ethernet cable between two computers has no router to give out addresses, which is why the first attempts failed. Internet Sharing was unavailable on the Mac.
- A fresh Windows machine answers no pings and has no open ports. A fresh Linux Mint install has no remote login until `openssh-server` is installed.
- Once Mint was installed and the unit joined the Wi-Fi network, it could be reached from the Mac over SSH.
- After the first restart with automatic login, the unit stopped being reachable: it was cabled straight to the Mac, with nothing to hand out addresses. The unit shows no Wi-Fi networks and its Wi-Fi card is not connected, so it is used wired.
- **2026-11-13: the unit had joined the hotel's Wi-Fi on its own.** Its Wi-Fi card had a saved open hotel network (probably saved during the Mint install) and joined it at every start, so the Mac (on the travel router) could not see it. Fixed by saving the travel router's Wi-Fi with priority and deleting the hotel network from that unit. A cloned unit carries whatever Wi-Fi is saved on the golden image, so check this before cloning. Do not put Wi-Fi passwords in this repo.
- **Fix: a travel router.** The unit's Ethernet cable goes into a LAN port on the travel router, and the Mac joins the router's network. Both get addresses automatically, and the unit is found by name (`walhimer-studio-001.local`). Keep the travel router plugged in. Each cloned unit should get its own name.
- **2026-12-07: all three computers on the 5 GHz network.** 001, 002 and 003 use the travel router's 5 GHz Wi-Fi (GL-MT3000-fb7-5G). 001 also keeps the 2.4 GHz network (GL-MT3000-fb7) saved at lower priority as a fallback. Switching a unit's Wi-Fi over SSH drops the session mid-change; start the switch in the background on the unit so it finishes on its own. The 5 GHz password was copied from 002's saved connection rather than typed.
- **Chrome on the Mac could not open the status pages (2026-12-07)** while other apps could. Quitting Chrome fully (Cmd+Q) and reopening it, with updates pending, fixed it.
- Do not store the unit's password, address, or hardware (MAC) address in this repo.
- For a sold unit that stays offline, none of this applies. Updates mean shipping a new unit.

## 11. Computer 1 (golden unit) build record, 2026-11-12

Name: `walhimer-studio-001`. Login name: `mark`.

| Item | Detail |
|---|---|
| OS | Linux Mint 22.3 "Zena" (Cinnamon), installed from USB, no LVM, no disk encryption (so it can start unattended) |
| Browser | Google Chrome 157.0.8103.78, held with `apt-mark hold` |
| Piece | `invisible-layer-august-29-2026.html` from `sketches/invisible-layer/`, unchanged |
| Library it loads | `three.min.js` from `sketches/loop-snippets/js/`, unchanged |
| Location on the unit | `~/art/invisible-layer/` and `~/art/loop-snippets/js/` (the relative path `../loop-snippets/js/three.min.js` still resolves) |
| Login | Automatic, through LightDM (`/etc/lightdm/lightdm.conf.d/60-autologin.conf`). Confirmed after a restart. |
| Start at login | `~/.config/autostart/walhimer-art.desktop`, Chrome with `--kiosk`, `--autoplay-policy=no-user-gesture-required`, `--password-store=basic`, and the piece's file path. The watchdog uses the same flags. |
| Keyring | The login keyring file was removed and Chrome does not use it (`--password-store=basic`), so there is no unlock prompt at startup. |
| Welcome screen | Mint's welcome screen is hidden (`~/.config/autostart/mintwelcome.desktop` with `Hidden=true`). |
| Network | Travel router's 5 GHz Wi-Fi (GL-MT3000-fb7-5G) since 2026-12-07, with the 2.4 GHz network kept as a lower-priority fallback (the hotel network was deleted from the unit). Reached from the Mac by name, with key login. See Section 10. |
| Power settings | Screen blank off, sleep off, screensaver off, lock off |
| Pointer | `unclutter` hides it after 1 second without movement. Moving the mouse brings it back. |
| Health log | `~/art-logs/health.log`, one line every 5 minutes: uptime, CPU and GPU temperature, graphics load, system load, Chrome process count, Chrome memory, total memory used. Runs as a user service (`art-health`), enabled at login. Script in `~/art-tools/health-log.sh`. |
| Watchdog | User service `art-watchdog`, enabled at login. Waits 90 seconds after login, then checks every 30 seconds that Chrome is running and relaunches the piece if it is not. Logs to `~/art-logs/watchdog.log`. To stop it (for example, to quit the piece on purpose): `systemctl --user stop art-watchdog`. Script in `~/art-tools/art-watchdog.sh`. |
| Status screen | Added 2026-11-14. A small web page served by the unit itself (user service `art-status`, port 8088, script `~/art-tools/status-server.py`). It shows: running well or the problem, artwork running time, uptime, watchdog restarts, CPU and GPU temperature, Chrome memory, memory, disk, Wi-Fi and signal, address, services, sound muted, and the last health-log lines. It refreshes every 5 seconds. The shortcut Ctrl+Alt+S (a Linux Mint custom keyboard shortcut) runs `~/art-tools/status-toggle.sh`, which opens or closes the page in a separate Firefox kiosk window (own profile `~/.status-firefox`), so Chrome, the watchdog, and the health numbers are not affected. It closes itself after 3 minutes and ignores repeat key presses within 2 seconds. Calls are logged to `~/art-logs/status-toggle.log`. |
| Artwork player | Added 2026-11-14. Any `.html` file in `~/art/*.html` or `~/art/*/*.html` shows up on the status page as an artwork (the folder `loop-snippets` holds shared files, not an artwork). User service `art-player` (`~/art-tools/art-player.py`) plays the current artwork and, in rotate mode, moves to the next one after the chosen time. **A switch (changed 2026-11-14, no more desktop flash):** the next artwork starts in its own separate Chrome (two alternating settings folders, `~/.art-chrome-A` and `~/.art-chrome-B`), its full-screen window comes up over the old one, and only then does the old Chrome close, so the Linux Mint desktop never shows between artworks. Each switch is still a clean start (memory drops back). Measured on 2026-11-14 over four switches: zero moments with no artwork window, and it settles at one window and one Chrome. If the new window does not appear, the player falls back to closing and restarting Chrome (that one shows the desktop for about 3 seconds). The status screen closes at each switch. **New seed every time:** `{random}` in an artwork's settings becomes a fresh random seed at every launch, the same effect as pressing N. Set for both pieces (`seed={random}`). Each launch is written to `~/art-logs/launch.log`, seed included. The watchdog, login startup, and player all start Chrome through `art-launch.sh`, which now also uses these settings folders. State is in `~/art-tools/player-state.json` (mode, current artwork, seconds, pieces left out of rotation). One launcher, `~/art-tools/art-launch.sh`, starts the artwork with the same Chrome flags as before; login autostart, the watchdog, and the player all use it, so the watchdog now relaunches whichever artwork is current. The watchdog waits while the player is switching (`/tmp/art-switching`). Changes are logged to `~/art-logs/player.log`. A copy of the old files is in `~/art-tools/backup-before-player/`. The page and the control API are in `~/art-tools/status-server.py` and `~/art-tools/art_state.py`. Artwork files are never edited. Live switching and rotation were tested by Mark on 2026-11-14 and worked: the player closed Chrome and started the next artwork about every 40 seconds with a 30-second rotation, the watchdog stayed out of the way (its log stayed empty), and each switch wrote its health-log lines. **Address settings per artwork (added 2026-11-14):** the state file has a `params` list that gives an artwork its own address settings, and the launcher adds them after the file name. *Make areas image* (`curved-marks/curved-marks-5.html`) is set to `format=landscape&seconds=60&seed={random}`: 3840×2160, with the picture building over 60 seconds, then stopping on the finished picture (it does not loop). Without `seconds=` it is a still. The status page shows "opens with ?…" under such an artwork. There is no on-screen way to edit the settings yet. Remember that a rotation time shorter than the build (30 seconds against 60) cuts the animation off. **Artworks on Computer 1 as of 2026-11-14** (all copied unchanged, checksums matched): *Invisible Layer August-29-2026*; *Make areas image* (`curved-marks-5`); *Box toward moiré* (`sketches/invisible-layer/box-toward-moire.html`, loads the shared `~/art/loop-snippets/js/three.min.js`, `seed={random}`); *Flower — 3D study V5* (`sketches/bloom/seeded-flower-v5.html` plus `~/art/js/three-0.170.0.module.js` and `~/art/js/three-0.170.0-jsm/controls/OrbitControls.js`, `format=landscape&seed={random}`); *Invisible Layer — Marfa 2026 — screen* (`sketches/marfa-2026/marfa-2026-screen.html`, `seed={random}`); and *Chutes — study mockup* (`sketches/loop-snippets/raster-spektrum-study-webgl.html` plus its embedded-image file `centered-924-data.js`; the page reads no address settings, so none are set). **Module pages need a Chrome flag:** the flower page loads Three.js as modules, which Chrome blocks from `file://` pages. A headless test on the unit showed the page does not start without it and does start with `--allow-file-access-from-files`, so the launcher now passes that flag (affects only pages opened from files). Lesson: when adding an artwork, check what it loads (scripts, modules, data files, relative paths) and copy those too, keeping the folder layout. |
| Run history | Added 2026-11-14. When the artwork changes, the data from the previous artwork is kept. Every health-log line now ends with `art=<artwork>` (old lines, from before artworks were named, count as Invisible Layer, the only piece that had run). The player writes one extra health-log line when an artwork ends and one when the next one starts, so even a short run has its own numbers. `~/art-tools/running.txt` names the artwork that is playing. The status page builds a "Run history" table from the log: artwork, started, ended (or running now), length, CPU max, graphics max, Chrome memory at start, end and maximum, and watchdog restarts, plus a total run time per artwork. A new run starts when the artwork changes, the unit restarts, or the log has a gap longer than 15 minutes. `~/art-logs/health.log` is never trimmed (about 288 lines a day). Computed 2026-11-14: Invisible Layer has run 1 day 13 hours since the last restart (about 1 day 15 hours in total), Chrome memory 1.6 GB to 2.1 GB, maximum 2.27 GB. A backup of the old files and the log is in `~/art-tools/backup-before-history/`. |
| Sound | Chrome sends audio to the monitor over HDMI (system volume 70%, not muted). The piece itself keeps sound off until the first click, arrow key, or M or R key. |
| Not done yet | Power-cut test (BIOS setting), beeping source, sound at start (decided; needs an authorized artwork edit), soak test, watchdog kill test, password and PIN change |

### Golden copy (purple drive), saved 2026-12-07

Two USB drives: **white** is the Linux Mint installer, **purple** (exFAT, named `IMAGES`) is the golden copy of 001. It is a copy of 001's setup, not a full disk image; Mint itself comes from the white drive.

| On the purple drive | What it is |
|---|---|
| `golden-001/setup.tar.gz` | `~/art` (artworks), `~/art-tools` (backups left out), `~/.config/systemd/user` (the four art services), `~/.config/autostart`, `~/.status-firefox`, the health-log script, and the autologin file |
| `golden-001/desktop-settings.dconf` | Desktop settings: power, sleep, lock, Ctrl+Alt+S shortcut |
| `golden-001/google-chrome-stable_157.0.8103.78-1_amd64.deb` | The pinned Chrome |
| `golden-001/SHA256SUMS` | Checksums; the script checks them before using anything |
| `setup-new-unit.sh` | Builds a new computer from the drive alone (001 can be off) |
| `README.txt` | These steps, on the drive |

To build a new computer:
1. Install Linux Mint from the white drive (user `mark`, automatic login on).
2. Join the GL-MT3000-fb7-5G Wi-Fi.
3. On the new computer: `sudo apt update && sudo apt install openssh-server`
4. On the Mac, with the purple drive plugged in: `/Volumes/IMAGES/setup-new-unit.sh <address> walhimer-studio-00N`

The script adds the Mac's key, copies and unpacks the setup, loads the desktop settings, removes the login keyring, enables the art services, then (with the new computer's password) sets the name, installs `unclutter`, `lm-sensors`, `wmctrl`, `curl` and the pinned Chrome, holds Chrome, installs autologin, and restarts. The drive holds no passwords or Wi-Fi keys. It does hold the PIN file, so new units share 001's PIN until it is changed. Save the copy again whenever 001 changes.

003 was built the same way from the live 001 (`setup-003-from-001.sh`, run from the Mac on 2026-12-07). The drive script itself has not yet been run on a new computer.

**Lessons from this build**
- The repo's shell guard blocks any command that looks like a write while it mentions a path under `sketches/`, even when it only reads from there and writes to another computer. Copying to the unit worked once the two source files were listed in `.cursor/ALLOW_EDIT`. Remove those two lines from `ALLOW_EDIT` afterward.
- Finder on a Mac cannot open `sftp://` addresses. Use a USB drive or the command line.
- **Automatic login does not unlock the login keyring.** Chrome then asks for a password at every start. Starting Chrome with `--password-store=basic` and removing the empty keyring fixed it.
- **Mint shows a welcome screen on first login.** It sat in front of the piece until it was hidden.
- **A direct cable to the Mac is not a network.** Use a router (Section 10).
- **A new Linux Mint keyboard shortcut set from a remote shell did not work until the desktop shell was restarted** (`cinnamon --replace`). The artwork kept running during the restart. Check this on Computers 2 and 3. If the image is copied after the shortcut works, it should carry over; confirm it.
- **Firefox needs its profile folder to exist** (`~/.status-firefox`) or it opens a "Profile Missing" window instead of the page.
- Remote commands with a typed-in password are flagged by Cursor's automatic review and need a one-time approval each. Set up SSH keys from the Mac before managing several units. (Done for all three, 2026-12-07.)
- **A fresh Mint install names itself after the hardware** (003 came up as `mark-GT103`). Set the name with `hostnamectl` and restart `avahi-daemon` so the `.local` name works. `setup-new-unit.sh` now sets the name.
- **When a unit's `.local` name is new to the Mac,** SSH refuses it until the host key is accepted, even if the numeric address was already known. Compare the key, then accept it once.
- Keep each remote step short. The Wi-Fi link to the unit was slow at times (about half a second per ping).
- **HDMI sound can be missing at startup.** The unit played no sound at first, although Chrome was sending audio and nothing was muted (the system volume was 40%, raised to 70%). Turning the monitor off and on fixed it. The computer and the TV agree on audio when they connect, and it can drop if the TV is off or on another input at that moment. Check this in the reboot test: restart the computer and the monitor together and see whether sound returns by itself. If it doesn't, try another HDMI port or cable first.

## 12. Benchmark draft and what differentiates Mark (draft, 2026-11-13)

### Draft top 20 to benchmark against

Selected for relevance to this project (real-time or code-based work, screens and hardware, direct or gallery sales), not as a ranking. Facts come from public pages found on 2026-11-13. "Not found" means not researched or not published, not that it does not exist. Revise the list freely.

| # | Artist | What they sell | Price evidence found |
|---|---|---|---|
| 1 | John Gerrard | Real-time simulations (STANDARD, 2022) | $500,000 edition, Zero 10 Basel 2026 |
| 2 | Refik Anadol | AI data paintings, screen and hardware editions | ISS Dreams: edition of 5 plus 2 APs, sold with a screen and hardware at Christie's; price not found |
| 3 | Rafael Lozano-Hemmer | Interactive installations | $180,000 (Pulse Agglomerate, Zero 10 2026) |
| 4 | Zach Lieberman | 60-second generative video works sold with LED screens | $15,000 each with a 33" screen; $9,500 for a 2024 piece with screen (Feb 2026) |
| 5 | Andreas Gysin | Real-time JavaScript/WebGL editions, digital and physical LED displays, on-chain work | Meltdown: 16 sold at $4,500 each (Zero 10 2026); LED display $2,925; other works $2,200–$18,000 |
| 6 | Leander Herzog | Real-time generative work, editions of 256–500 | Infinite (Botanical) Garden $9,000 (Zero 10 2026); fxhash editions at low prices |
| 7 | Kim Asendorf | Real-time animations on-chain (Monogrid, Rainbow Grid, Cargo) | Rainbow Grid top sale $16,455; 2,656 sales all time, $3.6M total volume |
| 8 | Rafaël Rozendaal | Browser-based websites sold with a public contract | $6,000 (2014 fair); $3,500 at Phillips (2013) |
| 9 | Harm van den Dorpel | Generative software animation | Not found |
| 10 | William Mapan | Art Blocks projects, oil paintings, plotter drawings with digital attached | Plotter drawings with digital files about €3,000; paintings €28,000–€80,000 (Zero 10 2026) |
| 11 | Tyler Hobbs | Art Blocks (Fidenza and others) | $194M total volume; Fidenza floor about $31,300 |
| 12 | Dmitri Cherniak | Art Blocks (Ringers) | $102M total volume; Ringers market value about $17M |
| 13 | Matt DesLauriers | Art Blocks (Meridian, Subscapes) | $98.9M total volume |
| 14 | Casey Reas | Processing co-creator; Art Blocks and others | 5,562 sales all time; average recent sale $398 |
| 15 | Mario Klingemann | Machine learning and generative work | Not researched |
| 16 | Matt Kane | Art Blocks and others (Gazers) | $28.2M total volume |
| 17 | Emily Xie | Art Blocks (Memories of Qilin) | $14.5M total volume |
| 18 | Monica Rizzolli | Art Blocks | $53.2M total volume |
| 19 | Jan Robert Leegte | Screen and print work | Orbits series $2,500–$6,000; pigment prints €4,800 (Zero 10 2026) |
| 20 | Aziza Kadyri | Interactive screen and textile installations | $23,000 (eastcontemporary, Zero 10 2026) |

Sources: CryptoArtAnalytics (market data, 14 Oct – 13 Nov 2026); Art Basel Zero 10 reports and The Art Journal (June 2026); 24 Hours of Art; TENDER; Verse (Gysin and Vanetti, Materialized); Christie's; Art Newspaper and Vice (Rozendaal); Grail Capital Q1 2026. Market data for 2026 shows digital art sales down sharply in the last 30 days and generative collections down year to date, while museum recognition is rising.

Suggested next step: add columns for edition sizes, exhibitions, last 12 months of activity, and notes on what each does well. Keep it short at first.

### Second benchmark: institutional ranking (Contemporary Art Issue, added 2026-11-13)

Source: "Top 20 Most Famous Digital Artists Today," Contemporary Art Issue (published April 2024, updated April 2025), https://www.contemporaryartissue.com/top-20-most-famous-digital-artists-today/. It ranks artists with the Artfacts algorithm, which measures career facts such as institutional exhibitions, not sales. It only counts artists whose final work is digital. The article says NFT-era names such as Beeple did not make the list. Only two names overlap with the code-based list above (Gerrard and Anadol), so this is a different group: museum and installation careers. It is the better benchmark for the full-installation goal (lobbies, museum permanent installs).

1 Refik Anadol; 2 John Gerrard; 3 Louisa Clement; 4 Daniel García Andújar; 5 Tishan Hsu; 6 Tim Berresheim; 7 Charlotte Johannesson; 8 Banz & Bowinkel; 9 Justine Emard; 10 Tamiko Thiel; 11 teamLab; 12 Semiconductor; 13 Claudia Larcher; 14 UBERMORGEN; 15 Marina Zurkow; 16 Lillian F. Schwartz; 17 Ryoichi Kurokawa; 18 Miguel Chevalier; 19 Alex May; 20 Stepan Ryabchenko.

Closest to this project, from the article's own descriptions: Gerrard (real-time simulations), Anadol (live data and AI sculptures, immersive installations), Marina Zurkow (a bitforms edition listed as custom software, computer, and screen or projector, edition of 5 plus 1 AP), Miguel Chevalier (generative and interactive work on LED and LCD screens, large commissions), teamLab (permanent installations in museums), Semiconductor, and Alex May (generative and interactive installations). Most others work in video, VR, photography, or sculpture. Prices are not given in the article.

### Third benchmark: artists at Art Basel Zero 10, Basel 2026 (added 2026-11-13)

Basel edition only (June 16–21, 2026; third edition of Zero 10 overall, after Miami Beach and Hong Kong, which are not covered here). Curated by Trevor Paglen and Eli Scheinman; 20 exhibitors, 16 presentations. Names come from the Art Basel press release and the 100 collectors walk-through (links in Section 13). The 100 collectors piece names 16 stops; HEK and ArtMeta each show several artists.

| Presentation (gallery) | Artists |
|---|---|
| Fellowship | John Gerrard |
| eastcontemporary | Aziza Kadyri |
| Asprey Studio | 0xDEAFBEEF (Tyler de Witt) |
| Hauser & Wirth | Avery Singer |
| Max Estrella and bitforms gallery | Rafael Lozano-Hemmer |
| Interface Gallery and Galerie Oniris | Vera Molnár |
| Nguyen Wahed | Andreas Gysin, Leander Herzog |
| Almine Rech | Ryoji Ikeda |
| ArtMeta (70-year survey, 100 works) | Ben Laposky, Mary Ellen Bute, Desmond Paul Henry, Ken Knowlton and Leon Harmon, Charles Csuri, Frieder Nake, Gottfried Jäger, Rebecca Allen, Larry Cuba, William Latham, Eduardo Kac, George Legrady, John Maeda, Nancy Burson, Botto, Memo Akten and Katie Hofstadter, Primavera De Filippi, DADA, Mitchell F. Chan, and others |
| Gazelli Art House | Harold Cohen (AARON) |
| OFFICE IMPART and Upstream Gallery | Jan Robert Leegte |
| Sprüth Magers | Andreas Gursky |
| Art Blocks | William Mapan |
| Esther Schipper and Andrew Kreps | Hito Steyerl |
| Marian Goodman | Agnieszka Kurant |
| HEK (non-selling) | !Mediengruppe Bitnik, etoy, JODI, UBERMORGEN, Studer/van den Berg |

Women among these: Vera Molnár, Aziza Kadyri, Avery Singer, Hito Steyerl, Agnieszka Kurant, and, in the ArtMeta survey, Mary Ellen Bute, Rebecca Allen, Nancy Burson, Katie Hofstadter, and Primavera De Filippi. Auriea Harvey spoke on a Conversations panel. (Mark asked for the name of an artist at Zero 10 he could not recall; confirmed 2026-11-13 as Sougwen Chung, who showed at the Hong Kong edition, see below.)

Closest to this project's approach (real-time or code-based work): John Gerrard, Andreas Gysin, Leander Herzog, William Mapan, Rafael Lozano-Hemmer, Harold Cohen, Vera Molnár. Reported sales and prices are in the draft top 20 table above.

### Zero 10, Art Basel Hong Kong, March 27–29, 2026 (added 2026-11-13)

Source: Art Basel, "Zero 10's Asian debut brings technology-forward art to a switched-on region" (March 16, 2026; link in Section 13). Curator Eli Scheinman said this edition has more "wholly digital artworks," including large LED-based installations and interactive works that run in real time. Artists named in the article:

| Presentation | Artist and work |
|---|---|
| Fellowship and ARTXCODE | Sougwen Chung, RECURSIONS (2026): a 10-meter scroll completed live at the fair using biometric signals, ink systems, and custom brainwave interfaces. The article refers to Chung as "they." |
| Office Impart | Jonas Lund, Network Maintenance (2025): six wall-mounted sculptures with working display screens and button controls, each a node in a connected network |
| Onkaos | Robert Alice, SEAL (2026): links blockchain verification to collector seals. Alice was the first artist to auction an NFT with a major auction house (Christie's New York, October 2020). |
| Nguyen Wahed | Kim Asendorf, PXL Duo Pod (2026): interactive installation where viewers' economic choices have immediate effects within blockchain-based systems |
| BottoDAO | Botto, an autonomous artist created in 2021 by Mario Klingemann and the software collective ElevenYellow |
| Art Blocks, AOTM gallery | Digital-native platforms continuing from Miami Beach (artists not named in the article) |

Related: Zero 10 launched at Art Basel Miami Beach in December 2025 (the Beeple robot dogs). Miami Beach exhibitors are not listed here yet. Asendorf's Hong Kong work shows an active collector market in Asia for interactive, screen-based and code-based work, and a gallery (Nguyen Wahed) that also represents Gysin and Herzog.

### What differentiates Mark (draft summary)

1. **Live, real-time animation, not a file.** The work is generated on the machine every time. It is not a JPEG, and not a recording. (Real-time alone is not rare at the top: Asendorf, Herzog, Gysin and Gerrard all make real-time work. The difference is the whole package below.)
2. **The work, the computer, and the screen are one object, running offline.** The owner does not depend on a platform, a server, or an internet connection to see the work. Other artists do sell screen or hardware editions (Gysin's LED displays, Lieberman's video works with LED screens, Anadol's edition with screen and hardware), but those are mostly video or fixed-display works.
3. **A planned service life.** A replacement computer every 2–3 years, with the old one returned and destroyed, keeps the live work running for the long term. No other artist offering this was found; that does not prove there is none.
4. **Direct sales plus platforms.** Sold from the artist's own website, with the buyer list owned by the artist, and also listed on platforms for reach. This reduces dependence on any one platform (platforms close and fashions change).
5. **A ladder of price points.** Series editions, plotter drawings sold with the digital file, LED modules (maybe), the monitor piece, then full installations. One system, many entry points.
6. **Camera interactivity (in development).** A machine learning camera is being tested for interactive units.
7. **Installation know-how.** Mark's museum planning background supports the route to lobbies and permanent museum installs.

Where this is not yet different: emerging artist status and price level. The work is early in the ladder above, and the collector list is still being built.

## 13. References (links)

General and benchmark
- AI Artists, "Generative Art and Design" (overview, examples, software): https://aiartists.org/generative-art-design
- Contemporary Art Issue, "Top 20 Most Famous Digital Artists Today": https://www.contemporaryartissue.com/top-20-most-famous-digital-artists-today/
- bitVerse, platforms and artists: https://bitverse.art/platforms
- seeded.art, fxhash artists: https://seeded.art/artists
- DAOBase, Art Blocks data (Dec 2022): https://medium.com/@daobase_ai/dive-into-art-blocks-from-a-data-perspective-5890e8edab3e
- CryptoArtAnalytics, market data: https://www.cryptoartanalytics.io/
- Grail Capital, Q1 2026 digital art update: https://grailcap.substack.com/p/grail-capital-q1-2026-digital-art
- Casey Reas interview (OpenSea): https://opensea.io/blog/articles/live-from-marfa-in-conversation-with-casey-reas

Art Basel Zero 10, Basel 2026
- Art Basel, curators and exhibitors announcement: https://www.artbasel.com/stories/art-basel-announces-artist-trevor-paglen-as-curator-of-zero-10-at-art-basel-s-inaugural-edition-in-switzerland-alongside-eli-scheinman
- Art Basel, Zero 10 page: https://www.artbasel.com/zero-10
- Art Basel, Zero 10 Hong Kong 2026 (Asia debut): https://www.artbasel.com/stories/zero-10-asia-artists-technology-art-basel-hong-kong
- Art Basel, art market report on digital sales: https://www.artbasel.com/stories/art-basel-2026-digital-art-collectors-zero-10
- 100 collectors, walk-through of all 16 presentations: https://www.100collectors.art/info/articles/walk-with-us---inside-zero-10-digital-sector-at-art-basel-basel-2026
- The Art Journal, Zero 10 report: https://www.theartjournal.com/articles/zero-10-returns-to-basel-with-a-museum-not-a-marketplace
- 24 Hours of Art, June 20, 2026 (Gysin sales): https://24hours.art/p/24-hours-of-art-june-20-2026
- 24 Hours of Art, February 27, 2026 (Lieberman sale): https://24hours.art/p/24-hours-of-art-february-27-2026
- Right Click Save, William Mapan at Zero 10: https://www.rightclicksave.com/article/landscapes-of-the-mind-william-mapan-interview-paysages-plausibles-art-basel-zero-10

Artists and prices
- Kim Asendorf, Monogrid: https://monogrid.xyz/
- Kim Asendorf, Rainbow Grid (Verse): https://verse.works/series/rainbow-grid-by-kim-asendorf
- Kim Asendorf interview (Right Click Save): https://www.rightclicksave.com/article/the-interview-kim-asendorf-generative-art-digital-art
- Leander Herzog, Richter (TENDER): https://tender.art/project/richter
- Leander Herzog, Gerhard (TENDER): https://tender.art/project/gerhard
- Andreas Gysin and Sidi Vanetti, Materialized (Verse): https://verse.works/exhibitions/materialized
- Zach Lieberman at Untitled Art (TENDER): https://insights.tender.art/p/dimensionality
- Refik Anadol, ISS Dreams (Christie's): https://onlineonly.christies.com/s/augmented-intelligence/refik-anadol-b-1985-6/249742
- Rafaël Rozendaal, Art Website Sales Contract: https://artwebsitesalescontract.com/
- Rafaël Rozendaal, Art Newspaper: https://www.theartnewspaper.com/2014/06/01/collectors-net-website-art-by-rafael-rozendaal

Platforms and hardware comparables
- Feral File Art Computer: https://store.feralfile.com/products/art-computer
- Feral File Art Panel: https://store.feralfile.com/products/art-panel
- Blackdove Digital Canvas: https://shop.blackdove.com/products/blackdove-generative-media-player
- Blackdove founder Marc Billings: https://marcbillings.com/
- Gazelli Art House, Infinite Glimpses: https://art.gazelliarthouse.com/products/infinite-glimpses
- bitforms gallery proposal PDF: https://www.bitforms.art/wp-content/uploads/2026/03/bitforms_ABHK.pdf
