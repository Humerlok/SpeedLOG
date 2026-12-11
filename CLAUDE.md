# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Speed Log (formerly "Log Viewer Lite"): an offline, client-side ArduPilot log plotter and reviewer (no server, no upload). It started inside a fork of the ArduPilot WebTools collection and now lives in its own repo (`Humerlok/SpeedLOG`), with everything at the repo root (no `SpeedLog/` subfolder; ignore older references to one). There is no bundler for development: `index.html` plus plain `<script>` files, served statically.

## Commands

- Setup: `npm ci` (Node >= 22.13; only for lint). The libraries in `modules/` are vendored, there are no submodules.
- Run locally: `python3 -m http.server --bind 127.0.0.1` from the repo root, then open `http://127.0.0.1:8000/`.
- Single-file build (works from `file://`): `node build.cjs` writes `dist/SpeedLog.html` (git-ignored; inlines the scripts, CSS and `modules/JsDataflashParser/parser.js`). It also regenerates `site/` (git-ignored: `index.html`, `sw.js` stamped with a content hash, `manifest.webmanifest`, `images/`), the folder to upload to a web server; the page is an installable PWA there. The Android app in `android/` bundles `dist/SpeedLog.html`; see `Readme.md`.
- Android debug APK (Windows): `node build.cjs`, then from `android/` run Gradle 8.14 (the copy in `~/.gradle/wrapper/dists/gradle-8.14.3-all/*/gradle-8.14.3/bin/gradle.bat`) with `ANDROID_HOME=~/AppData/Local/Android/Sdk`: `gradle assembleDebug`. Output: `app/build/outputs/apk/debug/app-debug.apk`. Rebuild `dist/SpeedLog.html` first, the APK bundles it.
- Release builds: `gradle assembleRelease bundleRelease` (APK `app/build/outputs/apk/release/app-release.apk`, AAB `app/build/outputs/bundle/release/app-release.aab`, the format Google Play takes). `release/` (git-ignored) holds the files handed out: `SpeedLog-<version>.aab` for Play Console, `SpeedLog-<version>.apk` for the team, `LEIA-ME.txt`. compileSdk and targetSdk are 36 (Play requires a recent target; raise it when Play asks), AGP 8.10.1, minSdk 26. Signing comes from `android/keystore.properties` (git-ignored, points to `~/.speedlog-signing/speedlog-release.jks`, alias `speedlog`); never commit it or the `.jks`, and never change the key (updates require the same one). applicationId is `speed.log`; bump `versionCode` for every version handed out. Verify with `apksigner verify` from the SDK build-tools.
- Testing in a browser: load the sample log from the console with `open_file(new File([await (await fetch(url)).blob()], 'x.BIN'))` (the `.BIN` in the repo root is git-ignored, never commit it). `python -m http.server` sends cacheable files: after editing, reload with `fetch(file, {cache:'reload'})` or you test stale code.
- Lint: `npm run lint`. There are no automated tests.

## Architecture

- **Classic scripts, shared global scope.** Pages load scripts with `<script src>`, not ES modules. Top-level functions/vars in one file are used by other files, inline scripts and `on…=""` handlers. Don't convert to modules without reason.
- **Repo root:** `index.html`, `SpeedLog.js` (plotter, panels, tables, loading, `setup()`), `chrome.js` (the chrome around the plots: preferences, menus, sheets, sidebar drawer, focus mode, presets, cursor readout, shortcuts, `on_key`), `SpeedLog.css`, `views.js` (tab views, tool loading, status icons, PID setup/Calculate state), `hardware.js` and `pid.js` (former Hardware Report / PID Review tools, now maintained here; both are ignored by lint), `i18n.js` / `i18n_tools.js` (translations), `docs.js`, `descriptions.js` and `licenses.js` (generated data), `board_types.js` (board-ID data), `markup.js` (markup of the two tool views: an editable source file, its generator no longer exists); all sections of both tools are shown (a `skip` class on a block hides it from the section list), the Hardware Report firmware check loads `@octokit/request` from esm.sh on first use (web only, offline shows a notice) and the ports follow upstream ArduPilot/WebTools `PIDReview.js` / `HardwareReport.js` (re-sync by diff, keeping the Speed Log header/footer adapters). Vehicle param value names (Servo Outputs, Vehicle) show numbers only: upstream's `params.json` metadata is not bundled, `UI_PLAN.md` (the UI/UX plan and what was decided), `images/` (one icon), `tools/` (`build_descriptions.cjs`, `supplement.json`, `translations_pt.json`), `android/` (Android wrapper).
- **`Libraries/`:** helpers loaded via `Libraries/*.js`: `LogHelpers.js`, `Array_Math.js`, `fft.js`, `Plotly_helpers.js`, `DecodeDevID.js`, `Param_Helpers.js`.
- **`modules/`:** third-party libs vendored as the single built file the app loads (`plotly.js/dist/plotly.min.js`, `fft.js/dist/fft.js`, `build/floating-ui/.../popper.min.js`, `build/tippyjs/.../tippy-bundle.umd.min.js`, `JsDataflashParser/parser.js`). Not submodules: update by replacing the file with an upstream build; don't edit them. `index.html` and `build.cjs` reference them by path, so keep those files where they are. Paths in `index.html`, `markup.js` and `build.cjs` are relative to the repo root; the dynamic `import()` of the parser needs the `./` prefix.
- **Android app:** it bundles the same page, and `views.js` hides Hardware Report and PID Review there (they fail on some limited devices), detected by `window.AndroidBridge` (`IS_ANDROID_APP`, `tool_enabled()`). `.param` files are refused there. The web/PWA build keeps both views.
- **PWA:** `manifest.webmanifest`, `sw.js` (cache-first, `__VERSION__` replaced by `build.cjs`) and the icons in `images/`. `index.html` has a `<!-- pwa -->` marker that `build.cjs` replaces with the service-worker registration, so it only exists in built files (not in dev, not in the Android WebView). The embedded browser pane of the desktop app cannot register service workers, so `sw.js` was only tested logic-wise (mocked cache and network) and not in a real browser.
- **Android edge to edge:** with targetSdk 35+ the window is drawn under the system bars. `MainActivity` wraps the WebView in a `FrameLayout` that takes the system-bar, cutout and keyboard insets as padding, and the page tells it its surface colour and light/dark theme through `AndroidBridge.setSystemBars()` (called from `update_theme_button()`), so the strip behind the bars matches the page. Web links tapped in the app (About sheet) open in the system browser (`shouldOverrideUrlLoading`); the WebView itself never loads anything but the bundled page.
- **About and licenses:** `aboutSheet` (menu entry `menuAbout`, built by `render_about_sheet()` in `chrome.js`) states the GPL-3.0 license, the source link (`SOURCE_URL`), the ArduPilot non-affiliation and the bundled components (`COMPONENTS`). The license texts come from `licenses.js`, generated by `tools/build_licenses.cjs` from `LICENSE` (rerun it if `LICENSE` changes; it is ignored by lint). Add a row to `COMPONENTS` when a library is vendored.
- **Language:** the app starts in English; only a saved choice (`logviewerlite-lang`) changes it. The browser language is not used.
- **Log parsing** uses `JsDataflashParser` (DataFlash `.bin`) in the browser.

## UI conventions

- **Screen formats:** JS puts one of `html.mode-desktop|compact|phone|tablet` (`screen_mode()`) on `<html>`, plus `html.side-drawer` when the field sidebar is an overlay (`is_drawer()`: phone, tablet, and compact narrower than 800 px). CSS layout keys off these classes, not media queries; `@media (pointer: coarse)` is only for target sizes. `--topbar-h` / `--chrome-h` are kept by `update_chrome_vars()` (zero in focus mode, `body.focus`).
- **Sidebar state:** only through `set_side()` / `apply_side_state()` (`side_pref` docked, `drawer_open` as a drawer). Hardware/PID list their sections as a chip strip above the content in every format but desktop.
- **Text:** nothing fixed in HTML without `data-i18n*`; new keys go in PT and EN in `i18n.js`. Tool views translate by exact match in `i18n_tools.js`. Static English markup is in `markup.js`; the PID form uses `data-i18n`.
- **Persistence:** `pref_get` / `pref_set` (`logviewerlite-*` keys, wrapped in try/catch).
- **Tool views:** `hardware.js` / `pid.js` get their wiring from `data-on-*` attributes (`wire()`); the PID setup form lives outside `#pidRoot` and is wired separately in `PID.init`. `app_loading_call(fn, i18nKey)` shows what is being done.
- **Board names:** `board_types.js` defines `window.HW_BOARD_TYPES` (bootloader board-ID list, from the old `HardwareReport/board_types.txt`); `hardware.js` reads it to name the board. It is loaded by `index.html` before `hardware.js` (and inlined by `build.cjs`).

## Linting specifics (`eslint.config.mjs`)

- Correctness rules only; match the surrounding file's style.
- The config parses every HTML page, finds the scripts it loads, and gives each script the globals declared by its page's other scripts. Scripts that publish globals at run time go in `RUNTIME_GLOBALS`; new CDN/minified libraries in `LIBRARY_GLOBALS`.
- `eslint-suppressions.json` is empty; don't add suppressions for new code.
- `modules/**`, `backup/**`, `dist/**`, Android build output and the generated data files (`descriptions.js`, `licenses.js`, `markup.js`, `hardware.js`, `pid.js`) are ignored; the HTML page scan skips `modules`, `dist`, `site` and `android` (linting `dist/SpeedLog.html` runs out of memory).

## Equipe e fluxo de trabalho

O gerente (a sessão principal do Claude) planeja, divide tarefas e integra. Agentes (definições em `.claude/agents/`, que não existe neste repositório novo: recrie ou copie do repositório antigo se precisar):

- `backend`: parsing, processamento de dados, `Libraries/`, build, Android.
- `frontend`: comportamento da UI, views, i18n, integração HTML/JS.
- `designer`: CSS, layout, especificações visuais.

Regras: um único escritor por arquivo por vez (`SpeedLog.js` é compartilhado: serialize as tarefas que o tocam); cada tarefa define arquivos, critério de pronto e quem a verifica; todo agente roda `npm run lint` antes de reportar; o gerente revisa o resultado antes de dizer que está pronto; commits só quando o usuário pedir.
