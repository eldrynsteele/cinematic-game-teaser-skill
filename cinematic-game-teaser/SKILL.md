---
name: "cinematic-game-teaser"
description: "Make a cinematic gameplay teaser/ad video for a browser game (Lights Out, Battle Chess style): frame-perfect capture, shot list, stencil titles, synthesized score, end card."
---

# Cinematic Game Teaser

Turns a single-file (or Vite) Three.js browser game into a 45–60 s trailer. Every frame is real gameplay, recorded with a virtual clock, so it is smooth no matter how slow the renderer is. Format, proven on Battle Chess and Lights Out:

- Short shots (3.5–5 s) cut on drum hits.
- Titles in the game's own display font.
- Drills or modes each get a one-word card.
- A black beat before the turn (for example "LIGHTS OUT.").
- An end card: logo, tagline, CTA pill, URL.

If the `cinematic-web-games` skill is available, read its `references/shipping-and-trailers.md` and `testing-and-capture.md` too. If `video-making` is listed, follow its rendering rules: one file per scene, concat with `-c copy`, then add audio.

## 1. Read the game first (whole file)

Find these, and write them down before planning shots:
- **Debug hooks:** a URL like `?debug&scene=X`, or `window.__game` / `__lo` objects. Top-level `const`s and functions in a classic script are reachable from `page.evaluate` (global lexical scope), even if they aren't on `window`.
- **Camera system:** a director object with goal/current position and look values, `posFn`/`lookFn`, and an FP flag. You'll override it every frame for cinematic moves.
- **How each scene starts:** a gate click, a `begin()`, timed fades or blackouts. Note the seconds until each shot looks right.
- **Things that wreck capture:**
  - an auto quality step-down on slow frames (find its kill switch, for example `&bigdt`)
  - an FPS meter
  - pause/skip buttons
  - pointer-lock hints
  - a tips toggle
  - `localStorage` settings: force quality high, subs on, tips off, volume 0
- **Display fonts and palette:** use them for titles so the trailer matches the game.
- **Deterministic content:** seeded RNG means the same capture replays identically.

## 2. Shot list (write it as data)

Aim for 10–12 shots plus an open and an end card. Arc: **hook → world → pressure → gameplay (each mode) → black beat → stakes/escalation → payoff shot → end card**. For each shot set:
- `scene` (debug URL)
- `pre` (seconds to step before recording)
- `dur`
- `setup` / `after` JS (start the drill, place the player or NPCs, toggle lights, bump exposure)
- `tick` (a per-frame function of t: camera path or auto-player)
- `css` (hide HUD bits that aren't wanted)
- `peek` (preview timestamps)

Record about 1 s more than you'll use, and trim in the edit.

Helpers injected into the page:
```js
window.SM = t => t*t*(3-2*t);
window.MIX = (a,b,k) => a.map((v,i)=>v+(b[i]-v)*k);
window.CAM = (p,l,fov) => { const D=DIR; D.fp=false; D.posFn=null; D.lookFn=null;
  D.goalP.set(...p); D.camP.set(...p); D.goalL.set(...l); D.camL.set(...l); if(fov){D.goalFov=fov;D.camFov=fov;} };
window.PATH = (p0,p1,l0,l1,f0,f1,dur) => t => { const k=SM(Math.min(1,t/dur)); CAM(MIX(p0,p1,k),MIX(l0,l1,k),f0+(f1-f0)*k); };
window.KEY = (code,down) => dispatchEvent(new KeyboardEvent(down?'keydown':'keyup',{code}));
```
Adapt `CAM` to the game's director names.

**Auto-players:** drive the game's own state, not fake visuals.
- Sorting: call `s.sort(correct)` when a crate is ready, and make one deliberate mistake for juice.
- Hold-to-tension: hold `Space` and release at the window centre.
- Tuning: lerp the dial to the target, then choose the answer.
- First person: press `KeyC` (crouch) and hold `KeyW`.
- Hide the player from AI (`P.hidden`) when you only want the guards and the world.

Camera moves that work:
- slow crane down to a hero object
- push-in on a character
- low dolly along a corridor
- tilt up a tower to a beacon

Plan the end of every shot as a composition.

## 3. Capture (virtual clock, CDP screenshots)

Inject this before page scripts. Each `__step(ms)` runs due timers and one rAF frame:
```js
(()=>{let VT=0,tid=1;const raf=[],timers=[];const base=Date.now();
performance.now=()=>VT;Date.now=()=>base+VT;
window.requestAnimationFrame=cb=>{raf.push(cb);return raf.length};window.cancelAnimationFrame=()=>{};
window.setTimeout=(cb,ms,...a)=>{const id=tid++;timers.push({id,t:VT+(+ms||0),cb:()=>cb(...a)});return id};
window.clearTimeout=id=>{const i=timers.findIndex(x=>x.id===id);if(i>=0)timers.splice(i,1)};
window.__step=ms=>{const target=VT+ms;for(let g=0;g<500;g++){timers.sort((a,b)=>a.t-b.t);
 if(!timers.length||timers[0].t>target)break;const tm=timers.shift();VT=Math.max(VT,tm.t);try{tm.cb()}catch(e){console.error(e)}}
 VT=target;document.getAnimations().forEach(a=>{try{a.pause();a.currentTime=(a.currentTime||0)+ms}catch(e){}});
 raf.splice(0).forEach(cb=>{try{cb(VT)}catch(e){console.error(e)}})};})();
```

Capture script (Python Playwright, headless Chromium):
- **Launch args:** `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader --ignore-gpu-blocklist`.
- **Network:** route everything. Fulfil CDN Three.js from `npm i three@<version>` and Google Fonts from `@fontsource/*` (serve a CSS with `@font-face` pointing at local woff2 files). Abort all else, because the sandbox blocks outside fetches.
- **Page load:** add the init script (vclock + settings), `goto` the debug URL, add the hide-CSS, step until the gate is ready, inject the helpers, then click the gate.
- **Per shot:** step `pre*FPS` frames, run `after`, then loop each frame in this order: fire events → `__tick(t)` → `__step(1000/FPS)` → `Page.captureScreenshot` as JPEG q92 via a CDP session. Don't use `page.screenshot`, which hangs once rAF is overridden.
- **Encode** each shot: `ffmpeg -framerate FPS -i %04d.jpg -c:v libx264 -crf 17 -preset veryfast -pix_fmt yuv420p clip.tmp.mp4`, and rename it when ffmpeg exits 0. Write a `done` marker so reruns skip it.
- **Log** page errors per shot.

**Budget.** SwiftShader is slow:
- Big outdoor scenes run about 5 s/frame at 960×540; interiors about 1 s.
- Capture at 960×540, 24 fps, and upscale to 1280×720 with lanczos in the edit.
- Run 2 capture processes in parallel, balanced by cost. Launch them with `setsid nohup sh -c '…' &` and poll the frame counts.

**Preview first:** use 640×360 and `PREVIEW=1` (screenshots only at `peek` times), build a contact sheet, and look at it. Fix camera angles, blank first frames (the camera still travelling, so raise `pre`), blown-out lights and missed props before the full render.

## 4. Find sync points from the frames

Make 0.25 s contact sheets of the gameplay shots to time the SFX:
- crates landing
- pins setting
- the unlock and the lid opening

For flashing UI (Morse scopes, meters), measure a crop per frame with numpy (for example the vertical extent of bright pixels) to get on/off intervals. Store them in `extra.json` as times in the source clip.

## 5. Edit (build.py)

- **EDL** of `(name, clip, in, dur)`, including `None` black segments and `end`. You can cut one clip into two segments to skip dead time (pins → jump to the lid opening). Derive global times and write `timeline.json`, mapping source-clip event times to global times through the EDL.
- **Each segment:** `scale=1280:720:flags=lanczos,eq=contrast=1.05:saturation=1.06,vignette=angle=0.55`, plus fades only where they mean something: in from black on the first world shot and after the black beat, out before the black beat and the end card. Concat with `-c copy`.
- **End card:** a dark, blurred, slowly zooming frame from a shot without a bright light at centre, because a lantern blob behind the logo looks bad. Use `zoompan`, `gblur=9`, darken, vignette, then fade in.
- **Titles (ASS + libass):** convert the woff2 fonts to TTF with fontTools (`f.flavor=None`) into `fonts/`, then `ass=captions.ass:fontsdir=fonts`. Check family and style names with fontTools before writing styles. Styles that worked:
  - **Big:** display font, 104 px, bone colour, soft shadow, lower-left at x=90.
  - **Kick:** mono, 22 px, brass, letter-spacing 6, sitting above Big (leave a gap of about 20 px).
  - **Word:** display font, 130 px, centred with a slow `\t` scale, for the mode cards.
  - **Line:** condensed, 46 px, in a dark box at bottom centre, for the night lines.
  - **Tag + Url pill** (BorderStyle 3, brass box) on the end card.
- **Placement:** keep titles clear of the game's own subtitles and HUD. Put them top-left when the game captions sit at the bottom, and let in-game title cards play instead of adding your own.

## 6. Sound (numpy, no licensing issues)

Build a 48 kHz stereo `mix.wav` from `timeline.json`. Layers:
- **Ambience bed** (rain: brown rumble, hiss and droplet ticks), low-passed and muffled for interior shots.
- **Score:** a sub drone throughout, then detuned saw-plus-sine pads per act that thicken toward the end (minor key), and a final open chord under the end card.
- **Drums:** a taiko hit (pitch-swept sine plus noise skin) on every major cut, a tom pulse under gameplay that speeds up at night, and booms with noise swells before the black beat and the end card.
- **SFX matched to the action:**
  - whistle (two tones with vibrato)
  - lantern creak
  - crate thuds and the wrong-answer buzz
  - pin chimes and the lid creak
  - Morse at 800 Hz on the measured intervals
  - heartbeat at night
  - dog bark
  - radio static
  - a distorted yell under the shouting shot
- **Finish:** multi-tap stereo reverb, soft-clip with `tanh`, short fades at both ends. Mux with `-af loudnorm=I=-15:TP=-1.5:LRA=11`, AAC at 192k, `+faststart`.

You can't listen to it, so say so when delivering and check `volumedetect` (mean around -15 dB, max at most -1 dB).

## 7. Check, then deliver

- Pull about 15 frames from the finished mp4 at the busiest moments (every title, every gameplay shot, the end card), contact-sheet them, and look. Watch for:
  - title collisions (kicker overlapping the big title)
  - text over the game's subs
  - a busy end-card background
- Fix it by re-rendering only the changed segment or the captions pass. Don't recapture.
- Deliver the mp4 to the outputs folder with SendUserFile.
- In the reply, give the running order shot by shot (what the viewer sees and the title over it), what the sound includes, and what could not be checked.
- Flag placeholders: the CTA URL when the game isn't hosted yet (use the studio's root domain, for example elgrecgames.com, and offer to swap it).
- Offer a voiceover: Eldryn's cloned ElevenLabs voice "Leonard" or a British male narrator, as on Battle Chess. If they want one, write a line per shot, generate it, and re-time the cuts to it. Burn in captions for VO and keep its own -c:v copy path for new sound.

## Defaults

- **Format:** 1280×720 at 24 fps, 45–55 s. Offer a 9:16 cut (crop or reframe, titles re-laid) and a 15 s version as follow-ups.
- **Night or horror games:** raise the exposure grade in dark interiors (for example `POST.grade.expo` to about 1.35) so first-person shots read on phones.
- **Hiding the player:** park the player somewhere AI can't reach, and mark them hidden, for wide world shots.