# Project Context & Architecture Handover

> **Purpose:** This file captures the full project context, architectural decisions, and domain rules for the Twilight Imperium 4 (TI4) Map Generator & Draft web application before chat reset.
> **Language Rule:** All user-facing interfaces, messages, buttons, and future UI components **must be strictly in English**.

---

## 1. Project Overview & Architecture

### Stack
- **Frontend:** React 18, Vite, React Router v6, Tailwind CSS & inline component styles.
- **Backend:** Node.js, Express, Socket.IO for real-time room synchronization.
- **Shared Data & Architecture:**
  - `client/src/data/` serves as the authoritative single source of truth for tile catalogs (`tileData.js`), factions (`factionsData.js`), and tier validation (`tierValidator.js`).
  - `server/data/` re-exports directly from `client/src/data/` ensuring 100% synchronization between client and server with zero logic duplication.
  - `TierConfigEditor.jsx` encapsulates the 3-tier blue tile balance configuration shared across both Galaxy Builder and Bag Draft setups.
- **Persistence / State Management:**
  - Server-side `roomStore.js` maintains an in-memory cache backed by atomic per-room JSON persistence in `rooms_data/<roomId>.json` (configurable via `ROOMS_DATA_DIR`, gitignored so deployments via `git pull` + PM2 restart preserve all active and completed rooms) with full Socket.IO event broadcasting (`join_room`, `claim_slot`, `unclaim_slot`, `room_state`, `room_error`).
  - Client user identity using persistent `localStorage` UUID (`getOrCreateUserId`) so players can claim their slots from separate devices or refresh their browser without losing their slot.
- **Build / Dev Ports:** Port 3000 (proxied). Production build via `npm run build:client` (Vite) and `npm start` (Express serving static + Socket.IO API).

---

## 2. Core Feature: Galaxy Builder & Bag Draft Setup

### Phase 1: Room Creation & Settings (`CreateRoom.jsx`, `CreateDraftRoom.jsx`, `/map`, `/draft`)
- **Galaxy Builder Setup (`/map` - `CreateRoom.jsx`):**
  - Player Count (3-8), Custom Player Names, Expansions (PoK, Thunder's Edge).
  - Tile Distribution Mode: Random Tiles or Balanced Tiles (3 Tiers with tier customization and strict `validateBlueTiers` validation).
- **Bag Draft Room Setup (`/draft` - `CreateDraftRoom.jsx`):**
  - Similar to Galaxy Builder setup.
  - **Balanced Tiles Only:** Balanced tiles (3 Tiers) is always enabled by default with tier customization; the random/balanced mode switcher is omitted.
  - **Faction Selection (30 Factions):** Checkboxes for all 30 factions categorized into Base Game (18), Prophecy of Kings (7), and Thunder's Edge (5). Faction names are cleaned up from filenames (`TI4 - ...` prefix removed).
  - **Expansion-Driven Faction Filtering:** Toggling Prophecy of Kings or Thunder's Edge expansions automatically enables/disables and checks/unchecks the corresponding expansion factions.
  - Static serving of faction images at `/factions` from `client/public/factions/`.

### Phase 2: Lobby & Claim System (`RoomView.jsx`, `/room/:roomId`)
- **Unique Shareable URL:** `/room/:roomId` with one-click "Copy Link for Players".
- **Slot Claiming & Host Seat Recovery:**
  - Each player opens the URL and claims their slot.
  - Once claimed, the slot is locked to that user's ID and highlighted in blue. Other players see it as "Claimed".
  - A player can unclaim/release their slot in the lobby if needed.
  - **Host Unclaim & Mid-Game Reclaim:** Room creators (`createdBy`) are tracked automatically on room creation. For legacy rooms created before host tracking existed (`createdBy: null`), a one-time **"Claim Host Controls"** button (`claim_host`) allows assigning the host. The room host can unclaim any claimed player slot (`host_unclaim_slot`) across `lobby`, `faction_ban`, `drafting`, `map_building`, and `faction_selection` without resetting that slot's draft/map progress. When an unclaimed slot exists during an active phase (including private `faction_ban` and `drafting` phases), opening the room link displays a **Rejoin Room — Claim Your Open Seat** UI (with all secret draft data stripped until claimed) so the player can reclaim their seat from a new browser. Active participants who already hold a seat cannot switch seats mid-game.
- **Transition Trigger (Galaxy Builder):**
  - When all `N` players claim their slots, the room state transitions from `"lobby"` to active map creation (`map_building`).
- **Transition Trigger (Bag Draft):**
  - When all `N` players claim their slots, Bag Draft rooms transition to **Step 1: Faction Banning (`faction_ban`)**.
  - **Randomized Seating Order:** Players are seated in a randomized order relative to each other for the draft. Speaker is NOT determined during the draft; the Speaker will be chosen later when the draft finishes and map building begins.
  - **Faction Banning Step (`faction_ban`):**
    - Each player is automatically assigned 3 random factions from the chosen draft pool (`selectedFactions`).
    - Players view their 3 faction cards with images from `/factions/` and select one to ban.
    - Upon clicking "Confirm Ban", the selection is locked and sent via Socket.IO (`submit_faction_ban`).
    - Simulated bots auto-ban immediately upon auto-fill for testing/simulation.
    - Once all players have submitted their bans, the room advances to the next draft stage (`drafting`).
  - **Step 2: Bag Draft Active Interface (`drafting` in `DraftingPhaseView.jsx`):**
    - **Pool Dealing:**
      - The 2 factions kept by each player after ban are shuffled back into a shared pool. Each player receives 2 random factions from this post-ban pool (no duplicate factions across players).
      - Each player is dealt 5 system tiles: 3 Blue (1 Tier 1, 1 Tier 2, 1 Tier 3; or 6 Blue in 3-player) + 2 Red tiles (no duplicate tiles across players).
    - **Draft Rules & Hand Quotas:**
      - Each player aims to draft their full hand: **3 Blue tiles** (6 in 3-player), **2 Red tiles**, and **2 Factions** across circular draft rounds.
      - **Mandatory Pick Rule:** When a player receives a draft hand, if there is ANY valid item in the hand that does not exceed their quotas (has available blue, red, or faction quota space), the player **MUST** select and draft an item. Voluntary passing/skipping is strictly prohibited.
      - **Automatic Passing Without Stalling:** If a player has only the option to pass (either because all elements in the offered hand exceed their remaining quotas, or because the player has already finished collecting their full hand of 7 items), they **do not need to press any button**. The server marks them as auto-passed immediately. They can still view and inspect incoming hands, but they do not stall or delay the draft. Only players who have valid choices available need to submit a pick.
      - Server-authoritative validation enforces that `itemType: 'pass'` is rejected with an error if valid draft options exist in the player's hand.
    - **Screen Structure (3 Zones):**
      - **Top Zone:** Seen elements strip (shows factions and tiles seen during draft: initially the 2 factions seen during ban phase + 5 tiles and 2 factions received now; no duplicates).
      - **Central Zone (Dominant):** Current draft hand containing the faction sheets and system tiles available to pick in this round.
        - **Consistent Faction Card Sizing:** When a single faction remains in the hand, its card retains the exact same size as when two factions are present (occupying 1 column in a 2-column grid, avoiding full-width enlargement).
      - **Bottom Zone:** Accumulator strip for elements picked by the player during the draft (initially empty).
    - **Hover Enlarged Previews (`DraftItemZoomPreview.jsx`):** Enlarged tooltip preview for all tiles and factions across all 3 zones.
      - Factions open a high-resolution, full-width sheet card preserving the 2800x1625 aspect ratio.
      - Tiles display enlarged system art, anomaly status, and wormhole types.
    - **Secret Status:** Hands are secret. Other players only see the count of picks made by each player.
    - **Completion & Transition (Full Hand Termination):**
      - The draft does NOT conclude after a fixed number of rounds. Passing a hand when quotas are full or no valid options exist does NOT reduce the number of picks a player receives.
      - The draft continues circulating hands round after round until **EVERY PLAYER HAS COLLECTED THEIR COMPLETE HAND** (all 7 required items: 3 Blue tiles, 2 Red tiles, 2 Factions in 4-8 player games; 10 required items: 6 Blue tiles, 2 Red tiles, 2 Factions in 3-player games).
      - Players whose hands are already full will continue to pass any incoming hands to other players who still need items.
      - Once all players in the room reach their full item quotas (or as a safety fallback if all hands are exhausted), the draft concludes and the room transitions to the `map_building` phase with players' drafted tiles forming their active building hands.
    - **Dev Toolbar:** Allows switching active seat between players for easy multi-seat debugging, fast-forwarding bans (`dev_autoban_room`), auto-drafting a single round with random valid picks (`dev_autodraft_round`), and randomly distributing all remaining draft elements among all participants to finish the draft immediately (`dev_autodraft_all`).

### Phase 2.1: Developer & Testing Toolbar (`DevToolbar.jsx`)
- **Single-Seat Quick Testing:**
  - **⚡ Auto-Fill Lobby & Start Draft:** Emits `dev_autofill_room` to immediately assign all unassigned seats with mock players and advance the room to `map_building` (or next phase) with speaker selection.
  - **🔄 Reset Room to Lobby:** Emits `dev_reset_room` to wipe claims and restore `lobby` status for clean re-runs.
  - **Seat Switcher (Control As...):** Switches the active user session in the current tab between Player 1..N on the fly, allowing full testing of turn order and placement rules from one window.
- **Multi-Tab Isolation:**
  - Users can append `?user=<id>` to the room URL (e.g. `/room/:roomId?user=p2`) or click the "+ Tab Player N" shortcut to open separate isolated player sessions without needing incognito windows.

### Phase 3: Map Building Interface & Board Geometry (`MapGrid.jsx`, `PlayerHandPanel.jsx`)
1. **Hexagonal Grid Geometry (Flat-Topped TI4 Standard):**
   - Flat-topped regular hexagons: Width $2R$, Height $H = \sqrt{3}R$ ($R = 54\text{px}$). Top and bottom edges are horizontal flat lines.
   - Total of 37 hexes across 3 complete rings centered around Mecatol Rex (Tile 18 or 112):
     - **Ring 0:** 1 center hex (Mecatol Rex).
     - **Ring 1:** 6 hexes (sharing flat horizontal edges North and South).
     - **Ring 2:** 12 hexes (6 corners at radius $2$, 6 edge midpoints).
     - **Ring 3:** 18 hexes (6 outer corners + 12 intermediate edge hexes).
2. **Green Home System Tiles:**
   - The 6 outer corners of Ring 3 represent the 6 player Home Systems.
   - Styled in emerald green (`#064e3b` / `#059669` with `#34d399` stroke) replacing generic placeholders.
   - Each Home System displays the player's name in bold white, "HOME SYSTEM" label, speaker crown 👑 if speaker, and "YOU" badge for the viewing player.
   - Next to each Home System are two mini-hexagons:
     - **Blue Mini-Hex:** Displays remaining Blue tiles in hand (e.g. `3`).
     - **Red Mini-Hex:** Displays remaining Red tiles in hand (e.g. `2`).
3. **Player-Centric Dynamic Map Rotation:**
   - The map rotates so that the viewing player's home system is always oriented towards them (at the bottom / South position $(0, 3H)$).
   - If player slot is $V \in \{0..5\}$, coordinate rotation angle is $\theta = -V \times 60^\circ$ ($-V \frac{\pi}{3}$ rad).
   - Since $60^\circ$ is a 6-fold symmetry, the rotated grid aligns onto the hex lattice, while hex polygons remain upright so all player names and numbers remain horizontal and legible.
4. **Layout Optimization & 5-Tile Player Hand Panel:**
   - In `map_building` status, the layout splits into a compact left sidebar (room header, ready status, and player roster) and a large central game board.
   - Directly underneath the hex map is `PlayerHandPanel` displaying the player's 5 tiles (3 Blue and 2 Red; 6 Blue in 3-player), ready for selection and placement during their turn.
5. **Post-Draft Factions Display (`room.settings.gameMode === 'draft'`):**
   - When entering map creation following the draft phase (and strictly NOT for random map generation), each player possesses their 2 drafted factions.
   - While these factions play no active mechanical role during map building itself, they are prominently displayed in the side panel for the viewing player.
   - **Privacy Enforcement:** A player can only view their own 2 drafted factions; other players' factions remain secret.
   - **Enlarged Zoom Previews:** Faction cards feature both hover tooltip previews (`DraftItemZoomPreview`) and click modal inspection, rendering the full high-resolution faction sheet with race abilities, starting units, and technology.

### Phase 4: Draft / Placement Sequence (Snake Order):
1. **Draft Order:**
   - Starting from the Speaker: `1 -> 2 -> ... -> N -> N -> ... -> 2 -> 1 -> 1 -> ...`
   - Active player selects a tile from hand, clicks an available valid hex, reviews validation, and confirms with "Accept".
2. **Private Placement Preview (Local Trial Mode):**
   - When the active player selects a tile and selects a destination hex, the tentative placement preview is displayed **strictly on that player's screen**.
   - Other players (and spectators) see only the confirmed galaxy state and legal empty ring hexes; unconfirmed candidate placements are never broadcast or shown to opponents.
   - When switching perspective views or switching active seats in DevToolbar, preview state is isolated per player slot and hidden for non-active players (`isMyTurn: false`).
   - Confirmed placement occurs only when the active player clicks **"Accept"**, which emits `place_tile` to the server and broadcasts the updated `room_state` to all participants.
3. **Hex Placement Rules:**
   - **Rings Order:** Ring 1 (around Mecatol Rex) must be fully completed before Ring 2 can be placed. Ring 2 must be fully completed before Ring 3.
   - **Adjacency Restrictions:**
     - Anomalies cannot be adjacent to other anomalies (unless no other legal placement exists).
     - Alpha wormholes cannot be adjacent to Alpha wormholes (unless forced).
     - Beta wormholes cannot be adjacent to Beta wormholes (unless forced).
3. **Phase 4.5: Post-Map Faction Selection (`room.status === 'faction_selection'` for Draft Mode):**
   - **Post-Draft Trigger:** When all system tiles on the board are placed (`currentTurnIndex >= totalTilesToPlace`), if the room was created via Bag Draft (`room.settings?.gameMode === 'draft'`), the room transitions to the Faction Selection step instead of immediately jumping to the completed screen. (Random Map rooms skip this step and advance straight to `completed`).
   - **Screen Context:** This step occurs directly on the active map building screen (not on the final enlarged completed map view).
   - **Speaker Priority & Sequential Turn Order:**
     - The opportunity to choose a faction starts with the **Speaker** (`room.players[0]`, where `isSpeaker: true`).
     - The active player reviews their 2 drafted factions in an interactive panel directly below the completed map, selects one with a radio card, and confirms by clicking **"Confirm Faction Choice"** (`select_faction` socket event).
     - Upon confirmation, turn order advances sequentially from the Speaker to Player 2, Player 3, up to the last player (`0 -> 1 -> ... -> N-1`).
   - **Faction Home System Tile Image Display:**
     - Instead of displaying textual faction inscriptions or banners, when any player chooses their faction, that player's Home System hex immediately updates to display the official high-resolution illustration of that faction's Home System tile (`/tiles/ST_${homeTileId}.png`, mapped from `FACTION_HOME_SYSTEM_TILES`).
     - Unchosen home systems (or in games without draft) continue displaying the standard emerald green home system polygon with player name.
     - Home system tiles retain their distinct emerald border (`#34d399` / `#059669`), viewer glow, speaker crown 👑, and subtle player name indicator.
   - **Faction Sheet Hover Hint (Unchanged):**
     - Hovering over a Home System tile with a chosen faction displays the enlarged faction sheet preview from the draft (`DraftItemZoomPreview`), NOT an enlarged system tile. Clicking the home system opens the full modal faction sheet view.
   - **Transition to Completed:** Once the last player confirms their faction choice (`currentTurnIndex >= room.players.length`), the room status transitions to `'completed'`.

4. **Phase 5: Completed Map View & Perspective Rotation (`room.status === 'completed'`):**
   - **Expansive Proportional Viewport Display:** When all player hand tiles are placed, the application transitions to the completed map view. Hand tiles panel, placement action bar, and bottom guide captions are removed.
   - **Tight Hex ViewBox Framing:** In completed mode, SVG viewBox is dynamically cropped to `-348 -382 696 764` with `aspectRatio: '696 / 764'`, expanding the map so the top Home System tile sits right below the top header labels and the bottom Home System tile almost touches the bottom border of the board container.
   - **Cleaned Home Systems:** Mini red and blue tile count badges beside home systems are automatically hidden upon completion since all hand tiles are placed on the board.
   - **Left Sidebar - Map Creation Room Card:** Retains the compact room card with a dedicated **🔗 Copy Map Link** permalink button (`/room/:roomId`) that leads directly to the completed galaxy for players and spectators.
   - **Left Sidebar - Show Tile Numbers Checkbox:** Includes a dedicated "Show Tile Numbers" toggle checkbox (enabled by default) allowing users to turn system numbers on and off across all placed tiles.
   - **High-Contrast Tile Numbers Overlay:** When enabled, system numbers on tiles (including Mecatol Rex) are displayed in bold white text with a crisp 4px dark stroke outline (`paintOrder="stroke fill"` and drop shadow) ensuring maximum legibility over all system art images.
   - **Left Sidebar - Interactive Map Perspective Controls:** Provides an interface allowing users to rotate the board to view the galaxy from any player's perspective (orienting that player's Home System directly to the South / bottom position $(0, 3H)$). Includes single-click player seat buttons, counter-clockwise (`↺ -60°`) and clockwise (`↻ +60°`) step rotations, and a "My Seat" shortcut.

### 4-Player Map Layout & Hyperlanes:
1. **Pre-Placed Fixed Hyperlane Tiles:**
   - Hyperlanes are placed on both the South corridor ($d = 0$) and the North corridor ($d = 3$ rotated 180°):
     - **South Corridor ($d = 0$):** `ring1-0` (85A), `ring2-edge-0` (87A), `ring2-edge-5` (88A), `ring3-edge-0-1` (84A), `ring3-edge-5-2` (83A), `home-system-0` (86A).
     - **North Corridor ($d = 3$):** `ring1-3` (85A rotated 180°), `ring2-edge-3` (87A rotated 180°), `ring2-edge-2` (88A rotated 180°), `ring3-edge-3-1` (84A rotated 180°), `ring3-edge-2-2` (83A rotated 180°), `home-system-3` (86A rotated 180°).
2. **4 Player Home System Seating:**
   - **Player 1 (Speaker, P1):** North-East (`home-system-4`, Seat 4)
   - **Player 2 (P2):** South-East (`home-system-5`, Seat 5)
   - **Player 3 (P3):** South-West (`home-system-1`, Seat 1)
   - **Player 4 (P4):** North-West (`home-system-2`, Seat 2)
   - **Seat 0 & Seat 3:** Fixed Hyperlane tiles (Tile 86A).
   - Seat mappings defined by `FOUR_PLAYER_SEAT_TO_PLAYER_INDEX` and `FOUR_PLAYER_PLAYER_TO_SEAT_INDEX`.
3. **Draftable Tile Slots & Turns:**
   - 20 draftable hexes total ($4 \text{ players} \times 5 \text{ tiles in hand} = 20$ turns):
     - Ring 1: 4 playable hexes + 2 hyperlanes = 6 hexes.
     - Ring 2: 8 playable hexes + 4 hyperlanes = 12 hexes.
     - Ring 3: 8 playable edge hexes + 4 hyperlane edges + 2 hyperlane home systems + 4 player home systems = 18 hexes.
4. **Hyperlane Adjacency Rules:**
   - South corridor connects `ring1-1`, `ring1-5`, and `ring2-corner-0`, with outer connections between `ring3-edge-5-1` and `ring3-edge-0-2`.
   - North corridor connects `ring1-2`, `ring1-4`, and `ring2-corner-3`, with outer connections between `ring3-edge-2-2` and `ring3-edge-3-1`/`ring3-edge-3-2`.
   - Adjacency checks (anomalies and matching wormholes) adhere to these corridor networks.

### 5-Player Map Layout & Hyperlanes:
1. **Pre-Placed Hyperlane Tiles:**
   - Instead of 6 player slices, 1 slice (South) is replaced by 6 fixed hyperlane tiles:
     - `ring1-0` -> Tile **85A** (directly South of Mecatol Rex)
     - `ring2-edge-0` -> Tile **87A** (South-West in Ring 2)
     - `ring2-edge-5` -> Tile **88A** (South-East in Ring 2)
     - `ring3-edge-0-1` -> Tile **84A** (South-West in Ring 3)
     - `ring3-edge-5-2` -> Tile **83A** (South-East in Ring 3)
     - `home-system-0` -> Tile **86A** (directly South at Ring 3)
2. **5 Player Home System Seating:**
   - **Player 1 (Speaker, P1):** North (`home-system-3`)
   - **Player 2 (P2):** North-East (`home-system-4`)
   - **Player 3 (P3):** South-East (`home-system-5`)
   - **Player 4 (P4):** South-West (`home-system-1`)
   - **Player 5 (P5):** North-West (`home-system-2`)
3. **Draftable Tile Slots:**
   - 25 draftable hexes total ($5 \text{ players} \times 5 \text{ tiles in hand} = 25$ turns).
   - Hex `ring2-corner-0` (designated as spot **7**) is in the center of the hyperlane cluster and is a draftable Ring 2 slot.
4. **Hyperlane Adjacency Rules (enforced in `getHexNeighbors` and `checkTileViolations`):**
   - **Hex 1 (`ring1-1`)** and **Hex 2 (`ring1-5`)** are adjacent via hyperlane tile 85A.
   - **Hex 7 (`ring2-corner-0`)** is adjacent to **Hex 1, 2, 3, 4, 5, and 6** via hyperlanes.
   - **Hex 5 (`ring3-edge-0-2`)** and **Hex 4 (`ring3-edge-5-1`)** are adjacent via hyperlane tiles 84A-86A-83A.
   - All standard physical grid adjacencies between adjacent hexes remain intact.
   - Adjacency rules (no adjacent anomalies, no adjacent matching wormholes unless forced) strictly respect these hyperlane connections.

### 3-Player Map Layout (Symmetric Triangle with 8 Tiles Hand):
1. **Geometry & Excluded Hexes:**
   - Ring 0: Center hex (Mecatol Rex).
   - Ring 1: 6 hexes.
   - Ring 2: 12 hexes.
   - Ring 3: 9 active hexes (3 Player Home Systems + 6 immediately adjacent Ring 3 edge hexes).
   - Excluded Ring 3 spots (rendered as black outside space): 9 hexes (`home-system-1`, `home-system-3`, `home-system-5`, `ring3-edge-0-2`, `ring3-edge-1-1`, `ring3-edge-2-2`, `ring3-edge-3-1`, `ring3-edge-4-2`, `ring3-edge-5-1`).
2. **Player Home Systems & Adjacent Edge Hexes:**
   - Each player's Home System has **exactly 1 Ring 3 spot immediately adjacent on each side**:
     - **Player 1 (Speaker, index 0):** North-East (`home-system-4`), flanked by `ring3-edge-3-2` and `ring3-edge-4-1`.
     - **Player 2 (index 1):** South (`home-system-0`), flanked by `ring3-edge-5-2` and `ring3-edge-0-1`.
     - **Player 3 (index 2):** North-West (`home-system-2`), flanked by `ring3-edge-1-2` and `ring3-edge-2-1`.
3. **Hand Size & Tile Distribution:**
   - Each player receives **8 tiles**: **6 Blue tiles** (2 from each Tier in balanced mode, or 6 random) and **2 Red tiles**.
   - Total draft turns: $3 \times 8 = 24$ tiles, perfectly filling Ring 1 (6) + Ring 2 (12) + Ring 3 active edges (6) = 24 playable hexes.
4. **Player Rotation / Orientation:**
   - When viewing from a player's seat, rotation angle is $-S \times 60^\circ$ ($S \in \{4, 0, 2\}$), bringing that player's Home System directly to the bottom (South).
5. **Cleaned Visual Boundary:**
   - The outer circular dashed orbit line ($r = 3H$) is hidden in 3-player mode so that the empty space between the wings remains clean and open without an artificial dashed hoop cutting across the black void.

### 7-Player Map Layout & Distance-Based Rings (PoK Hyperlanes Standard):
1. **Board Geometry & Active 49-Hex Set:**
   - Asymmetric 8-column galaxy layout (columns -4 to +3, spanning 2 additional tiles horizontally compared to standard 6p map) utilizing standard PoK hyperlane corridors (85B, 84B, 90B, 88B, 86B, 83B).
   - Ring 0: Center hex (`center`, Mecatol Rex - Tile 18 / 112).
   - 6 Fixed Hyperlane Tiles:
     - `hl-85B`: Tile **85B** (col 0, row -1, directly North of Mecatol Rex).
     - `hl-84B`: Tile **84B** (col 0, row 1, directly South of Mecatol Rex).
     - `hl-88B`: Tile **88B** (col 1, row -2.5, North-East).
     - `hl-86B`: Tile **86B** (col 1, row 2.5, South-East).
     - `hl-90B`: Tile **90B** (col -1, row 0.5, South-West).
     - `hl-83B`: Tile **83B** (col -3, row -0.5, West).
2. **7 Player Home System Seating (Clockwise around perimeter):**
   - **Player 1 (Speaker, P1):** North (`home-p1`, col 0, row -4, Seat 0)
   - **Player 2 (P2):** North-East (`home-p2`, col 3, row -1.5, Seat 1)
   - **Player 3 (P3):** South-East (`home-p3`, col 3, row 1.5, Seat 2)
   - **Player 4 (P4):** South (`home-p4`, col 0, row 4, Seat 3)
   - **Player 5 (P5):** South-West (`home-p5`, col -3, row 2.5, Seat 4)
   - **Player 6 (P6):** West (`home-p6`, col -4, row 0, Seat 5)
   - **Player 7 (P7):** North-West (`home-p7`, col -3, row -2.5, Seat 6)
3. **Distance-Based Ring Classification & Placement Order:**
   - Rings are defined strictly by graph distance (steps) from Mecatol Rex:
     - **Ring 1:** Distance 1 from Mecatol Rex.
     - **Ring 2:** Distance 2 from Mecatol Rex.
     - **Ring 3:** Distance 3 from Mecatol Rex.
   - Placement rule strictly enforces: Ring 1 draftable hexes must be completely filled before Ring 2, and Ring 2 before Ring 3.
4. **Draft Turns & Completion:**
   - Total draftable slots: 35 hexes (7 players $\times$ 5 tiles = 35 turns).
   - Draft progresses in snake order until all slots are filled, then automatically transitions to `completed`.
5. **Framing & Viewport Display (Wide 8-Column Map):**
   - Because the 7-player map is 2 tiles wider (8 columns, $X \in [-434, 341]$ for hexes, up to $[-471, 377]$ with home system badges) and 9 rows tall ($Y \in [-483, 483]$, up to $\pm 527$ with badges):
     - **Draft Mode ViewBox:** `-500 -555 910 1110` (`aspectRatio: '910 / 1110'`), providing uniform ~30px margins on all 4 sides including the Home System Blue & Red hand badges.
     - **Completed Mode ViewBox:** `-455 -505 820 1010` (`aspectRatio: '820 / 1010'`), snugly framing all 49 hexes with ~22px padding.
     - **Viewport Scaling:** In draft mode, SVG `maxHeight` is constrained to `calc(100vh - 280px)` with `maxWidth: 720px` so the entire galaxy board, header bar, and bottom player hand panel comfortably fit within the user's viewport without excessive vertical scrolling. In completed mode, `maxHeight` expands to `calc(100vh - 120px)`.
   - Map stays upright matching reference orientation with viewing player highlighted.

---

## 3. Master Tile Catalog & Expansion Sets (`tileData.js`)

### Mecatol Rex:
- **Base Game & PoK:** Tile `18`
- **Thunder's Edge Active:** Tile `112`
- Helper: `getMecatolTileId(expansions)`

### Blue Tiles:
- **Base Game (21 tiles):**
  - IDs: `18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38`
  - Default Tier 1: `27, 28, 29, 30, 35, 37`
  - Default Tier 2: `26, 31, 33, 34, 36, 38`
  - Default Tier 3: `19, 20, 21, 22, 23, 24, 25, 32`
- **Prophecy of Kings (PoK) (16 tiles):**
  - IDs: `59, 60, 61, 62, 63, 64, 65, 66, 69, 70, 71, 72, 73, 74, 75, 76`
  - Default Tier 1: `69, 70, 71, 72, 75`
  - Default Tier 2: `62, 64, 65, 66, 73, 74, 76`
  - Default Tier 3: `59, 60, 61, 63`
- **Thunder's Edge (15 tiles):**
  - IDs: `97, 98, 99, 100, 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111`
  - Default Tier 1: `97, 101, 110`
  - Default Tier 2: `98, 99, 100, 105, 106, 107, 108`
  - Default Tier 3: `102, 103, 104, 109, 111`

### Red Tiles:
- **Base Game (12 tiles):** `39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50`
- **Prophecy of Kings (PoK) (6 tiles):** `67, 68, 77, 78, 79, 80`
- **Thunder's Edge (5 tiles):** `113, 114, 115, 116, 117`
- Helper: `getActiveRedTiles(expansions)`

### Anomalies:
- **Tiles:** `41, 42, 43, 44, 45, 67, 68, 79, 80, 81, 113, 114, 115, 116, 117`
- Helper: `isAnomaly(tileId)` (returns `boolean`)
- **Map Rule:** Two anomaly tiles cannot be placed adjacent to each other on the hex grid (unless forced by legal move exhaustion).

### Wormholes:
- **Alpha Wormholes:** `26, 39, 79, 102`
  - Helper: `hasAlphaWormhole(tileId)`
  - **Map Rule:** Two Alpha wormhole tiles cannot be placed adjacent to each other (unless forced).
- **Beta Wormholes:** `25, 40, 64, 113`
  - Helper: `hasBetaWormhole(tileId)`
  - **Map Rule:** Two Beta wormhole tiles cannot be placed adjacent to each other (unless forced).
- General Helper: `getWormholeType(tileId)` (returns `'alpha' | 'beta' | null`)

### Summary of Helper Functions in `tileData.js` (and re-exported via `blueTiles.js`):
- `getMecatolTileId(expansions)`: Returns `112` if Thunder's Edge active, else `18`.
- `getActiveBlueTiles(expansions)`: Returns sorted array of active blue tiles.
- `getDefaultTiersForExpansions(expansions)`: Returns Tier 1, 2, and 3 arrays for active expansions.
- `getActiveRedTiles(expansions)`: Returns sorted array of active red tiles.
- `isAnomaly(tileId)`: Fast Set lookup for anomaly tiles.
- `hasAlphaWormhole(tileId)` / `hasBetaWormhole(tileId)` / `getWormholeType(tileId)`: Wormhole classifications.

---

## 4. UI / UX Principles for Future Turns
1. **Language:** English only. No Cyrillic in user-facing UI labels, error alerts, placeholders, or buttons.
2. **Minimal Clutter:** Keep setup forms clean. Avoid displaying internal database IDs or verbose tile number ranges directly in high-level configuration options.
3. **Real-time Synchronization:** Maintain Socket.IO state on server (`server/index.js`), with reactive client updates in React.

---

## 5. Tile Image Assets Architecture
- **Location:** `client/public/tiles/` (and mirrored to `client/dist/tiles/` on build, with backup in root `/tiles`).
- **Archive Source:** Downloaded and extracted from Google Drive archive (ID `18z9SdJuj2m7aIm17IGoYe-SV4mtWUuBk`), containing 124 high-resolution tile images (`ST_*.png`).
- **Git Tracking:** Explicitly ignored in `.gitignore` (`client/public/tiles/`, `tiles/`) so binary image assets are never committed to GitHub.
- **Naming Convention:** `ST_{tileId}.png` (e.g. `ST_18.png` for Mecatol Rex, `ST_1.png` for Jord / Sol, etc.).
- **Server Route:** Express explicitly exposes `/tiles` via `express.static(path.resolve(__dirname, '../client/public/tiles'))` and `express.static(path.resolve(__dirname, '../tiles'))`.
- **UI Rendering & Fallback:** `HexTile` SVG component clips image via `<clipPath id="hex-clip-shape">`, applies crisp outline stroke overlay, and automatically falls back to vector polygon + text label if an image fails to load or is not present.

---

## 6. Server & VPS Deployment Architecture
- **Server Entry:** `server/index.js` listens on `process.env.PORT || 4000`.
- **Static Hosting:** When `client/dist` exists, Express serves static files and responds with `index.html` on wildcard routes.
- **Reverse Proxy Requirement (Nginx/Caddy on VPS):**
  - If Nginx sits in front, it must forward `/api/` and `/socket.io/` (with WebSocket upgrade headers `Upgrade` and `Connection "upgrade"`) to `http://127.0.0.1:4000` (or whatever `PORT` is configured in PM2).
  - Alternatively, Nginx can proxy all requests (`location /`) to `http://127.0.0.1:4000` since Express handles both static frontend and API/WebSocket routes directly.
- **Unprivileged User:** The app, PM2 and deployments run as the `ti4` user (no root, no sudo), which owns `/var/www/ti4_bag_draft`. Inspect the process with `sudo -iu ti4 pm2 list`. Autostart is the `pm2-ti4` systemd service.
- **Deployment:** Every push to `main` runs `.github/workflows/deploy.yml`, which connects as `ti4`, runs `npm ci --ignore-scripts`, builds the client and restarts PM2.
- **Dependencies:** Exact versions are pinned by the single root `package-lock.json` (npm workspaces). Run `npm install` in the repository root and commit the lock file whenever dependencies change; `npm ci` fails if it is out of date.
- **Untrusted Input:** Room creation input goes through `parseRoomOptions`, and socket handlers are registered with the `on` wrapper in `server/index.js`, so malformed messages cannot crash the process.
- **Production Nginx Config Template:**
  ```nginx
  server {
      listen 80;
      server_name _;

      location / {
          root /var/www/ti4_bag_draft/client/dist;
          index index.html;
          try_files $uri $uri/ /index.html;
      }

      location /api/ {
          proxy_pass http://127.0.0.1:4000;
          proxy_http_version 1.1;
          proxy_set_header Host $host;
          proxy_set_header X-Real-IP $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header X-Forwarded-Proto $scheme;
      }

      location /socket.io/ {
          proxy_pass http://127.0.0.1:4000;
          proxy_http_version 1.1;
          proxy_set_header Upgrade $http_upgrade;
          proxy_set_header Connection "Upgrade";
          proxy_set_header Host $host;
          proxy_set_header X-Real-IP $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header X-Forwarded-Proto $scheme;
      }
  }
  ```

---

## 7. Tile Placement Logic & Adjacency Rules

1. **Ring Order & Progression:**
   - Ring 1 (6 hexes surrounding Mecatol Rex) must be fully filled before any hex in Ring 2 can be placed.
   - Ring 2 (12 hexes) must be fully filled before any edge hex in Ring 3 can be placed.
2. **Adjacency Constraints:**
   - Anomaly tiles cannot be placed adjacent to other anomaly tiles.
   - Alpha wormhole tiles cannot be placed adjacent to Alpha wormholes.
   - Beta wormhole tiles cannot be placed adjacent to Beta wormholes.
3. **"No Other Choice" Exception ("Forced Placement"):**
   - Forced placement triggers **if and only if** the player has **no legal placement available** with **any tile** currently in their hand on **any available empty hex** in the current active ring (i.e. every hand tile would cause an adjacency violation on every available empty hex in the active ring).
   - If the player holds at least one tile in hand that can be legally placed on at least one empty hex in the active ring without violating adjacency rules, forced placement **does not** trigger, and placing any violating tile adjacent to another anomaly / matching wormhole is strictly rejected.
   - When forced placement is legitimately active (player has zero legal moves available across all hand tiles and empty ring hexes), the placement with violations is permitted (`forced: true`), the Accept button is enabled in amber, and the server validates and accepts the placement without errors or rejections.
4. **Placement Workflow & Error Handling:**
   - Active player selects a tile from hand (`PlayerHandPanel`). Temporary debug labels beneath hand tiles show Anomaly and Wormhole parameters.
   - Player clicks an eligible empty hex in the active ring (`MapGrid`).
   - Real-time validation feedback runs via `validatePlacement(placedTiles, targetHex, tileId, activeRing, allHexes, player)`.
   - An **Accept** button appears in the placement action bar alongside real-time validation feedback.
   - Clicking **Accept** confirms the choice (`place_tile` socket event), places the tile on the board, removes it from the player's hand, and advances the turn in snake order.
   - Any runtime socket error (e.g. `room_error`) is presented as a dismissible notification banner above the map rather than unmounting or crashing the room view.
5. **7-Player Neighborhood Adjacency Rules (`extraAdjacencyMap7`):**
   - Configured in `tileData.js` (both client and server) mapped to the exact 7-player board slot numbers (1-36 excluding home systems and hyperlanes):
     - Slot 6 (`ring-1-neg35`) <--> Slot 12 (`ring-2-neg2`)
     - Slot 6 (`ring-1-neg35`) <--> Slot 7 (`ring-1-neg15`)
     - Slot 7 (`ring-1-neg15`) <--> Slot 1 (`ring-0-neg3`)
     - Slot 8 (`ring-1-neg05`) <--> Slot 2 (`ring-0-neg2`)
     - Slot 28 (`ring-neg2-neg1`) <--> Slot 36 (`ring-neg4-neg1`)
     - Slot 29 (`ring-neg2-0`) <--> Slot 36 (`ring-neg4-neg1`)
     - Slot 22 (`ring-neg1-neg05`) <--> Slot 30 (`ring-neg2-pos1`)
     - Slot 22 (`ring-neg1-neg05`) <--> Slot 23 (`ring-neg1-pos15`)
     - Slot 9 (`ring-1-pos05`) <--> Slot 4 (`ring-0-pos2`)
     - Slot 10 (`ring-1-pos15`) <--> Slot 5 (`center`)
     - Slot 10 (`ring-1-pos15`) <--> Slot 11 (`ring-1-pos35`)
     - Slot 16 (`ring-2-pos2`) <--> Slot 11 (`ring-1-pos35`)
6. **8-Player Map Layout & Distance-Based Rings (PoK Hyperlanes Standard):**
   - Asymmetric/symmetric 9-column galaxy layout (columns -4 to +4, spanning 55 total hexes) matching the user reference blueprint.
   - **Total Hexes (55):**
     - 1 Center hex: `center` (Mecatol Rex, col 0, row 0, Ring 0).
     - 8 Home Systems: `home-p1` to `home-p8` clockwise around perimeter.
     - 6 Fixed Hyperlane Tiles: `hl-87A` (col 0, row -1), `hl-88A` (col 0, row 1), `hl-90B` (col 1, row -0.5), `hl-89B` (col -1, row 0.5), `hl-85B` (col 3, row 0.5), `hl-83B` (col -3, row -0.5).
     - 40 Draftable Ring System Slots: 8 in Ring 1, 16 in Ring 2, 16 in Ring 3.
   - **Display & Target Hex Format:**
     - Slots numbered sequentially 1–41 (matching column-major order with Mecatol Rex at Slot 3).
     - Every empty spot displays both primary label `Slot ${num}` and secondary label `${id} • R${ring}`.
     - When clicked, the bottom placement bar displays `Target Hex: Slot ${num} (${id})`.
     - ViewBox: `-490 -515 980 1030` (`aspectRatio: '980 / 1030'`).
   - **8-Player Neighborhood Adjacency Rules (`extraAdjacencyMap8`):**
     - Slot 28 (`ring-neg1-pos15`) <--> Slot 27 (`ring-neg1-neg05`)
     - Slot 35 (`ring-neg2-pos1`) <--> Slot 27 (`ring-neg1-neg05`)
     - Slot 8 (`ring-1-neg15`) <--> Slot 9 (`ring-1-pos05`)
     - Slot 9 (`ring-1-pos05`) <--> Slot 15 (`ring-2-neg1`)
     - Slot 41 (`ring-neg4-neg1`) <--> Slot 33 (`ring-neg2-neg1`)
     - Slot 41 (`ring-neg4-neg1`) <--> Slot 34 (`ring-neg2-0`)
     - Slot 16 (`ring-2-0`) <--> Slot 23 (`ring-4-pos1`)
     - Slot 17 (`ring-2-pos1`) <--> Slot 23 (`ring-4-pos1`)
   - **8-Player Dynamic Player Perspective & Map Rotation:**
     - When switching between players (clicking on a player in the Table Seating Order, lobby perspective list, or using the ↻/↺ rotation controls), the board rotates so that the selected player's home system is positioned at the bottom (South, facing Mecatol Rex) using hex-grid aligned 60° increments (`bestK * Math.PI / 3`), preserving flat-topped hex geometry and upright text labels.
     - Hyperlane tiles counter-rotate by `+thetaDeg` to maintain correct hyperlane corridor alignment.
     - Step rotation controls (CW/CCW) use modulo `totalSlots` (8) to smoothly cycle across all player seats.
     - ViewBox updated to `-500 -540 1000 1080` to cleanly accommodate all rotations and the remaining tile count badges without clipping.


