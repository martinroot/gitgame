# Wobble Wheels — review and modernization plan

Source: `https://github.com/mister-giga/wobble-wheels` @ `b36f4d3` (2026-10-07). Clean copy: `/home/drogame/build/portal_builds/wobble-wheels-clean`. Clean public deploy: **https://gitgame.live/wobble-wheels-clean/**. The copy in `/var/www/fapa.io/dsgame/catalog/wobble-wheels` is byte-identical except for the repo's `docs/` folder, so the catalog is not stale.

Complementary document: `docs/wobble-wheels-levels-modernization.md` covers gameplay depth, physics, dynamic hazards and level expansion.

## Review summary

**Verdict:** unusually solid for a vibe-coded game. It is static, dependency-light (planck.min.js only), has 30 levels with auto-proven solutions, real mobile + desktop input, and no runtime network calls except a Google Font. Suitable as the first portal pilot once the small blockers below are fixed.

### Verified facts (real commands, real output)
- `node --check` on every `js/*.js` and `tools/*.js`: no syntax errors.
- `node tools/verify.js` → 30 levels `OK`, 0 failures; also 30/30 OK at `--dt=30`, `--dt=60`, `--dt=144`.
- Browser: menu renders, `PLAY` opens level select with **30 buttons**, first level opens garage, `💡` loads the example vehicle (`$173 / $200`), `GO!` switches to play screen. Headless harness throttles `requestAnimationFrame` (1 tick in 4 s), so HUD time stayed 0.0 there — this is a harness artifact, not a game bug; physics proof is `tools/verify.js`.
- Clean deploy returns HTTP 200 and renders the title/menu screenshot.

### Strengths
- `js/sim.js:345-352` — physics uses substeps of at most 1/120 s, so 30/60/144 Hz behave the same; verified by `verify.js`.
- `js/game.js:13-22` — localStorage read/write wrapped in try/catch (incognito-safe); save schema versioned `v:1`.
- `js/game.js:535-568` — touch joystick with pointer capture plus multi-touch BOOST/JUMP buttons; `js/game.js:830-850` — keyboard, blur and visibilitychange handled.
- `js/audio.js:10-20` — sounds are synthesized with WebAudio, no audio files or network fetches.
- 30 hand-made levels, hint designs stored in level defs, per-level star goals (finish / coins / par time). Budgets are tight (~10% above cheapest known solution) — intentional difficulty.
- No external links, no analytics, no third-party SDKs in the game build.

### Issues found (severity, exact location)
1. **P0 — external font request.** `index.html:16-18` loads `fonts.googleapis.com` / `fonts.gstatic.com`. Poki forbids external requests; other portals may flag it. Bundle locally or drop the webfont.
2. **P0 — license gate.** GitHub API returns 404 for `/license` on this repo (no SPDX file). Get explicit redistribution permission before uploading to Playgama/Y8/etc.
3. **P1 — silent render failures.** `js/game.js:853-866`: the frame loop catches any exception, logs `console.error`, and keeps calling rAF forever. A broken level will freeze visibly with a spamming console and no user feedback.
4. **P1 — unescaped HTML in modals.** `js/game.js:83-95` and the result modal at `:761` interpolate strings with `innerHTML`. All current callers use internal strings, so no exploit today, but a user-editable design/map name would become an injection point.
5. **P1 — no platform adapter.** There are no gameplay events for Playgama Bridge / Yandex SDK / Poki SDK. Monetization requires `gameplayStart/Stop`, ad breaks, and rewards to be called from the game at natural points.
6. **P2 — PWA claim incomplete.** `manifest.webmanifest` exists, but there is no service worker registration anywhere; offline play is not implemented. `apple-touch-icon` points at `icon.svg`, which iOS may ignore.
7. **P2 — accessibility.** `index.html:6` sets `user-scalable=no`; pinch-zoom is disabled. Keep `touch-action:none` on the canvas, but allow page zoom.
8. **P2 — maintainability.** Everything hangs off `window.WW` with 10 plain `<script>` tags; files use CRLF endings; `js/render.js` is 954 lines. Fine for shipping as-is, harder to extend safely.
9. **P3 — no telemetry/retention loop.** No events for level start/finish/fail/break, so portal RPM optimization would be guesswork.

## Modernization tasks (ordered, bite-sized)

### Task 1 — Remove the external font (P0, 15 min)
Recommended: bundle Fredoka locally.
```bash
cd /home/drogame/build/portal_builds/wobble-wheels-clean
mkdir -p fonts
curl -s -A 'Mozilla/5.0' 'https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&display=swap' \
  | grep -oE 'https://fonts.gstatic.com/[^)]+\.woff2' | sort -u \
  | while read -r u; do curl -sL "$u" -o "fonts/$(basename "${u%%\?*}")"; done
ls fonts   # pick the latin woff2 file name
```
Delete `index.html:16-18`. Add to the top of `style.css` (replace the filename with the real one from `ls fonts`):
```css
@font-face{
  font-family:Fredoka;
  src:url('fonts/fredoka-latin.woff2') format('woff2');
  font-weight:500 700;
  font-display:swap;
}
```
Acceptance: `grep -r 'fonts.googleapis\|fonts.gstatic' . --include='*.html' --include='*.css'` → no matches; the clean deploy still shows the same logo font.

### Task 2 — Add a platform adapter (P0, 30 min)
Create `js/platform.js` (include it in `index.html` before `js/game.js`, after `js/icons.js`):
```js
// Optional platform hooks. Everything is guarded: local builds keep working.
(function () {
  const WW = (globalThis.WW = globalThis.WW || {});
  const q = new URLSearchParams(location.search);
  const name = q.get('platform') || 'local';
  function call(root, path) {
    const fn = path.split('.').reduce((o, k) => (o ? o[k] : null), root);
    if (typeof fn === 'function') {
      try { return fn.apply(root, [].slice.call(arguments, 2)); } catch (e) { /* ignore */ }
    }
    return Promise.resolve();
  }
  WW.Platform = {
    name,
    gameplayStart() {
      if (name === 'poki') call(window.PokiSDK, 'gameplayStart');
      if (name === 'crazygames') call(window.CrazyGames, 'SDK.game.event', 'gameplayStart');
    },
    gameplayStop() {
      if (name === 'poki') call(window.PokiSDK, 'gameplayStop');
      if (name === 'crazygames') call(window.CrazyGames, 'SDK.game.event', 'gameplayStop');
    },
    fullscreenBreak(done) {
      if (name === 'yandex' && window.ysdk) {
        call(window.ysdk.adv, 'showFullscreenAdv', { callbacks: { onClose: done } });
      } else if (name === 'poki') {
        call(window.PokiSDK, 'commercialBreak').then(done, done);
      } else if (name === 'crazygames') {
        call(window.CrazyGames, 'SDK.ad.requestAd', 'midgame', { adFinished: done, adError: done });
      } else { done(); }
    },
    rewardedBreak(onReward) {
      if (name === 'yandex' && window.ysdk) {
        call(window.ysdk.adv, 'showRewardedVideo', { callbacks: { onRewarded: onReward } });
      } else if (name === 'poki') {
        call(window.PokiSDK, 'rewardedBreak').then((ok) => { if (ok) onReward(); });
      } else if (name === 'crazygames') {
        call(window.CrazyGames, 'SDK.ad.requestAd', 'rewarded', { adFinished: onReward, adError: function () {} });
      } else { onReward(); }
      // Playgama Bridge: fill from its current docs; leave as a no-op until verified.
    },
  };
})();
```
Wire into `js/game.js`:
- in `startPlay()` (~line 498) call `WW.Platform.gameplayStart();`
- in `showResult()` (~line 761) call `WW.Platform.gameplayStop();`
- optional rewarded continue: replace the result modal's retry button with a “watch ad + retry” path calling `WW.Platform.rewardedBreak()`; never gate core progress behind an ad.
Acceptance: with `?platform=local` the game behaves exactly as before; no console errors on any branch.

### Task 3 — Fail visibly instead of silently (P1, 15 min)
In `js/game.js` main loop, add a consecutive-error counter:
```js
  let frameErrors = 0;
  ...
  } catch (err) {
    console.error(err);
    if (++frameErrors >= 5) {
      frameErrors = 0;
      modal('<h2>Something went wrong</h2><p>Please reload the page to continue.</p><button class="btn primary" onclick="location.reload()">Reload</button>');
    }
  }
```
Acceptance: inject a deliberate throw into `drawBuild` via devtools; after 5 frames the modal appears instead of an endless console spam.

### Task 4 — Escape modal HTML (P1, 15 min)
Add near `const $` in `js/game.js`:
```js
  const esc = (s) => String(s).replace(/[&<>"']/g, c => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
  }[c]));
```
Use `esc(title)`, `esc(text)`, `esc(S.L.name)` in `confirmBox()` and the result modal template. Acceptance: level name containing `<b>` renders as text.

### Task 5 — Save migration and cloud-save hook (P1, 30 min)
- Keep `SAVE_KEY = 'wobblewheels.v1'`; add `function migrate(s){ return s && s.v === 1 ? s : null; }` and call it where the save is loaded. Do not silently accept future schema versions.
- Add `WW.Platform.saveGet/saveSet` stubs that fall back to localStorage, so Playgama/Yandex cloud saves can be plugged in later without touching gameplay code.
Acceptance: corrupt localStorage (set `"{"`) → game starts with a fresh save; no crash.

### Task 6 — Accessibility and PWA polish (P2, 20 min)
- `index.html:6`: change to `width=device-width, initial-scale=1, viewport-fit=cover` (allow zoom); keep `touch-action:none` on `#cv` in `style.css`.
- Replace `apple-touch-icon` link with a PNG exported from `icon.svg` (180×180).
- If offline support is wanted, add `sw.js` that caches the static shell and register it in `js/game.js`; otherwise remove “Add to Home Screen/offline” claims from README. YAGNI for the first portal pilot — do only if requested.

### Task 7 — Maintainability (P2, optional)
- Normalize CRLF → LF: `python3 -c "from pathlib import Path; [p.write_text(p.read_text()) for p in Path('.').rglob('*.js')]"`.
- Keep the no-build static output; if modules are desired, add `package.json` + esbuild producing the same flat `js/` files for deployment. Do not break `tools/verify.js`, which uses `require()` and `globalThis.WW`.

### Task 8 — Telemetry and retention (P3, after first revenue)
Emit `WW.Platform.event('level_start'|'level_finish'|'level_fail'|'joint_break', {level, time, broken})` from `startPlay`, `showResult`, and `handleEvents`. No PII. Use it to choose which levels to tune and which ad placements pay.

## Tests / validation
- Syntax: `cd /home/drogame/build/portal_builds/wobble-wheels-clean && for f in js/*.js tools/*.js; do node --check "$f" || exit 1; done` → no output, exit 0.
- Physics: `node tools/verify.js` → `30` lines with `OK`, `0` failures; repeat with `--dt=30`, `--dt=60`, `--dt=144` → all 30/30.
- Browser smoke (https://gitgame.live/wobble-wheels-clean/): `PLAY` → 30 level buttons; first level → garage; `💡` + confirm → `$173 / $200`; `GO!` → play screen. Note the headless harness throttles rAF; use `tools/verify.js` for gameplay proof.
- After each task: recopy the clean build to `/var/www/gitgame.live/wobble-wheels-clean/` (do not touch `/var/www/fapa.io/dsgame/catalog/wobble-wheels/`, which is the catalog snapshot), reload the public URL, and repeat the smoke.
- Commit each completed task separately in `martinroot/gitgame` (or a dedicated fork if upstream is not ours) with `git -c user.name=drogame -c user.email=drogame@167.172.183.157 commit -m "..."`.

## Risks, tradeoffs, open questions
- **License:** no SPDX file. Blocks portal upload until the owner permits redistribution; modernization work can proceed locally.
- **Portal SDK APIs:** the adapter avoids inventing Playgama Bridge calls; fill that branch only from their current docs after a pilot upload.
- **Budgets:** levels are intentionally ~10% over the cheapest solution. Adding rewards or new parts will change difficulty — re-run `tools/verify.js` after any physics/tuning change.
- **Webfont removal** changes the visual identity slightly; accept system-font fallback if bundling is inconvenient.
- **Headless verification** cannot prove touch feel; one manual phone test is needed before shipping to portals.
- **Open question:** should the modernized build use our own checkout from inside the game (source-code purchase), or stay purely ad-monetized? Portal terms may forbid outgoing commerce links inside the build.


## Status note
Gameplay phases 1-4 were implemented separately; see `docs/wobble-wheels-levels-modernization.md` for the implementation log. The portability tasks above (local font, platform adapter, visible render-error guard, HTML escaping, cloud-save hooks) are still pending.
