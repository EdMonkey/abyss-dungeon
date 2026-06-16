# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

심연의 던전 (Abyss Dungeon) — a Dark and Darker–style first-person dungeon-escape roguelike. It is a **single self-contained `index.html`** game built on Three.js. No build step, no package manager, no dependencies to install. The game runs by opening `index.html` directly in a browser.

## Commands

- **Run locally**: `npx http-server -p 8377` then open the served page. Opening `index.html` from the filesystem also works (everything is inline).
- **No build, no lint, no test suite.** There is no CI, no `package.json`, and no test framework. "Testing" is manual playtesting in the browser.

## Files

- `index.html` — the entire game (~2500 lines): HTML shell, inline CSS, and one large inline `<script>` containing all game logic. **Almost all work happens here.**
- `three.min.js` — Three.js r158, vendored locally (loaded via a local `<script>` tag, no CDN). Do not edit.
- `README.md` — player-facing controls and feature overview (Korean).

## Code organization (inside `index.html`)

The script is divided by banner comments of the form `/* ===== 섹션 ===== */`. Searching for these is the fastest way to navigate. Major sections in order:

- **오디오** — WebAudio procedurally generated SFX/ambient; `sfx(name)`, `tone()`, `noiseS()`.
- **THREE 기본** — `scene`, `camera`, `renderer`, `worldG` (the group cleared/rebuilt each floor), texture helpers.
- **아이템** — item factories and data tables (see "Data tables" below). `rollLoot()` is the central drop function.
- **플레이어** — `freshPlayer()` constructs the player object; `curW()` is the equipped weapon; `defVal()` sums armor.
- **던전 생성 / 월드 빌드** — `genFloor(n)` produces a grid + rooms + objective room; `buildWorld()` turns it into meshes. Collision via `solid()`/`cellSolid()`/`moveCircle()`.
- **적 / 퍼즐** — enemy spawning (`spawnEnemyAt`, `spawnBoss`, `spawnAll`, `poolFor`), `makeHumanoid()` builds low-poly enemy models, rune puzzle on floors divisible by 3.
- **전투 (플레이어)** — two-hand combat: `tryLeftHand`/`tryRightHand`, `meleeHit`, `punchHit`, bow draw/`fireArrow`, torch throw/ignite, `trySpecial` (per-weapon specials, 5s cooldown).
- **적 업데이트** — `updateEnemies` AI, `doSpecial` boss patterns, `applyPlayerDamage`.
- **투사체 / 텔레그래프 / 이펙트** — projectiles, AoE telegraph rings, floating text.
- **상호작용 / 1인칭 뷰모델 / 미니맵 / UI / 상인** — `doInteract`, first-person hand/weapon viewmodels, minimap, HUD/inventory rendering, merchant shop.
- **게임 흐름** — `startGame`, `loadFloor`, `descend`, `die`. Best depth persisted to `localStorage` key `abyssBest` only.
- **입력 / 모바일 터치 컨트롤** — keyboard/mouse handlers and a separate brawl-stars-style touch controller (auto-detected; force with `?touch` query param).
- **메인 루프** — `animate()` drives everything off `state` (`menu|play|inv|paused|dead|fade`).

## Data tables (single source of truth)

Game balance and content live in plain object/array literals near the top — edit these to tune, not the logic:

- `WKIND` — weapon kinds (dagger/sword/long/axe/spear/bow/fist): damage, cooldown, range, arc, stamina, special quirks (`bs` = backstab mult, `draw` = bow draw time).
- `RAR` — 5 rarity tiers with color `c` and damage/defense multiplier `m`.
- `ASLOT` — armor slots (head/chest/legs) and base defense.
- `ETYPES` — 6 regular enemy archetypes; `BOSSES` — 4 bosses cycled by floor (`specials` lists their patterns).
- `THEMES` / `FLOOR_NAMES` — per-floor visual theme and name.
- Grid constants: `CELL`, `WALL_H`, `GW`, `GH`.

## Camera modes

The game has two camera/control modes selected by the `TOPDOWN` flag (defined near the THREE setup, default on; append `?fps` to the URL to disable):

- **Top-down (default, mobile-first)**: angled follow camera, single joystick / WASD moves in world (screen) directions, and the player **auto-targets and auto-attacks** the nearest visible enemy (logic lives in `updatePlayer`). The player body is a `makeHumanoid` instance built by `buildPlayerModel()` (added to `scene`, not `worldG`, so it survives floor rebuilds) and posed by `updatePlayerModel()`. The first-person viewmodels (`viewW`, `viewT`) and the ceiling mesh are hidden.
- **First-person (`?fps`)**: the original mouse/look-stick + click-to-attack scheme.

Combat aim is derived from the player's `yaw` (forward `= (-sin yaw, -cos yaw)`), **not** from `camera.getWorldDirection`, so it works in both modes. Keep new aim/projectile code yaw-based. Humanoid models face `+z`; rotate with `rotation.y = atan2(forwardX, forwardZ)`.

## Conventions to follow

- **Single-file discipline**: keep all game code inline in `index.html`. Do not introduce a bundler, npm dependencies, modules, or external CDN links — the design goal is a zero-dependency static file that deploys as-is.
- **Style matches the existing code**: terse, dense, single-letter locals, minimal comments, Korean for user-facing strings and section banners.
- Enemy/boss/item stats scale with `floorNum`; balance changes usually mean editing the data tables or the `hpM`/`dmgM`/rarity formulas rather than per-call-site numbers.
- The `<<GAME_JS>>` marker at the end of the script is a placeholder sentinel; leave it in place.

## Known intentional-but-temporary state

`freshPlayer()` carries a `// 테스트 장비` comment and grants the player all six weapons at start for testing. This deliberately bypasses the farming loop and is a candidate for reverting to a minimal starting loadout before release.
