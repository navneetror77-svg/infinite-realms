INFINITE REALMS — Aether Wilds

RUN LOCALLY
The game is a browser-based, single-file Three.js project. It loads Three.js
from jsDelivr, so an internet connection is required.

1. Run `python3 -m http.server 8000` from this folder.
2. Open http://localhost:8000 in a modern browser.
3. Use the Character / Skills button to open the Realm Codex.

CONTROLS
Desktop: WASD / arrows move; Shift runs; Space dodges; J attacks; 1–3 cast
equipped skills; E starts a nearby trial.
Mobile: use the left joystick and action buttons. Walk to a trial site and
tap Begin Trial.

PHASE 4 PROGRESSION
- Discover and evolve 55+ affinities, with twelve awakening rarities, hidden
  discoveries, affinity combinations and mastery-evolved skills.
- Fight at trial sites to unlock their affinity rewards; defeat rank examiners
  to advance through F to Transcendent Hunter.
- Complete rank guild contracts, allocate attributes, learn build nodes, and
  review skills, mastery, titles, achievements and awakening history in the
  Codex.
- Skills have active gameplay effects, cooldowns, mana costs and mastery.
  Affinity passives activate at C rank and grow through use.
- Progress autosaves to this browser's local storage under
  `infiniteRealms.phase3`. Versioned loading validates and migrates older
  Phase 3 saves while keeping the existing save key.

The project has no build step or external asset downloads beyond the Three.js
module. To start fresh, clear the `infiniteRealms.phase3` entry in browser
local storage.
