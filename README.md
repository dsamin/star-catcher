# ⭐ Star Catcher

A tiny, joyful browser game for young children (around ages 4–6). It opens with the simplest possible action — one tap — and gently grows, stage by stage, into a real little game, ending in a big celebration with a trophy.

**Play it:** open `index.html` in any browser, or visit the live version (GitHub Pages link in the repo's About section). Works on iPad, phone, and desktop. No install, no accounts, no internet needed after it loads.

## How it plays — a gentle ramp from "exercise" to "game"

1. **Wake the moon** 🌙 — one big tap. A warm, friendly start that teaches the single interaction the whole game uses.
2. **Tap the 3 stars** ✨ — a counting warm-up (1… 2… 3) with sparkles.
3. **Pop the bubbles** 🫧 — colorful bubbles drift up; tap to pop. Movement and timing enter the picture.
4. **Catch the falling stars** 🧺 — slide the basket left and right to catch stars as they fall. A full game mechanic.
5. **Reward** 🏆 — a trophy, confetti, a fanfare, and a star count: *"You did it! You caught N stars!"* — then **Play Again**.

A row of stars at the top fills in as each stage is completed, so progress is always visible.

## Design principles (kid-friendly by default)

- **Audio-first.** Every instruction is spoken aloud, so a non-reader can play independently. There's a 🔊 toggle in the corner.
- **Errorless — no way to lose.** Missing a bubble or a star never punishes; there are no timers, no scores to fail, no "game over." Bubbles and stars simply keep coming until enough are caught.
- **Calm but celebratory.** A soft night-sky theme with twinkling stars, gentle motion, and a satisfying payoff at the end.
- **Big touch targets**, works with touch or mouse, and locks to the full screen.
- **No ads, no in-app purchases, no tracking, no network.** A single self-contained HTML file.

## Tech

- One file: `index.html`. Vanilla JavaScript + HTML5 Canvas. **Zero dependencies.**
- Sound effects via the Web Audio API; spoken prompts via the browser's built-in speech synthesis (no audio assets to ship).
- Responsive canvas (handles device pixel ratio); unified pointer input for touch and mouse.

## Run locally

```bash
# from this folder, any static server works, e.g.:
python3 -m http.server 8000
# then open http://localhost:8000
```

Or just double-click `index.html`.

## Ideas for later

More stages (shape/color matching, simple tracing), selectable characters, a sticker book that remembers trophies, and optional background music.
