# 1.5 Meters — Asymmetric OR Co-op Game

**1.5 Meters** is a browser-based, two-device asymmetric co-op communication game inspired by Team FRIENDS' clinical research on sterile back-table instrument assembly during femoral neck fracture surgeries.

Designed for two laptops on the same room setup (with verbal communication in person and no built-in voice chat), one player acts as the **Scrub Nurse** inside the sterile field while the second player acts as the **Vendor Clinical Representative** standing behind the 1.5-meter sterile barrier.

---

## Clinical Background & Problem Context

During femoral neck fracture procedures (hemiarthroplasty and total hip arthroplasty), operative efficiency depends heavily on a scrub nurse identifying, assembling, and handing off modular surgical instruments from the sterile back table under time pressure.

Drawing from Team FRIENDS' research (**24 stakeholder interviews**, **National Cheng Kung University (NCKU) Hospital observations**, and clinical literature), this prototype translates four compounding operating room pain points into core gameplay mechanics:

| Clinical Pain Point | Research Finding | How It Appears in the Game |
| :--- | :--- | :--- |
| **The 1.5-Meter Sterile Barrier** | Vendor clinical representatives know the instrument sets best, cannot touch the sterile field, and must stand at least **1.5 m** away guiding nurses with a laser pointer. | The Vendor Rep receives a slightly blurred mirrored view of the table, holds a live laser pointer, and triggers a sterility breach penalty if they lean past the **1.50 m** boundary for too long. |
| **Unfamiliar Sets & Staff Rotation** | Nursing shortages require scrub nurses to rotate across departments and vendor implant systems (**15–36 kg** across **3–6 heavy cassettes** per case). Nurses can score as low as **11%** on unfamiliar sets. | The Nurse faces **4 crowded trays (24 instruments)** with faded autoclave-style laser etchings, steel glare, and look-alike sizes without having the assembly manual. |
| **Missing Instruments & Delays** | **43%** of inpatient cases experience instrument errors, **1 in 10 trays** arrive missing pieces, every extra **30 minutes** of surgery increases patient complication odds by **14%**, and every extra **10 minutes** raises infection reoperation risk by **6%**. | Cases include wrong-size traps, **missing tray piece events** that require flagging a runner peel-pack delivery, timer penalties for errors, and a post-case debrief scaling penalties to those cited benchmarks. |
| **The Human Cost** | **72%** of OR nurses report poor teamwork and communication under time pressure and operating room hierarchy. | Success requires clear, calm verbal coordination between two players holding incomplete, complementary views of the same task. |

---

## Asymmetric Roles

| Role | Connection Slot | What This Player Sees | What This Player Can Do |
| :--- | :--- | :--- | :--- |
| **Scrub Nurse** (Sterile Field) | Host (Laptop 1) | Clear view of the **4 sterile trays (24 instruments)**, the **Assembly Mat**, Surgeon call-out text, countdown timer, and the Rep's live red laser dot. | Click instruments to place them on the Assembly Mat in exact order, remove mat pieces, click **Flag Missing** (or the empty red slot) to summon a runner peel-pack, clear the mat, and click **Pass to Surgeon**. |
| **Vendor Rep** (Behind 1.5 m Line) | Join (Laptop 2) | Distance-blurred live mirror of the Nurse's table, live chips showing items placed on the Nurse's mat, the **Barrier Distance** slider and **Sterility Risk** meter, and the **Vendor Rep Blueprint Manual**. | Move the mouse to aim the red laser dot on both screens, left-click to send a pulsing ring highlight, adjust distance with the slider or scroll wheel, and switch manual tabs (**Active Order**, **Compatibility**, **M1 / Missing Protocol**). |

---

## Core Mechanics

### 1. Surgeon Call-Outs & Exact-Order Assembly
Each case contains **3 sequential orders** representing a modular bipolar hemiarthroplasty workflow. The Scrub Nurse must place the exact required instruments onto the Assembly Mat **in the specified sequence** before pressing **Pass to Surgeon**.

* **Wrong instrument, wrong size, or wrong assembly order:** `-10 s` timer and delay penalty, the mat resets, the **Errors** counter increases, and first-pass accuracy is lost for that order.
* **False missing-piece flag** (pressing **Flag Missing** when no piece is missing): `-3 s` timer and delay penalty.

### 2. The 1.5-Meter Sterility Breach (`M1`)
* The Vendor Rep starts at **`1.65 m`**, with a slider and scroll-wheel range from **`1.10 m`** to **`2.00 m`**.
* Pulling back to `2.00 m` increases etching blur; leaning closer toward `1.50 m` sharpens faded markings.
* Stepping **below `1.50 m`** removes blur completely so markings read clearly, but fills the **Sterility Risk** meter at `30%` to `70%` per second depending on how close the Rep leans. Pulling back to `1.50 m` or farther drains the risk meter at `30%` per second.
* Reaching **`100%` Sterility Risk** triggers an **M1 Sterility Breach**:
  * **`-12 s`** timer and delay penalty.
  * Forced step-back to **`1.78 m`** with a **`2.6 s`** slider lockout.
  * Audio alarm and full-screen red flash on both laptops.
* **Fail condition:** Reaching **3 sterility breaches** or letting the case countdown hit **`00:00`** aborts the case.

### 3. Missing Tray Piece Event (1-in-10 Defect)
In Cases 2 and 3, an order arrives with a visibly empty red slot labeled `MISSING`. Substituting a similar size fails the order. Instead, the Nurse clicks **Flag Missing** (or the empty slot directly) to dispatch a circulating runner for a sterile **PEEL-PACK** backup (`4.5 s` delivery progress bar). Once delivered, the slot turns green and can be picked normally.

### 4. Night-Shift Visual Dropouts
In Case 3 (**02:30 AM**), periodic C-arm and circulating staff crossings obscure the Vendor Rep's live table feed and hide the laser pointer for **`7 seconds`** (first obstruction at **`18 s`** elapsed, repeating every **`22 s`** after visibility returns). The **Blueprint Manual** stays open so the Rep can keep coaching aloud from memory.

### 5. Post-Case Debrief & Illustrative Clinical Scaling
At the end of a completed or aborted case, both screens display:
* **Case Time** (elapsed seconds)
* **First-Pass Accuracy** (percentage of orders passed on the first attempt)
* **M1 Breaches** (sterility boundary violations)
* **Wrong Passes** (incorrect handoffs)
* **Illustrative Clinical Context:** Scales in-game delay penalties (`1 s penalty = 1 simulated OR minute`) against Team FRIENDS' literature benchmarks (**+14% complication odds per 30 extra minutes** and **+6% infection reoperation risk per 10 extra minutes**). *This scaling is strictly an educational visualization, not a clinical prediction model.*

---

## Instrument Set (4 Trays × 6 Slots = 24 Pieces)

All instruments are rendered as clean top-down inline SVG schematics with autoclave-style laser etchings:

| Tray | Category | Included Pieces (Etch Codes) | Key Look-Alike / Compatibility Notes |
| :--- | :--- | :--- | :--- |
| **Tray A** | Prep & Lock Ring | `UNIV HDL`, `BPL HDL`, `IMPCT`, `GAUGE`, `PE-28`, `REM KEY` | `PE-28` locks **28 mm** heads only. |
| **Tray B** | Broaches & Necks | `R-09`, `R-10`, `R-11`, `NK -4`, `NK STD`, `NK +4` | Narrow-to-wide broach silhouettes; short, standard, and high-offset necks. |
| **Tray C** | Trial Heads & Cups | `T28 -3`, `T28 0`, `T28 +3`, `TR Ø43`, `TR Ø44`, `TR Ø45` | Blue trial pieces with close collar lengths and outer ring diameters (`43` / `44` / `45 mm`). |
| **Tray D** | Final Implants | `S10 CEM`, `S10 UNC`, `H28 STD`, `H28 +3`, `H32 STD`, `BP Ø44` | `S10 CEM` (smooth cemented) vs. `S10 UNC` (porous press-fit); **`H32 STD` is incompatible** with `PE-28`. |

---

## Case Progression

| Case | Scenario & Time | Time Limit | Visibility & Glare | Active Mechanics |
| :--- | :--- | :--- | :--- | :--- |
| **Case 1** | Routine Daytime Hemiarthroplasty (`10:15`) | `02:30` (`150 s`) | Standard glare & etchings; blur factor `1.55` | Acetabular sizing (`Ø43`/`Ø44`/`Ø45`), trial stack, and final build with `H32 STD` trap. Tray D shows 4 active slots. |
| **Case 2** | Missing Piece & Implant Traps (`15:40`) | `02:35` (`155 s`) | Heavy glare & faded etchings; blur factor `2.05` | All 6 Tray D slots active (`CEM` vs. `UNC` stem trap), missing `NK +4` event (`4.5 s` peel-pack), and reversed assembly order (`IMPCT` first). |
| **Case 3** | Night-Shift Mode (`02:30`) | `02:45` (`165 s`) | Heavy glare & faded etchings; blur factor `2.35` | Missing `NK -4` event, press-fit `S10 UNC` final build, and recurring `7 s` C-arm line-of-sight blackouts. |

*Blur distance scaling:* At `1.50 m` to `2.00 m`, CSS blur scales smoothly between `0.55 × blurFactor` and `1.50 × blurFactor` pixels. Stepping closer than `1.50 m` drops blur to `0 px`.

---

## How to Play

### Option A: Two Laptops via GitHub Pages (Recommended)
1. Open the published **GitHub Pages** URL for this repository on both laptops (designed for desktop/laptop landscape screens).
2. On **Laptop 1 (Scrub Nurse)**, pick a starting case from the dropdown and click **Host as Scrub Nurse**. A 4-character room code appears.
3. On **Laptop 2 (Vendor Rep)**, enter that 4-character room code and click **Join as Vendor Rep**.
4. Once Laptop 1 shows **Vendor Rep connected! Ready to start.**, click **Start Case** on Laptop 1.
5. Communicate verbally in the same room (no microphone permission or in-game voice chat is used).

### Option B: Same-Laptop Offline Demo (Two Tabs)
No internet connection is needed to preview both interfaces side by side:
1. Open `index.html` in two separate browser tabs (same browser).
2. Click **Local Tab Demo: Nurse** in Tab 1.
3. Click **Local Tab Demo: Rep** in Tab 2.
4. Click **Start Case** in Tab 1. State sync and laser movements run locally through the browser's `BroadcastChannel` API.

### Option C: Local Static Server (Same Wi-Fi)
If running locally from the project folder instead of GitHub Pages:
```bash
python -m http.server 8000
```
*(Use `python3` on macOS/Linux if `python` is not mapped to Python 3.)* Open `http://localhost:8000` on Laptop 1 and `http://<Laptop-1-IPv4>:8000` on Laptop 2.

---

## Controls Summary

| Player | Action | Control |
| :--- | :--- | :--- |
| **Scrub Nurse** | Add instrument to Assembly Mat | Left-click any active tray slot |
| **Scrub Nurse** | Remove instrument from mat | Left-click the tray slot again, or click its slot on the Assembly Mat |
| **Scrub Nurse** | Request backup for missing item | Click **Flag Missing** or click the red `MISSING` slot |
| **Scrub Nurse** | Submit assembled tools | Click **Pass to Surgeon** |
| **Scrub Nurse** | Clear all placed items | Click **Clear** |
| **Vendor Rep** | Aim laser pointer | Move cursor over the Live Table Feed |
| **Vendor Rep** | Pulse ring highlight | Left-click anywhere on the Live Table Feed |
| **Vendor Rep** | Lean closer / step back (`1.10–2.00 m`) | Drag the **Barrier Distance** slider or scroll the mouse wheel over the feed |
| **Vendor Rep** | Switch Blueprint Manual sections | Click **Active Order**, **Compatibility**, or **M1 / Missing Protocol** |
| **Both** | Mute synthesized sound cues | Click **Audio: On / Off** in the top bar |

---

## Technical Architecture

* **Zero build step / single-file deployment:** The entire prototype lives in `index.html` (HTML5, CSS3, vanilla JavaScript, inline SVG graphics). There are no image assets, external audio files, databases, or API keys.
* **Networking:** Uses **PeerJS (`1.5.5`)** loaded via cdnjs (`cdnjs.cloudflare.com`) to perform a brief WebRTC signaling handshake using a 4-character room code (prefix `m15or-`, omitting ambiguous `I`, `O`, `0`, and `1` characters). After pairing, game state snapshots (~5 Hz during active play plus immediate updates on user actions) and throttled laser coordinates (~30 ms intervals) travel peer-to-peer between browsers over WebRTC DataChannels. STUN configuration includes Google (`stun.l.google.com:19302`) and Twilio (`global.stun.twilio.com:3478`) public STUN servers.
* **Authoritative State Model:** The **Scrub Nurse (Host)** browser owns the timer, order validation, runner progress, blackout schedule, and breach count, pushing state updates to the Vendor Rep client.
* **Offline Demo Transport:** Uses the native browser `BroadcastChannel` API (`m15or-local-demo-v1`) for instant single-machine testing.
* **Procedural Audio:** All clicks, success chimes, error buzzers, risk-threshold ticks, and breach alarms are synthesized locally via the **Web Audio API**.

---

## Network & Troubleshooting Notes

* **Institutional / hospital / campus Wi-Fi:** Some restrictive firewalls block direct peer-to-peer WebRTC connections or symmetric NAT traversal. If pairing stalls on **Connecting...**, test over a mobile hotspot or standard home Wi-Fi network, or add a relay (TURN) server or Realtime Database backend.
* **Internet access required for PeerJS handshake:** Both laptops need internet access briefly to load the PeerJS CDN script and register/locate the 4-character room code on the default public PeerJS signaling server.
* **File naming on Windows:** Ensure the saved file is named `index.html`, not `index.html.txt`, when hosting locally or on GitHub Pages.
* **Viewport:** Optimized for desktop and laptop **landscape** viewports. Mobile portrait layouts are not targeted in this version.

---

## Prototype Scope & Disclaimer

* This project is an **educational and research-concept prototype** built for communication training, stakeholder demonstrations, and teamwork empathy exercises. It is **not** a certified medical device, surgical IFU (Instructions for Use), or clinical decision-support tool.
* Instrument silhouettes, tray groupings, and dimensions represent a simplified modular bipolar hemiarthroplasty abstraction for gameplay clarity and contain **zero patient data or proprietary hospital photographs**.

---

## Potential Future Enhancements

* Real anonymized vendor tray layouts and procedure-specific IFU blueprints (cemented vs. uncemented THA, alternate implant manufacturers).
* Bilingual English / Traditional Chinese call-outs and etched labels.
* Firebase Realtime Database or Supabase room backend with TURN fallback for strict hospital and university networks.
* Tablet-friendly touch layout for Vendor Rep blueprint mode and phone-companion controller support.
* Optional randomized tray layouts and shuffled missing-piece events for high replayability.

---

## Acknowledgments

Concept and clinical problem framing based on **Team FRIENDS'** research into femoral neck fracture surgical workflows (24 stakeholder interviews, NCKU Hospital observations, and supporting clinical literature).
