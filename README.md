# Resonant Landscapes

A sound walk for your phone. As you walk, GPS starts ambisonic recordings from South Dakota's thirteen state parks, and the sound field turns as you do.

- **Built with:** React, TypeScript, OpenLayers, Web Audio, Resonance Audio
- **Tested with:** Vitest and Playwright on every pull request, plus real-phone checks
- **Shown at:** Audio Mostly 2024 (Milan) and SEAMUS Create Sound Installations, Chatham University (2026)

## Developer notes

This project is tested with BrowserStack

### Colour

Every colour in the app comes from `src/theme/palette.js`. Nothing else defines
one. Roles, not hues:

| Token | Value | For |
| --- | --- | --- |
| `ink` | `#0b1a16` | Primary text, solid buttons, shadows, the approach ring |
| `ink-muted` | `#35574c` | Secondary labels on the light grounds |
| `on-ink` | `#ffffff` | Text and marks sitting on `ink` or `edge` |
| `ground` | `#f6f1e7` | Cream: the page and the map chrome behind it |
| `panel` | `#8ecdc0` | Mint: every walker-facing panel, modal and notice |
| `surface` | `#dbe5de` | Sage: blocks raised off `ground` |
| `edge` | `#21493e` | Borders, hairlines, map strokes, `ink` button hover |
| `accent` | `#2f6b52` | Mid green: the sun rays, the "audio ready" dot |
| `accent-soft` | `#3f7a63` | Light green: park marker fill and the glow under it |
| `beacon` | `#d98962` | Terracotta, and the only warm colour: "you are here" |
| `status-error` / `-surface` | `#6b2f22` / `#f7ddd5` | Failures |
| `status-warning` / `-surface` | `#5e4a1a` / `#f3e6c4` | Degraded, but working |
| `warmth-cold` / `warmth-warm` | `#7e949c` / `#e2a860` | The proximity ramp's two ends |

Three exits from that one file:

- **Tailwind** builds `theme.extend.colors` from it, so components say
  `text-ink` and `bg-panel`. This is how nearly everything gets its colour.
- **`:root` in `src/index.css`** mirrors every token as `--rl-*`, in a hex and
  a `rgb(… / <alpha>)` channel spelling, for `src/components/layers.css` —
  which styles markup OpenLayers generates and Tailwind cannot reach.
- **The canvas layers** import the module directly and call `withAlpha(token,
  alpha)`, because a `ctx.strokeStyle` is built per frame from a computed
  opacity and can use neither of the above.

The ambient wash inside a park is a fourth case. Its hue is the walker's
compass heading, swept across the whole wheel, so the palette cannot name its
colour — but it does set its weight, as `ambientWash` in the same module. That
sweep used to run at 80% saturation and 0.75 alpha, which put a full-screen
primary over a map drawn entirely in muted greens; the mapping is unchanged and
every heading is still told apart, but each hue now arrives at the weight the
rest of the app is drawn at. Narrowing the hue to the greens was tried and
rejected: confined to that band, half the headings become indistinguishable and
the wash stops saying anything about turning.

The marker SVGs in `src/assets/` are the one exception: OpenLayers fetches them
as separate documents, where `:root` does not exist, so they repeat the values
literally. `src/theme/palette.test.ts` checks the `:root` block and every SVG
against the module, so none of the copies can drift.

Contrast is measured against the ground a value is actually used on, and treats
4.5:1 for text and 3:1 for UI edges as a floor rather than a target — this is
read on a phone held outdoors in daylight at walking pace. Muted copy on the
mint panel is `ink/70` rather than `ink-muted`: no green light enough to read as
muted clears 4.5:1 against `#8ecdc0`.

### Browser and OS support

Decided 2026-08-20 (rl-06c.1). The app is a spatial-audio walk taken outdoors on
a phone, so support is defined by what can decode 8-channel audio and hold a
geolocation watch, not by market share.

#### Supported targets

**Phones only.** The piece is a walk: it needs GPS that moves and a compass to
turn. A desktop browser can open it, but there is no version of the experience
there, so desktop is not a release target and a desktop-only bug is not a
release blocker.

These are the release targets. A reported break is a bug. The test column says
whether coverage is emulated or runs on a real device.

| Platform | Floor | Tested by |
|---|---|---|
| iOS Safari | 15 | Playwright WebKit and `iphone-13` emulation, plus a real-iPhone release check against the Netlify deploy preview |
| Android Chrome | 109 | Playwright `pixel-7` emulation and BrowserStack on a real Samsung Galaxy S22 |

Desktop Chrome is a **development and test surface**, not a target. The
Playwright `chromium` project and `npm run sim:*` replays run there because a
mocked walk is the only way to exercise this at a desk; that is tooling, and it
does not make desktop something the piece is for.

iOS 15 is the floor because it is the oldest release with the Web Audio and
DeviceOrientation behaviour the walk depends on, and iOS 15 devices still take
OS updates. Android Chrome 109 is the floor because it is the last version
Android 6 and 7 devices can install, which is where the still-working-phone
long tail sits.

Playwright WebKit does not prove that real iOS Safari decodes the same audio.
Its open-source build lacks the proprietary AAC codec available on iOS. Any
change to audio loading, decoding, or asset selection therefore needs a manual
check on a real iPhone using the PR's HTTPS Netlify deploy preview.

##### Verified on iOS 26.6.1 (2026-08-30)

Motion and orientation behaviour, checked by hand because Playwright's WebKit
has no motion permission gate to exercise at all:

| Behaviour | Result |
|---|---|
| `DeviceOrientationEvent.requestPermission()` prompts on a first ask | Yes |
| Granting it makes rotation track the phone | Yes |
| A denied answer survives a page reload | Yes, and re-asking returns the cached "denied" with no prompt |
| Quitting Safari from the app switcher clears the denial | Yes, the prompt returns |

The reload result is why the app offers no "try again" button: a second
`requestPermission()` in the same page can only repeat the cached answer. The
recovery copy in `src/utils/recoverySteps.ts` is built on this table.

#### Best effort

Android Firefox and Samsung Internet — other phone browsers, in other words.
These get the asset family selected for their engine (see
`src/utils/audioPaths.ts`) and should work, but CI does not exercise each
browser. Bugs reported here get fixed when they are cheap; they do not block a
release.

The Samsung Internet gap is accepted by decision (rl-06c.8, 2026-09-06).
BrowserStack's real-device integration cannot select it through Playwright,
and a second Appium harness is not worth building for the audience the piece
has. It is Chromium under the skin, and the Android rows above exercise that
engine; the risk taken is vendor-specific quirks between Samsung Internet and
stock Chrome going unnoticed.

#### Unsupported

Anything else, including any engine the audio-format allowlist does not
recognise. An unrecognised browser is served FLAC 8ch and WAV mono, the pair
that decoded in every engine measured. This favors compatibility over download
size, but it cannot guarantee support for an engine we have not tested. There
is no browser-blocking interstitial and none is planned.

#### How the floor is enforced

Three places encode the matrix above, and all three must move together when the
floor moves:

- `package.json` `browserslist` — read by autoprefixer, so CSS is prefixed for
  the same browsers the matrix claims. These are fixed floors (`>= 15`,
  `>= 109`) rather than rolling `last 2 versions` queries on purpose: a rolling
  window silently raises the floor every time a browser ships, which would drop
  support for a device this table promises without anyone deciding to. Moving a
  floor should be an edit, not a side effect.
- `vite.config.ts` `build.target: ["safari15", "ios15", "chrome109",
  "firefox115"]` — the bundle is downleveled until it parses on the floor.
  Rolldown treats `safari` and `ios` as separate engines, so both are named.
- `tsconfig.json` `target`/`lib` set to `ES2021` — the type checker rejects
  standard-library calls newer than the floor.

Safari 15 is the binding constraint in every case. Turning this on caught two
real violations: `Object.hasOwn` in `src/utils/audioPaths.ts` and
`Array.prototype.at` in two tests, all three ES2022 and shipped in Safari 15.4,
which iOS 15.0-15.3 devices do not have.

#### What the floor does not catch

Measured against this build, not assumed:

- **`build.target` guarantees parsing, not support.** Newer syntax is
  downleveled — a class static block comes out as plain assignments — and
  anything that cannot be downleveled is deferred rather than rejected: a
  `/v`-flag regex literal is emitted as `RegExp(source, "v")`, which parses on
  Safari 15 and throws when the line runs. The build does not fail on an
  unsupported feature, so treat this as a guard against syntax errors rather
  than a support guarantee.
- **`lib: ES2021` bounds the standard library only.** A DOM API added after
  iOS 15 still type-checks, because `lib.dom.d.ts` carries no version
  information. `navigator.wakeLock` is the existing example, guarded at
  runtime rather than by the compiler.

Both gaps land in the same place: a new DOM API or an exotic literal still
needs a feature check, and real-device coverage (rl-06c.6) is what catches the
rest.

### Testing

#### Watching a test instead of reading it

Any spec can be recorded:

```bash
npm run test:e2e:video
```

Videos land in `test-results/<test-name>/video.webm`, one per test. Off by
default because a recording per test is slow and large; the flag is
`PLAYWRIGHT_VIDEO=1` if you want it for a single file.

A recording at full speed is hard to follow, so specs that are worth watching
take a hold from an environment variable, the way `sim:ring` does. `npm run
demo:calmer` records the calmer-visuals specs with a 2.5 s pause either side of
each toggle:

```bash
npm run demo:calmer
```

Note that the map canvas cannot be read back at all: cross-origin tiles taint
it, so `toDataURL` throws and no test can compare its pixels. Where a
decorative layer needs proving, count its draw calls instead. See
`tests/reduce-visuals.spec.ts`, which counts `arc` calls, and note that the two
decorative layers are mutually exclusive and so need separate positions:
`ProximityRingLayer` draws only in prefetch range outside a park, and
`SunRayLayer` only once inside one.


The automated tests are split by intent so each file proves a different behavior:

- `tests/path-replay.spec.ts`: verifies geolocation replay moves the active park from Custer Test to Sica Hollow.
- `tests/audio-loading-mobile.spec.ts`: regression for "latest park wins" when an older park is still loading audio.
- `tests/audio-all-parks-mobile.spec.ts`: broad mobile sweep that checks every debug-map park can load and start playback.
- `tests/audio-worst-case-mobile.spec.ts`: throttled-network regression for the heaviest park and its prefetch/load path.
- `tests/audio-paths.test.mjs`: unit coverage for CDN slug and audio URL generation logic.

See `docs/testing.md` for the longer explanation of what each test is supposed to catch and when to run it.

#### Continuous integration

`.github/workflows/ci.yml` runs on every push to `main` and every pull request:

```bash
npm ci
npm run lint       # eslint over src, tests, scripts and config (react-hooks included)
npm run typecheck  # tsc --noEmit for src, then for tests via tsconfig.test.json
npm test           # vitest unit tests
npm run build
npm run test:e2e   # the fast chromium Playwright specs
```

`npm run test:e2e` deliberately covers only the specs that run headless in a
few seconds. The mobile projects (`iphone-13`, `pixel-7`), the audio soaks, and
the BrowserStack runs stay manual — they need real devices, throttled networks,
and multi-megabyte payloads from the CDN.

Node 22 is required (`engines` in `package.json`, plus `.nvmrc`); run
`nvm use` before installing.

##### Why `@emnapi/runtime` is a devDependency

Nothing in this repo imports it. It is an optional dependency of the rolldown
wasm binding, and npm on macOS prunes that subtree — so a lockfile regenerated
on a Mac silently omits it, and `npm ci` then fails on Linux with a bare
`Missing: @emnapi/runtime from lock file`. `npm ci` passes locally either way,
so the breakage only ever appears in CI, with no hint of the cause.

Declaring it directly forces npm to record it whatever platform resolves the
tree. Do not remove it without checking that `npm ci` still passes on Linux.
See rl-u7b.

### BrowserStack Playwright

BrowserStack is configured for real Android Chrome runs through the BrowserStack Node SDK and the root [browserstack.yml](/Users/tate.carson/other_websites/resonant-landscapes/browserstack.yml).

Set credentials first:

```bash
export BROWSERSTACK_USERNAME="YOUR_USERNAME"
export BROWSERSTACK_ACCESS_KEY="YOUR_ACCESS_KEY"
```

Start or reuse the current `cloudflared` HTTPS tunnel, then run one of the existing mobile specs on BrowserStack with that public origin:

```bash
PLAYWRIGHT_BASE_URL=https://<your-tunnel-host> npm run browserstack:path:android
PLAYWRIGHT_BASE_URL=https://<your-tunnel-host> npm run browserstack:audio:all:android
PLAYWRIGHT_BASE_URL=https://<your-tunnel-host> npm run browserstack:audio:worst:android
```

Notes:
- These commands run the named spec files through the BrowserStack SDK. BrowserStack device and browser selection comes from `browserstack.yml`, not a local Playwright `--project` filter.
- `browserstackLocal: false` is enabled, so BrowserStack connects directly to the public HTTPS tunnel you provide through `PLAYWRIGHT_BASE_URL`.
- The committed config starts with a single real-device Android Chrome target on a Samsung Galaxy S22. Add more devices under `platforms` as needed.

### Phone Field Testing (HTTPS)

iOS sensor/audio permissions require a secure context, so use an HTTPS tunnel for phone testing.

#### Fastest route: a deploy preview with a spoofed position

A PR's Netlify deploy preview is already HTTPS, so no tunnel is needed to test
sensor and permission behaviour on a real phone. Production ignores `?mock=`,
but `?debug` opts back into it:

```text
https://deploy-preview-<PR>--resonant-landscapes.netlify.app/?debug&mock=44.01320393,-97.11059202
```

That coordinate is the center of Hartford Beach on the DSU map. Tap Start and
the walk opens at the park with audio playing and Enable Rotation on screen,
which is everything needed to exercise the motion permission without walking
anywhere. `userOrientation` is purely distance-based, so a mocked position is
enough to unlock the rotation control.

Three caveats.

A "Signal lost" banner appears after a moment because the mock delivers one
fixed position and the app correctly notices it has gone stale. The park stays
active.

This cannot test the location permission paths, since `?mock=` bypasses
geolocation entirely. Drop `&mock=` for those.

**Map tiles come back as "401 Invalid Authentication" images on a deploy
preview, and always will.** `GeolocationMap.tsx` requests Stadia Maps tiles
with no API key, and the Stadia account authorises exactly one origin: the
production domain. Every PR gets its own `deploy-preview-<n>--` subdomain,
which is therefore never authorised. This is the account working as configured,
not a regression, and there is nothing to fix.

It does not affect audio, geolocation, or orientation testing, which is what
previews are good for. It does mean a preview cannot tell you anything about
how the map looks. Judge that on `npm run dev`, where localhost is authorised.

#### Tunnel, for testing uncommitted work

#### 1. Install tunnel tool (one-time)

Check if `cloudflared` is installed:

```bash
cloudflared --version
```

If not installed (macOS):

```bash
brew install cloudflared
```

#### 2. Start local dev server

```bash
npm install
npm run dev -- --host 0.0.0.0 --port 4173
```

#### 3. Start HTTPS tunnel (new terminal)

```bash
cloudflared tunnel --url http://localhost:4173
```

Copy the generated `https://...trycloudflare.com` URL.

#### 4. Open app on phone

Open this URL in your phone browser:

```text
https://<your-tunnel-host>/
```

Example:

```text
https://far-sanyo-inn-premium.trycloudflare.com/
```

#### 5. If host is blocked in Vite

Set this in `vite.config.ts`:

```ts
server: {
  allowedHosts: true
}
```

Then restart the dev server.

### Desktop Path Replay (Playwright)

Use this to simulate walking a fixed geolocation path and watch the map dot move on your computer.

#### 1. Install browser dependency (one-time)

```bash
npm run sim:path:install
```

#### 2. Run the path replay

```bash
npm run sim:path
```

This command:
- starts Vite automatically on `http://127.0.0.1:4173`
- opens a headed Chromium window
- grants geolocation permission
- replays points from `tests/paths/sica-hollow-approach.json`

#### 3. Run the mobile-emulated replay

Use the iPhone or Android Playwright device profiles:

```bash
npm run sim:path:iphone
npm run sim:path:pixel
```

These use Playwright mobile emulation for layout, tap flow, and geolocation behavior. They do not replace real-phone testing for iOS sensor/audio quirks.

#### 4. Run against the current HTTPS tunnel

For mobile verification, prefer headed Playwright runs against the currently running `cloudflared` tunnel instead of Playwright's local HTTP server.

If `cloudflared` is already running, point Playwright at that tunnel:

```bash
PLAYWRIGHT_BASE_URL=https://students-examines-mold-include.trycloudflare.com npm run sim:path:https:iphone
PLAYWRIGHT_BASE_URL=https://<your-tunnel-host> npm run sim:path:https:pixel
```

Example:

```bash
PLAYWRIGHT_BASE_URL=https://contracting-differently-exempt-posted.trycloudflare.com npm run sim:path:https:iphone
```

This skips Playwright's local `webServer` and navigates the mobile profile against the HTTPS origin directly.

These scripts already run in headed mode. Keep reusing the active tunnel URL for repeat runs instead of starting a new local Playwright server.

#### 5. Use a custom path file (optional)

Create a JSON file with points:

```json
[
  { "latitude": 44.013000, "longitude": -97.110649, "waitMs": 1500 },
  { "latitude": 44.013120, "longitude": -97.110649, "waitMs": 1500 }
]
```

Then run:

```bash
PATH_REPLAY_FILE=tests/paths/my-path.json npm run sim:path
```

#### 6. Adjust speed/hold time (optional)

```bash
PATH_REPLAY_STEP_MS=1000 PATH_REPLAY_FINAL_HOLD_MS=12000 npm run sim:path
```

### Netlify Deployment

This project is configured for Netlify with `netlify.toml`.

Use these settings if you connect the repo in Netlify:

```text
Build command: npm run build
Publish directory: dist
Node version: 22
```

`netlify.toml` pins `NODE_VERSION = "22"` so the deploy matches `.nvmrc`.
