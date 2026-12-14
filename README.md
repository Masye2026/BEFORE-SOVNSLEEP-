# BEFORE SØVNSLEEP?

An original mystery-adventure web game built with React, TypeScript and Vite.

## Deploy with Vercel

This repository is already connected to GitHub. In Vercel:

1. Choose **Add New → Project**.
2. Import **Masye2026/BEFORE-SOVNSLEEP-**.
3. Keep the detected Vite settings:
   - Build command: `npm run build`
   - Output directory: `dist`
   - Install command: `npm install`
4. Select **Deploy**.

The sign-up/login flow is currently a local demo only. It stores a password hash and account record in the browser; it is not production authentication and does not sync between devices. A real hosted auth/database service must be connected before public account use.

## Play locally

```bash
npm install
npm run dev
```

## Game systems

- Case-file opening that explains who Luna was, what happened, and the player's objective before exploration.
- Sign-up and login interface with a local demo-account flow; guest play remains available.
- Synthesized ambient drone, interface notification tones, and browser speech synthesis for dialogue.

- Four-chapter mystery with a Season One ending.
- Character setup with name, age, pronouns and family configuration.
- Age-adjusted learning explanations.
- Six explorable locations with click-to-move and keyboard movement.
- Interactive objects, clues, family dialogue and relationship tracking.
- Evidence board and research archive.
- Educational simulations covering EEG signal quality, circadian timing and wearable sleep estimates.
- Optional strawberry puzzle activity; it never blocks the main story.
- Local save, audio settings and reduced-motion preference.
- Responsive desktop and mobile layouts.

## Notes

This is a playable first-season web-game build, not a finished AAA production. Characters and environments are CSS illustrations with animated effects rather than full 3D assets. Ambient music and interface effects are synthesized in-browser. Dialogue uses the browser's built-in speech synthesis when available; it is not custom AI voice acting or a recorded cast, and voice quality varies by device. Progress is saved on the current device; cloud sync and native mobile apps are not included yet.

All medical scenarios are fictional educational simulations, not medical training or clinical guidance.
