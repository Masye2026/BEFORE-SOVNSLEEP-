# BEFORE SØVNSLEEP?

An original, browser-based mystery adventure built with React, TypeScript and Vite. It is structured as a Vercel-ready web game.

## Deploy to GitHub + Vercel

1. Download and unzip the project.
2. Create a new repository on GitHub.
3. Upload the **contents** of the `before-sovnsleep` folder to the repository (so `package.json` is at the repository root).
4. In Vercel, choose **Add New → Project**, import that GitHub repository and deploy.
5. Vercel should detect Vite. Build command: `npm run build`; output directory: `dist`.

No environment variables or backend account are required for this build.

## Run locally (optional)

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. Keep the terminal running while playing. `npm run typecheck` runs the TypeScript check.

## Included game systems

- A four-chapter mystery with a complete Season One ending.
- Character creation: name, age, optional pronouns and family setup.
- Age-personalised learning explanations and adjustable learning age.
- Explorable bedroom, hallway, kitchen, family study, research lab and archive.
- Click-to-walk and WASD / arrow-key movement.
- Interactive objects, hidden clues, NPC encounters and room transitions.
- Family dialogue choices and a relationship-trust variable.
- Evidence board with clue-pair logic.
- Three knowledge-under-pressure science scenarios: EEG signal quality, circadian timing and wearable sleep estimates.
- Research archive covering EEG, sleep stages, circadian rhythms, wearables and memory.
- Optional strawberry tile-matching activity; rewards do not block the main story.
- Local save, settings, reduced-motion preference and optional browser speech synthesis for dialogue.
- Responsive desktop and mobile layouts.

## Controls

- Click/tap an open area of a room to move.
- Use WASD or the arrow keys on a keyboard.
- Select the glowing markers to inspect objects and people.
- Use the story action buttons to begin each knowledge challenge when its required clues have been found.

## Important limitations

This is a complete playable first-season web-game build, not a finished AAA production. Environments and characters are CSS illustrations with animated effects, not a full 3D art pipeline. Dialogue voice uses the browser's built-in speech synthesis when available; it is not custom AI voice acting and voice quality varies by device. This version has no accounts, cloud save/sync, external AI hint service, professional voice recordings, or native iOS/macOS wrappers. Local saves stay in the same browser on the same device. Science scenarios are fictional educational content, not medical training or medical advice.
