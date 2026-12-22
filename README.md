# Nurse Punch Party · 간호학과 복싱 VR 웹 데모

A single-file, self-contained web demo (`index.html`) for a classroom party on **Apple Vision Pro (Safari)**.
Pure HTML/CSS/JS, no external fonts, images, or audio, so it still loads on slow classroom Wi-Fi.

> Runs as a **Web Demo** using pinch/tap, zone, and mirroring mechanics. It does **not** read eye-tracking data (Safari does not expose it).

## Files

```
boxing VR Game/
├── index.html   # the whole game (CSS + JS inline)
└── README.md
```

## VR mode (WebXR, Apple Vision Pro)

- **Enter VR · 풀 VR 시작** starts a WebXR `immersive-vr` session with `hand-tracking` and `local-floor` requested. Gloves attach to your tracked wrists (cyan left, pink right).
- The 360° arena, targets, and `DUCK!` barriers are 3D. Punches are real swings: a glove moving fast enough through a target counts as a hit. Wrong hand = red flash + buzz + combo reset.
- Three.js (r160) loads from unpkg in the background. If it cannot load, the 2D game still works.
- **3D 미리보기 (맥북)** runs the same 3D scene in a desktop browser: the pointer moves the glove on its side of the screen, click-drag fast to swing, and hold S to duck. `Esc` returns to 2D.
- `SIDE!` walls: move your head left or right (out of the centre) to pass. In 3D preview use A / D.
- **Judge** (👁 button on the panel): widens the hit reach and shows 심판 buttons (타격 / 통과 / 실패) for a helper.
- Music is synthesized live with Web Audio (kick, clap, hats, bass, arpeggio), 128 → 132 → 138 BPM by level. Use the on-panel ♪ Music, SFX, and 🔊/🔉 buttons.

Hand-tracking is required for gloves. Devices without hand tracking can use the 2D mode.

## 1. Local preview (on your Mac)

Option A, just open the file:

```bash
open "/Users/nawvictoriayethan/boxing VR Game/index.html"
```

Option B, run a tiny local server (recommended, so Safari behaves like the real site):

```bash
cd "/Users/nawvictoriayethan/boxing VR Game"
python3 -m http.server 8000
```

Then open <http://localhost:8000> in Safari or Chrome.

## 2. Publish on GitHub Pages (for Vision Pro)

Vision Pro cannot reach `localhost` on your Mac, so host it publicly:

```bash
cd "/Users/nawvictoriayethan/boxing VR Game"
git init -b main
git add index.html README.md
git commit -m "Add Nurse Punch Party web demo"
gh repo create nurse-punch-party --public --source=. --push
```

Then on GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `/ (root)` → Save**.
After about a minute the site is live at:

```
https://<your-github-username>.github.io/nurse-punch-party/
```

## 3. Open on Apple Vision Pro

1. Put on the headset and open **Safari**.
2. Go to the GitHub Pages URL above (type it, or scan a QR code made from it on your phone/Mac).
3. Tap **START** and pinch targets, or use the on-screen pads.
4. Optional: for spectators watching via **View Mirroring**, turn on **Judge / Mirroring** (👁 button) so they can press the 심판 buttons.

> Wi-Fi tip: GitHub Pages serves static files, so the demo needs no backend and works offline after the first load.

## Controls

| Action | Vision Pro (pinch/tap) | Mac keyboard |
|---|---|---|
| Left-hand punch (Cyan `L ←`) | Tap left half of the screen / `L ←` pad | `A` or `←` |
| Right-hand punch (Pink `R →`) | Tap right half / `R →` pad | `D` or `→` |
| DUCK under orange barrier | Press and hold `DUCK` pad | `S` or `↓` (hold) |
| Judge / Mirroring helper | 👁 button, then 심판 Hit / Duck / Miss | `J` |
| Mute | 🔊 button | `M` |

**Cross-punch rule:** targets on the right lane usually need the **Left hand** (cyan, with a `CROSS` tag), and targets on the left lane usually need the **Right hand**. Read the badge color and arrow, then use the opposite hand.

## Round structure

- 60 seconds, with a 3-2-1-GO countdown.
- Level 1 (0–20 s): Warm Up, slower speed, few cross targets.
- Level 2 (20–40 s): Cross-Punch, faster, more cross targets.
- Level 3 (40–60 s): Fever Mode, fastest, frequent `DUCK!` barriers (`교수님 시선!` / `추가 과제!`).
- End screen: stress-relief badge, score, max combo, accuracy, perfect count, and **Play Again** / **Next Player** buttons.

## Customizing

All tuning is at the top of the `<script>` in `index.html`:

- `ROUND`: round length in seconds (45–60 is the intended range).
- `LEVELS`: speed, spawn interval, cross-punch chance, and barrier chance per stage.
- `LABELS` and `BARRIER_LABELS`: the Korean labels shown on targets and barriers.

## Notes

- Sound is synthesized with the Web Audio API. Tap START once, since browsers block audio until a user gesture.
- Tested by syntax-check only in this environment. Please do a quick run-through on the actual Vision Pro Safari before the party.
