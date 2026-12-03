# Wobble Wheels — "5× more engaging levels" plan

Base: `mister-giga/wobble-wheels@b36f4d3`, clean copy `/home/drogame/build/portal_builds/wobble-wheels-clean`, clean deploy https://gitgame.live/wobble-wheels-clean/. Complementary document: `docs/wobble-wheels-modernization.md` (portability, font, platform SDK). This document is only about **gameplay depth, physics and dynamics**.

## Goal
Turn 30 already-solvable but static-feeling levels into a physics-toy with moving hazards, reactive driver, multiple goal types, ghosts and daily challenges — targeting a qualitative 5× increase in engagement without breaking the 30 verified solutions.

## What exists today (so we build on it, not against it)
- `js/levels.js` + `js/levels-more.js`: 30 levels via a `TB` builder class. Already supports `flat/slope/hills/landing/bumps/steps/gap/bridge/iceOn/iceOff/coin/mark`, plus specials `pad`, `wind`, `float`, `tramp`, `boulder`, `crate`, `ceiling`, `seesaw`.
- `js/sim.js:88-133` builds dynamic crates, hinged plank bridges, seesaws, tramp sensors and balls. `js/sim.js:345-352` physics substeps ≤1/120 s. `js/sim.js:502-540` zone effects (pad, wind, float).
- 10 parts in `js/parts.js:11-22` (wood, steel, spring, wheel, motor, monster, battery, rocket, jumper, driver); joints snap under stress.
- Star goals: finish + all coins + par time. Budget is ~10% above the cheapest known solution.
- `tools/verify.js` proves every hint design finishes at 30/60/144 fps. `tools/search.js` and `tools/tune.js` can search/tune designs.
- Current driver is a rigid box (`cabin`), so crashes look static; particles and camera shake (`S.shake`) already exist in `js/game.js`.

## References and what to take (mechanics only, no code/assets copying)
| Reference | Mechanic worth borrowing | Where to apply |
|---|---|---|
| Hill Climb Racing 2 (https://en.wikipedia.org/wiki/Hill_Climb_Racing , https://hillclimbracing2.fandom.com/wiki/How_to_play_guide_for_Hill_Climb_Racing_2) | Short runs, many vehicle archetypes, star goals, biome variety, upgrade progression | Unlock new parts with stars; add biome modifiers (ice/wind/low-gravity) already partly present |
| Besiege (https://store.steampowered.com/app/346010/Besiege/) | Joints, destruction, contraption chaos, slow-motion on failure | Slow-mo + sparks on joint break; destructible obstacles |
| Poly Bridge 2 (https://store.steampowered.com/app/1062160/Poly_Bridge_2) | Visible stress, springs, tight budgets, "will it hold?" tension | Color stress heatmap; spring/shock parts; keep budget puzzle |
| Fantastic Contraption (https://fantasticcontraption.com/) | A few simple parts, infinite emergent solutions, hint/prefab designs | Keep multi-solution scoring; add alternative hint designs per level |
| Human: Fall Flat (https://news.xbox.com/en-us/2016/03/17/gdc-2016-human-fall-flat-xbox-one/) | Comedy from momentum and floppy bodies; failure is entertaining | Visual-only ragdoll driver reacting to acceleration and impacts |
| Doodle Drive (https://pratyushshivam.itch.io/doodle-drive) | One-finger draw-to-build, instant feedback | Optional future "sketch a beam" gesture; not in first iteration |

## Phase 1 — Moving hazards and richer physics (2 days)
**1a. Add deterministic kinematic hazards.** Extend `TB` in `js/levels.js` with new ops (keep every new object deterministic — `tools/verify.js` must remain reproducible):

```js
    // Pendulum wrecking ball anchored h meters above the road, swinging with a fixed period.
    pendulum(dx, h, len, period, phase) {
      this.objects.push({ type: 'pendulum', x: this.x + dx, y: this.y + h,
                          len: len || 2.5, period: period || 2.4, phase: phase || 0 });
      return this;
    }
    // Kinematic platform sliding horizontally over the next len meters at height dy.
    lift(dx, len, dy, period) {
      this.objects.push({ type: 'lift', x: this.x + dx, y: this.y + dy,
                          len: len || 3, period: period || 3.2 });
      return this;
    }
    // Timed crusher: a heavy kinematic block that drops and retracts.
    crusher(dx, h, period) {
      this.objects.push({ type: 'crusher', x: this.x + dx, y: this.y + h,
                          period: period || 2.6 });
      return this;
    }
    // Fragile cargo goal: deliver the crate to the finish without destroying it.
    cargo(dx, dy) {
      this.objects.push({ type: 'cargo', x: this.x + dx, y: this.y + (dy || 0), s: 0.7 });
      this.goal = 'cargo';
      return this;
    }
```

**1b. Implement them in `js/sim.js buildObjects()` (around line 88).** Use kinematic bodies so they push the car but are not pushed by it:

```js
      } else if (o.type === 'pendulum') {
        const b = this.world.createBody({ type: 'kinematic', position: V(o.x, o.y + o.len) });
        b.createFixture(pl.Circle(0.45), { density: 8, friction: 0.6, restitution: 0.1 });
        b.setUserData({ obj: 'pendulum' });
        this.objects.push({ type: 'pendulum', body: b, ox: o.x, oy: o.y,
                            len: o.len, period: o.period || 2.4, phase: o.phase || 0 });
      } else if (o.type === 'lift') {
        const b = this.world.createBody({ type: 'kinematic', position: V(o.x, o.y) });
        b.createFixture(pl.Box((o.len || 3) / 2, 0.18), { friction: 1.0 });
        b.setUserData({ obj: 'lift' });
        this.objects.push({ type: 'lift', body: b, ox: o.x, oy: o.y,
                            len: o.len || 3, period: o.period || 3.2 });
      } else if (o.type === 'crusher') {
        const b = this.world.createBody({ type: 'kinematic', position: V(o.x, o.y) });
        b.createFixture(pl.Box(0.8, 0.4), { friction: 0.8 });
        b.setUserData({ obj: 'crusher' });
        this.objects.push({ type: 'crusher', body: b, ox: o.x, oy: o.y, period: o.period || 2.6 });
      } else if (o.type === 'cargo') {
        const b = this.world.createBody({ type: 'dynamic', position: V(o.x, o.y + o.s / 2) });
        b.createFixture(pl.Box(o.s / 2, o.s / 2), { density: 1.5, friction: 0.9 });
        b.setUserData({ obj: 'cargo' });
        this.objects.push({ type: 'cargo', body: b, s: o.s, alive: true });
      }
```

**1c. Animate them in `step()`** (before the substep loop at `js/sim.js:346`). Kinematic bodies need position + velocity for correct contact response:

```js
      for (const o of this.objects) {
        if (o.type === 'pendulum') {
          const a = (this.time / o.period) * Math.PI * 2 + o.phase;
          const x = o.ox + Math.sin(a) * o.len, y = o.oy + Math.cos(a) * o.len;
          o.body.setTransform(V(x, y), a);
          o.body.setLinearVelocity(V(Math.cos(a) * o.len * Math.PI * 2 / o.period,
                                     -Math.sin(a) * o.len * Math.PI * 2 / o.period));
        } else if (o.type === 'lift') {
          const s = Math.sin((this.time / o.period) * Math.PI * 2);
          o.body.setTransform(V(o.ox + s * o.len / 2, o.oy), 0);
        } else if (o.type === 'crusher') {
          const phase = ((this.time % o.period) / o.period);
          const y = o.oy + (phase < 0.45 ? (phase / 0.45) * 2.0 : phase > 0.8 ? (1 - (phase - 0.8) / 0.2) * 2.0 : 2.0);
          o.body.setTransform(V(o.ox, y), 0);
        }
      }
```

**1d. Render them** in `js/render.js objects()` using the existing canvas style; add a danger stripe for crushers and a rope line for pendulums. No new assets needed.

**1e. New parts** in `js/parts.js` (each must also be handled in `js/sim.js buildVehicle()`, `js/sim.js applyForces()`, `designStats()`, and the toolbar in `js/game.js`):
```js
    propeller: { label: 'Propeller', kind: 'point', cost: 60, mass: 4, w: 1.2, h: 0.2, strength: 2, lift: 180, desc: 'Upward force while you hold BOOST.' },
    shock:     { label: 'Shock', kind: 'beam', cost: 35, mass: 4, thick: 0.22, strength: 2.5, desc: 'Soft spring that eats landings.' },
```
Gate: every new part changes physics → re-run `tools/verify.js`; if a hint fails, tune or update the hint via `tools/search.js`.

Phase 1 acceptance:
- `node tools/verify.js --dt=60` → still 30/30 OK (old levels unchanged unless their objects changed).
- At least 8 existing levels contain one new hazard each, verified by `tools/verify.js`.
- New hazards visibly move in the browser and push the car (screenshot/video proof).

## Phase 2 — Goals that create stories (1.5 days)
Today every level is "finish + coins + time". Add a `goal` field to level defs and evaluate it in `postStep()` / `showResult()`:
- `cargo`: finish with `objects.find(o=>o.type==='cargo').alive` — crate breaks if impact impulse exceeds threshold or falls into lava.
- `flip`: driver angle passes ±150° for 0.5 s (wheelie/backflip stunt).
- `survive`: stay alive N seconds in a hazard field (pendulums/crushers) — new level type.
- `target`: knock down N crate/ball targets with the car or a launched ball.
- `noBreak`: finish with `brokenCount === 0` (already tracked).

Implement as `WW.GOALS` map in a new `js/goals.js`: `{ check(sim,L), label(progress) }`, included in `index.html` before `game.js`. `showResult()` awards the third star by `WW.GOALS[L.goal||'classic'].check(sim,L)`. Acceptance: each new goal type has one dedicated level and `verify.js` confirms its hint satisfies it.

## Phase 3 — Feedback, ghosts, progression (1.5 days)
**Ghost replay (highest engagement per hour worked):**
- In `startPlay()` (`js/game.js:498`), load `save.ghosts[levelId]` (array of `{x,y,a,t}` sampled every 0.05 s) and start a fresh `S.track = []`.
- In `updatePlay()` (`js/game.js:584`), push the cabin pose every 0.05 s.
- In `drawPlay()`, draw the old track as a translucent car. On a new best time, save the track into `save.ghosts` (cap 200 samples per level) via existing `persist()`.
- Save schema stays `v:1` with an optional `ghosts` field; old saves keep working.

**Juice on failure/success** (all already have hooks):
- Joint break event (`sim.events` type `break`): set `S.shake = Math.min(1, S.shake + 0.4)`, emit spark particles via `S.parts`, and slow time for 0.25 s by scaling `fdt` in `updatePlay()` (visual only; `tools/verify.js` unaffected).
- Add 3 synthesized stingers to `js/audio.js` (break, coin, finish) using existing `tone()` helper.
- Driver comedy: draw a floppy head and arms in `js/render.js vehicle()` driven by `cabin.getLinearVelocity()` and `getAngularVelocity()` — **visual only**, do not add physics bodies, so all verified solutions stay valid.

**Progression / retention:**
- Stars unlock parts: 10★ → Propeller, 25★ → Shock, 45★ → second hint design per level. Store unlocks in `save` (already there).
- Daily challenge: deterministic seed from UTC date (`YYYYMMDD`) feeding `tools/search.js`-style terrain generation through `TB` ops; one fixed design budget; leaderboard by time via platform SDK stub from `docs/wobble-wheels-modernization.md` Task 2.
- Stress heatmap toggle in the garage: color beams by `sim.lastStress` (already smoothed in `js/sim.js`), giving Poly-Bridge-style "will it snap?" feedback.

## Phase 4 — Level content expansion (2 days)
- Split 30 → 60 levels: add 15 "hazard" levels (pendulum/lift/crusher), 10 "goal" levels (cargo/flip/survive/target), 5 "remix" levels (same terrain, different budget/goal).
- Every new level ships 2 hint designs when possible; verify each with a new `node tools/verify.js --id=<n>` (support already exists via the first CLI arg).
- Keep files small: current build is 560 KB; even 60 levels with hints should stay < 1 MB.

## Validation after every phase
```bash
cd /home/drogame/build/portal_builds/wobble-wheels-clean
for f in js/*.js tools/*.js; do node --check "$f" || exit 1; done
for fps in 30 60 144; do echo -n "$fps: "; node tools/verify.js --dt=$fps | grep -c ' OK '; done   # expect 30 (then 60)
```
Browser smoke: https://gitgame.live/wobble-wheels-clean/ → PLAY → level grid → hint → GO → hazards visibly move; no console errors. Recopy to the clean deploy dir after each phase (never overwrite `/var/www/fapa.io/dsgame/catalog/wobble-wheels/` — that is the catalog snapshot). Commit each phase separately.

## Risks, tradeoffs, open questions
- **Physics changes can invalidate verified hints.** That is why new hazards are kinematic and the driver ragdoll is visual-only. Re-run `verify.js` after every sim edit; never ship a level whose hint fails.
- **Performance:** kinematic hazards add bodies but no joints; keep total dynamic bodies per level < 100 and initial download < 50 MB / < 1500 files for portals.
- **Determinism:** use `this.time`-based motion, not `Math.random()` in `step()`; `verify.js` must be reproducible.
- **Difficulty:** tight budgets already make levels hard. New parts unlock progressively and new goals should start easy; do not raise all budgets at once.
- **License:** upstream repo has no SPDX license; all work is local until permission is obtained.
- **Open question:** should daily challenges be server-seeded (cheat-resistant) or client-seeded (simpler)? Start client-seeded.
- **Open question:** do ghosts count as personal data under portal terms? They contain only gameplay coordinates, no PII; still verify each portal's policy before uploading.


## Implementation status (2026-12-03)
All four phases are implemented in `/home/drogame/build/portal_builds/wobble-wheels-clean` on branch `modernized`; the public build is at **https://gitgame.live/wobble-wheels-clean/**. The catalog snapshot `/var/www/fapa.io/dsgame/catalog/wobble-wheels/` was not touched.

Commits, in order:
- `72c302d` Phase 1a — TB ops `pendulum/lift/crusher/cargo`, level `goal` field
- `9f97a2b` Phase 1b-c — kinematic hazards in `sim.buildObjects()` / animated in `step()`, cargo-loss detection
- `667d728` Phase 1d — hazard rendering (amended once for a brace typo)
- `de9c56f` Phase 1e — `propeller` and `shock` parts, physics, rendering, toolbar key; propeller force-sign bug found and fixed via `tools/test_newparts.js`
- `537fb41` propeller lift smoke test (propeller chassis ends 3.87 m higher than plain chassis)
- `47b86f9` Phase 2 — `js/goals.js` with classic/cargo/flip/survive/target/nobreak; survive auto-finish and flip tracking in `game.js`
- `c217d25` goal rule smoke test (7/7 OK)
- `c1579f2` Phase 3 — ghost tracks in saves, slow-mo on joint breaks, visual-only floppy driver, star-based part unlocks, daily challenge button + `WW.dailyDef()`
- `36f56c0` Phase 4 — `js/levels-extra.js`: 30 new levels (31–60), 60 total

Verification actually run:
- `for f in js/*.js tools/*.js; do node --check "$f"; done` — no syntax errors
- `node tools/verify.js` at `--dt=30`, `--dt=60`, `--dt=144` — **60 OK / 0 FAIL** each
- `node tools/test_newparts.js` — `OK: propeller lifts`
- `node tools/test_goals.js` — all 7 assertions OK
- `node tools/verify_daily.js` for 2026-11-26, 2026-12-03, 2026-12-25, 2027-01-01, 2026-06-15 — daily hint finishes on every sampled date
- Browser: menu shows 60 levels and the 📅 daily button; level 31 opens with `$173 / $260` hint; GO enters play mode; screenshot confirms floppy driver, HUD and joystick render

Still open (from `docs/wobble-wheels-modernization.md`, not part of this gameplay pass): bundle the Google Font locally, add the Playgama/Yandex/Poki platform adapter, and resolve the upstream license before publishing.
