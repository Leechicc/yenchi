# GAME_SPEC — 部落崛起（Tribe Ascension）MVP

## 1. Product intent

Create an original 2D top-down browser survival/management game built around this fantasy:

> Begin with one chieftain and a campfire, gather wilderness resources, recruit and organize a tribe, construct a defensible settlement, survive increasingly dangerous nights, and choose supernatural totem enhancements that reshape the tribe's growth.

The reference is thematic only: primitive wilderness, tribe growth, and a visible enhancement system. Do not reproduce any protected characters, scenes, story beats, dialogue, names, UI, art, audio, or branding from the reference video or another game.

## 2. Delivery target

Deliver one polished, self-contained vertical slice that runs in a modern browser.

- Platform: desktop and mobile web
- Runtime: static files; no backend
- Preferred technology: HTML5 Canvas 2D, CSS, JavaScript ES modules
- Dependencies: none unless strictly justified
- Build step: none
- Local launch: `python3 -m http.server 8000`
- Automated validation: Node-based tests with no downloaded packages
- Typical session length: 8–15 minutes
- Player-facing language: Traditional Chinese

## 3. Core game loop

1. Explore a compact wilderness map with the chieftain.
2. Gather wood, stone, and food from resource nodes.
3. Return resources to the campfire automatically or by entering its deposit radius.
4. Spend food to recruit villagers.
5. Assign villagers to woodcutting, quarrying, foraging, or guarding.
6. Place settlement buildings and defensive wall segments.
7. Prepare during the day.
8. Defend the campfire from wolves or raiders at night.
9. Survive dawn and choose one of three randomized totem enhancements.
10. Repeat until the tribe reaches the victory target or the chieftain/campfire is destroyed.

The first meaningful action should occur within 10 seconds. A first-time player should understand the loop without reading external documentation.

## 4. Session structure and balance baseline

Use configuration constants rather than scattering balance numbers through the code.

- Day duration: about 55 seconds
- Night duration: about 35 seconds
- First night: forgiving tutorial wave
- Each later night: more enemies, health, or spawn directions
- Target victory time: after surviving night 5 with at least 8 living tribe members
- Continue beyond night 5 when the population requirement has not yet been met
- Defeat when either the chieftain or central campfire reaches 0 HP
- Pause all simulation timers while paused or while the page is hidden

Balance should make victory achievable on a first or second attempt while still allowing failure through neglect.

## 5. World and entities

### 5.1 Map

- One handcrafted/procedurally arranged compact map larger than the viewport
- Clear settlement center and wilderness perimeter
- Resource clusters: trees, rocks, berry bushes
- Enemy spawn zones outside the settlement
- Camera follows the chieftain and remains inside world bounds
- Simple collision boundaries for map edges, buildings, walls, and major nodes

A lightweight grid, steering system, or simple waypoint movement is acceptable. Do not introduce a heavyweight pathfinding dependency.

### 5.2 Chieftain

- Move with WASD/arrow keys
- Click/tap terrain for destination movement
- Gather/interact near a resource node
- Basic melee attack with short cooldown
- Visible HP and carried-resource indicator
- Clear hit feedback, invulnerability flash, and death state

### 5.3 Villagers

- Recruited at the campfire with food
- Roles: idle, woodcutter, stoneworker, forager, guard
- Role counts changed through a compact UI
- Workers automatically seek an appropriate node, gather, and return materials
- Guards patrol near the settlement and attack nearby enemies
- Villagers have HP and can die
- Avoid villagers becoming permanently stuck; include a simple recovery/teleport safeguard after prolonged immobility

### 5.4 Enemies

Use original generic enemies such as wolves and masked wilderness raiders.

- Spawn mainly at night
- Prioritize nearby villagers/guards, otherwise the campfire
- Simple readable attack telegraph and cooldown
- Drop a small amount of food or spirit progress
- Scale waves by night number without producing unbounded entity counts

## 6. Economy

Resources displayed at all times:

- 木材
- 石材
- 食物
- 人口 / 人口上限
- 夜晚進度 or current day/night indicator

Recommended starting state and costs may be tuned during playtesting:

- Start: 10 wood, 5 stone, 12 food, chieftain only
- Recruit villager: 8 food, increasing slightly after several recruits
- Hut: 20 wood + 8 stone; adds 2 population capacity
- Storehouse: 28 wood + 18 stone; improves resource carrying/deposit efficiency
- Palisade segment: 8 wood; blocks and can be damaged by enemies
- Repair: costs a fraction of the original build resources

At dawn, consume approximately 1 food per living tribe member. When food is insufficient, show a clear shortage warning and apply a meaningful but recoverable penalty rather than silently ending the game.

## 7. Building system

Required buildables:

1. `茅屋` — population capacity
2. `倉庫` — worker carrying/deposit bonus
3. `木牆` — physical defense, placeable in short segments

The campfire is the starting headquarters and cannot be rebuilt during the MVP.

Placement requirements:

- Bottom build toolbar with costs and keyboard shortcut hints
- Placement preview with valid/invalid visual state
- Reject overlap with resources, entities, buildings, and map boundaries
- Escape/right-click cancels placement
- Touch users can select, preview, confirm, and cancel without a keyboard
- Buildings display damage and repair affordances

## 8. Totem enhancement system

After each survived night, pause gameplay and present three enhancement cards selected from a pool. The player chooses exactly one.

Minimum pool:

- `鋒利石器` — chieftain and guard damage increase
- `豐收祝福` — food gathering increase
- `熟練工匠` — wood and stone gathering increase
- `祖靈庇護` — tribe and building max HP increase
- `迅捷腳步` — movement and worker travel speed increase
- `不滅營火` — campfire regeneration or damage resistance
- `多產部族` — reduced recruitment cost or increased population capacity
- `獵人本能` — chance for enemies to drop bonus food

Requirements:

- Cards clearly state their numerical effect
- Effects stack and visibly update relevant stats
- Avoid offering a fully maxed upgrade
- Save selected enhancements
- Use deterministic random selection when supplied a seeded RNG so tests can verify it

## 9. User interface

### 9.1 Required screens/states

- Title screen: `開始新遊戲`, `繼續遊戲` when a valid save exists, `操作說明`, mute toggle
- Short in-game onboarding overlay
- Main HUD
- Build placement mode
- Totem enhancement modal
- Pause menu
- Victory screen
- Defeat screen

### 9.2 HUD

- Top: resources, population, current day/night, countdown
- Left or upper-left: concise active objectives/tutorial steps
- Bottom: build controls and villager-role controls
- Near selected/damaged object: compact context action such as repair
- Visual warnings for incoming night, food shortage, full storage, and campfire under attack

UI must remain usable at approximately 320×568 CSS pixels and at desktop resolutions. Prevent buttons from being hidden behind mobile browser safe areas.

## 10. Controls

Desktop baseline:

- Move: WASD / arrow keys
- Pointer click: move or interact depending on target
- Gather/interact: E
- Attack: Space or primary action button
- Build menu: B
- Pause: Escape or P
- Cancel placement: Escape or right-click

Mobile baseline:

- Tap-to-move
- Context-sensitive gather/attack action button
- Build and role controls through touch-friendly buttons
- Minimum practical touch target around 44 CSS pixels

Input methods must not trigger the same action twice when pointer and touch compatibility events both fire.

## 11. Visual and audio direction

- Original warm, earthy, hand-painted-inspired presentation using Canvas primitives, gradients, particles, and simple generated silhouettes
- Strong silhouettes and clear team/enemy distinction
- Day/night lighting overlay and campfire glow
- Small particles for chopping, mining, hits, deposits, construction, and upgrades
- Camera shake only for important impacts and reduced/disabled when `prefers-reduced-motion` is enabled
- No external or copyrighted art packs
- Optional lightweight sound effects generated with Web Audio
- Mute control persisted locally
- Game must remain fully playable when audio is unavailable

## 12. Save and lifecycle behavior

Use a versioned `localStorage` save schema.

- Autosave at dawn, after an enhancement choice, and about every 15 seconds
- Save core world state, tribe, inventory, buildings, wave/day state, settings, and upgrades
- Validate and safely reject malformed or incompatible saves
- `繼續遊戲` resumes a valid save
- `開始新遊戲` asks for confirmation before overwriting an existing run
- Pause when the document becomes hidden; do not simulate a large offline time jump
- Provide a clear reset-save action in the pause/title UI

## 13. Architecture expectations

Keep simulation rules testable without a browser. Suggested separations:

- `config`: balance and visual constants
- `state`: initial state, serialization, migration, validation
- `economy`: costs, recruitment, deposits, dawn upkeep
- `cycle`: day/night transitions and wave scaling
- `enhancements`: pool, selection, stacking, effect application
- `buildings`: placement validation, construction, repair
- `combat`: damage, cooldowns, targeting decisions
- `renderer`: Canvas drawing only
- `input`: keyboard, pointer, and touch normalization
- `ui`: DOM overlays and buttons

Use a fixed or semi-fixed simulation timestep. Clamp large frame deltas to prevent instability after tab suspension.

## 14. Automated tests

Include `package.json` with `"type": "module"` and dependency-free scripts. At minimum, `npm test` must cover:

- Initial-state validity
- Resource affordability and exact cost deduction
- Recruitment and population-cap rules
- Building placement rejection/acceptance rules
- Day-to-night and night-to-dawn transitions
- Wave scaling remains bounded
- Enhancement selection uniqueness and effect stacking
- Dawn food upkeep and shortage penalty
- Victory and defeat predicates
- Save serialization round-trip and invalid-save rejection

Also provide a syntax-check script or equivalent that checks all JavaScript files.

## 15. Acceptance criteria

The implementation is accepted only when all of the following are true:

1. Opening the served root URL shows a complete title screen with no console error.
2. A new run enters playable state and teaches movement, gathering, recruiting, assigning, and building.
3. Wood, stone, and food can all be gathered by the chieftain and automated workers.
4. At least one villager can be recruited and reassigned among every required role.
5. Hut, storehouse, and wall placement enforce costs and collision rules.
6. Day transitions to night; enemies spawn, navigate, attack, take damage, and die.
7. The enhancement modal appears after a survived night and every offered choice changes gameplay.
8. Autosave and continue restore a coherent playable state.
9. Victory and defeat can both be reached naturally and each offers restart/title actions.
10. Keyboard/mouse and touch workflows are both usable.
11. Layout works at mobile and desktop viewport sizes.
12. `npm test` and the syntax checks pass.
13. README documents controls, rules, run commands, tests, architecture, and known limitations.
14. No copyrighted reference media or external binary asset is committed.

## 16. Explicit non-goals for this MVP

Do not add:

- Multiplayer or networking
- Accounts, cloud saves, leaderboards, analytics, ads, or payments
- Backend services or databases
- Large procedural worlds
- Crafting trees, equipment inventories, dialogue systems, quests beyond onboarding objectives, or narrative cutscenes
- More than one map/biome
- Downloaded commercial assets
- Framework migrations that do not directly improve the playable result

## 17. Codex completion report

When finished, report:

- Files created/changed
- Core architecture and major product decisions
- Exact run and test commands
- Test results and manual scenarios exercised
- Performance/accessibility considerations
- Known limitations that remain inside the stated MVP scope
