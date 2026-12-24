INFINITE REALMS — Prototype 0.1

CONTENTS
- index.html: playable 3D browser prototype.

RUN LOCALLY
This project loads Three.js from jsDelivr, so an internet connection is required.
Because it uses JavaScript modules, serve it from a local web server rather than opening the file directly.

GITHUB CODESPACES / GITHUB PAGES
1. Upload index.html to the root of your repository.
2. For Codespaces, open the project folder in the terminal and run:
   python3 -m http.server 8000
3. Open the Ports tab, make port 8000 public if needed, then open the forwarded URL.
4. For GitHub Pages, go to repository Settings > Pages, choose Deploy from a branch, select main and / (root), then Save.

CONTROLS
Desktop: WASD / arrow keys to move; Space to dodge; 1 Arcane Bolt, 2 Mending Light, 3 Aether Nova; Character / Skills opens the catalogue.
Mobile: left virtual joystick to move; buttons on the right to dodge and cast; Character / Skills opens the catalogue.

PROTOTYPE NOTES
- This is an early playable foundation, not the complete planned MMORPG.
- It currently has a small procedural forest, simple third-person player, slime enemies, basic combat, XP/levels, mana regeneration, a starter skill catalogue and a locked-skill UI.
- The catalogue is intentionally data-driven so it can be expanded with hundreds of abilities, skill trees, mutations, crafting, quests, saving and multiplayer later.
- Multiplayer, persistent saves, full 3D character models/animations, sound, quest systems and the full 200+ skill library are not implemented yet.
