# Changelog, LifeSort

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.4.12] - 2026-12-06

### Changed

Dependency and CI updates merged since v1.4.11, each with green checks:

- chore(deps): bump the npm group across 1 directory with 10 updates (#125)
- ci(dependabot): monatlich und gruppiert (#132)
- chore(ci): bump the actions group across 1 directory with 6 updates (#135)
- chore(deps): bump the cargo group with 8 updates (#133)
- chore(deps): bump lopdf from 0.45.0 to 0.47.0 (#134)

---

## [1.4.11] - 2026-12-05

### Fixed

The v1.4.10 tag produced no installers: a lockfile update moved the Tauri Rust crates to a newer minor than the npm packages, so the release build failed. This version restores the Tauri versions of the last published release and keeps the security updates.

### Changed

Dependency and CI updates merged since v1.4.10, each with green checks:

- fix(deps): Tauri-Versionen zwischen Rust und npm wieder angleichen (#130)

---

## [1.4.10] - 2026-12-05

### Changed

Dependency and CI updates merged since v1.4.9, each with green checks:

- security(deps): Lockfile auf kompatiblen Stand heben (Dependabot-Warnungen, cargo audit) (#128)

---

## [1.4.9] - 2026-10-12

### Changed

Dependency and CI updates merged since v1.4.8, each with green checks:

- chore(deps): bump the npm group across 1 directory with 3 updates (#107)
- chore(deps): bump the cargo group with 3 updates (#108)
- chore(ci): bump the actions group with 5 updates (#109)
- chore(deps): bump source-map-js from 1.2.1 to 1.2.2 in /frontend (#111)

---

## [1.4.8] - 2026-10-11

### Fixed

- The OpenSSF Scorecard badge in the README showed a broken image on GitHub. The live badge is fetched through GitHub's image proxy, which gives up after four seconds, and the Scorecard lookup behind it often takes longer. The badge is now a small image stored in `docs/badges/` with the score of the last release, so it always loads.

---

## [1.4.7] - 2026-10-11

### Security

Fixes for the two low-severity findings of the Claude Security scan of 2026-10-11:

- PDF text extraction now bounds decompression (8 MiB per stream), skips PDFs over 50 MiB and runs off the async runtime, so a crafted PDF with nested Flate streams can no longer exhaust memory (CWE-409).
- The CLI `organize` output prints file names with Debug formatting, so control characters and escape sequences in hostile file names can no longer reach the terminal (CWE-150).

---

## [1.4.6] - 2026-09-30

### Changed

Dependency and CI updates merged since v1.4.5, each with green checks:

- chore(deps): bump dirs from 6.0.0 to 7.0.0 (#100)
- chore(deps): bump vite from 8.3.0 to 8.3.1 in /frontend in the npm group (#105)

---

## [1.4.5] - 2026-09-30

### Changed

- Dependabot no longer raises minor and major updates of the Tauri stack, neither for the Rust crates (`tauri`, `tauri-*`) nor for the npm packages (`@tauri-apps/api`, `@tauri-apps/plugin-*`). The Tauri CLI refuses to build when a crate and its npm package differ in major or minor version, Dependabot raises the two sides in separate pull requests, and the regular CI never runs `tauri build`. A merged npm group could therefore leave the Rust side behind while every check stayed green, and only the release build failed. Patch updates still arrive on both sides. Minor and major updates of the Tauri stack are now made by hand, both sides in one change.

---

## [1.4.4] - 2026-09-30

### Changed

- **Own app icon.** Until now every tool in the portfolio carried the same RayStudio logo, byte for byte identical, so they could not be told apart in the Dock or in the title bar. LifeSort now gets its own mark in the established house style: a round frame with a gold edge, a deep dark ground, the initials in a Didone serif and the golden ray with a sparkle across it.

  There are two versions, as Apple and Microsoft also keep it: from 128 points upwards the detailed one with the lettering, below that one without. Letterspaced capitals turn into a grey stripe at 32 points and only take space away from the initials.

  The colour values were read from `RegistrarCheck.png` rather than estimated: ground `#010d22`, gold from `#a7782f` through `#e2c47e` to `#ca9f4d`. The SVG sources live in `src-tauri/icons/source/`, so the mark can be changed later without rebuilding it.

---

## [1.4.3] - 2026-09-27

### Changed

Dependency and CI updates merged since v1.4.2, each with green checks:

- chore(ci): bump the actions group across 1 directory with 5 updates (#91)
- chore(deps): bump the npm group across 1 directory with 10 updates (#93)
- chore(deps): bump lopdf from 0.44.0 to 0.45.0 (#101)
- chore(deps): bump the cargo group across 1 directory with 10 updates (#99)

---

## [1.4.2] - 2026-09-25

### Fixed

- **The Photos permission could not stick.** The macOS app was only signed by the linker, with a generated identifier (`lifesort_tauri-0d773fb7cbf1360b`) instead of `ch.raystudio.lifesort`. macOS ties the Photos permission to that identity, so the Apple Photos mode added in 1.4.0 could not keep its access. The bundle is now signed ad hoc as a whole (`signingIdentity "-"`), which gives it a stable identifier.
- With that signing the app runs under the Hardened Runtime, which refuses the Photos library unless the app declares it. The entitlement `com.apple.security.personal-information.photos-library` is now included.

---

## [1.4.1] - 2026-09-22

### Security

- `event-listener` 5.4.1 to 5.4.2 (RUSTSEC-2026-0221), through `sqlx`; it no longer pulls in `concurrent-queue`. `nanoid` 3.3.16 to 3.3.19 (GHSA-2v37-7h3g-55p8), through the frontend build tools. The remaining known advisories sit in Tauri's GTK and URL-pattern dependencies (`glib`, `unic-*`, `proc-macro-error`) and have no fixed version this project can move to.
- Releases carry signed build provenance: for each download a Sigstore bundle `<file>.sigstore.json` is attached, created by `actions/attest-build-provenance`. `gh attestation verify LifeSort.dmg --repo 9t29zhmwdh-coder/LifeSort` checks that a download was built from the tagged commit by the release workflow.

### Added

- Fuzzing: two `cargo-fuzz` targets feed random input to the parsers that handle untrusted text, the document rules with the cut for the model, and the parsing of model answers. CI runs each for two minutes on every change.
- The OpenSSF Best Practices badge reached "passing": the missing answers were filled in, with links where the criteria require one.

---

## [1.4.0] - 2026-09-22

### Added

- **Apple Photos mode (macOS).** A new tab reads the Photos library through PhotoKit and groups what takes space: videos largest first, screenshots Photos marks, unpicked burst frames, and with the model memes and greeting pictures, photos of receipts and documents, and screenshots Photos did not mark. Each group becomes an album "LifeSort: …". LifeSort never deletes or moves a photo; deleting happens in the Photos app, which frees the space on the iPhone too through iCloud. Favourites are never suggested, the model sees previews only, and a long run can be stopped.
- Tested on a library of 46 photos and 3 videos: all memes, photos of documents and screenshots found, two ordinary photos wrongly under screenshots, favourite left out, a second album creation extends the album. The burst group is untested because the library had no bursts; the README says so.
- `LIFESORT_MAX_PHOTOS`: when set, the Photos mode counts the library and stops before reading anything if it holds more items. Used for testing against a test library.

### Fixed

- Messages in the Photos tab follow a language switch instead of keeping the language they were created in.

---

## [1.3.1] - 2026-09-22

### Changed

- New screenshots in both READMEs, taken from 1.3.0 with the default model: a folder of freely licensed photos with camera-style names, classified by `qwen3.5:4b-mlx`, one duplicate found. The old screenshots showed an interface that no longer exists.
- `docs/benchmark/fetch_images.py` retries throttled downloads and skips an image instead of writing an empty file. An empty file was silently left behind when Wikimedia answered with HTTP 429.

---

## [1.3.0] - 2026-09-22

This release makes the app do what the README says, and changes the README where the app could not. Every claim below was checked in the running app, against a stand-in Ollama server in the tests, or with real models in the new benchmark.

### Fixed

- **"Scan folder" could not open the folder dialog.** The Tauri capability file was missing, and Tauri 2 denies every plugin command without one. It now grants exactly the folder dialog and the confirmation dialog.
- **Moving could destroy files.** Two files with the same name heading for the same folder were renamed onto each other, and the second silently replaced the first. Targets are now unique already in the preview (`IMG_0001 (2).JPG`), a target that appears later gets the next free name, and undo refuses to put a file back where something new now sits.
- **Undo did not survive a restart.** Moves were only kept in memory. They are journaled in SQLite and listed again on the next start. A failed move was stored as `failed("…")`, read back as pending and offered again; the status is now stored correctly.
- **Photos reached the vision model cut off.** The first 512 KB of each file were sent, which for any real photo is a broken JPEG, and HEIC from the iPhone was not readable at all. Photos are now decoded, reduced to at most 1024 px and sent as a complete JPEG; HEIC is read through `sips` on macOS.
- **iPhone screenshots were never recognised.** The size list held 390, 430 and 375, iPhone sizes in points instead of pixels, while any picture with a 1080 edge counted. Screenshots are now recognised by the iOS EXIF marker, the file name, or the exact pixel size of iPhones, iPads, Android phones and Macs. With a model available, a screen size alone no longer decides: the benchmark found 1920 × 1080 photos without EXIF, typical for forwarded messenger images, in the screenshot folder.
- **German documents crashed the classifier.** Text was cut at byte 4000, which panics when that byte falls inside ä, ö, ü or €. It is now cut at a character boundary.
- **Document rules took the first keyword found anywhere.** "Tax" on an English invoice made it a tax document, and "eur" inside "teuer" made any text an invoice. Rules now score whole words per category.
- **The UI loaded results 500 ms after starting a scan**, so any larger folder showed zero files, and it never refreshed after classifying. It now waits for the backend to report completion, including the case where a small folder finishes before the scan call returns.
- **The configured Ollama URL and models were ignored** by the batch classification, which used `localhost`, `llama3` and `llava` regardless of the settings. Settings are now used everywhere and saved in the database instead of being lost on restart.
- **A missing model failed silently.** Every request answered 404 and the run fell back to rules without a word. The app now checks Ollama and both models first and shows a notice when AI is off.
- **Ollama's MLX models failed on every photo.** The MLX engine answers `format: "json"` with 501; such models are now asked without the flag and the JSON is read from the answer.
- **Small Macs ran out of memory.** Without a context size, Ollama reserved 12.5 GB for `qwen3.5:4b` instead of about 4 GB. Requests now ask for 8192 tokens, switch off reasoning, which cost seconds per photo, and use temperature 0, because with the default sampling the same photo landed in different folders on two runs.
- **Duplicates were deleted for good** without a question. They now go to the Trash after a confirmation, through `NSFileManager` on macOS; the crate default asks Finder through AppleScript and blocks behind an Automation prompt.
- **The Photos library could be taken apart.** A scan walked into `.photoslibrary` packages and proposed moving originals out of them. App packages and libraries are now skipped.
- Duplicate count and wasted space were always 0; type detection read whole files, including videos of several gigabytes, to look at 8 KB; hidden folders were walked although "skip hidden" was on.
- Building from a fresh clone failed: the `sqlx` query macros needed a prepared database through `DATABASE_URL`. The queries now run without it, and CI no longer installs `sqlx-cli`.
- The release profile sat in `src-tauri/Cargo.toml`, where cargo ignores it. It now applies, without stripping build-time libraries, which breaks proc macros on macOS.

### Security

- `rustls` 0.23.41 to 0.23.45, closing RUSTSEC-2026-0285, TLS 1.3 handshake messages accepted across encryption level boundaries. `rustls` arrives through `reqwest`; the fix needs newer `aws-lc-rs`, `aws-lc-sys` and `rustls-webpki`, which moved with it. Nothing else in the lockfile changed. LifeSort itself talks plain HTTP to a local Ollama, so the TLS code is only reached if an HTTPS address is configured.

### Changed

- Default model `qwen3.5:4b-mlx` on macOS and `qwen3.5:4b` elsewhere, one model for photos and documents. Chosen by measurement: 92 % of 48 photos and 93 % of 14 documents at 4.1 GB. The old defaults `llava` and `llama3` reached 75 % on the photos. The README has the full table and a recommendation per Mac memory size.
- Folder names follow the UI language; the UI language follows the system language on first start.
- The dashboard, file view and dialogs are fully translated; the duplicates view was German only.
- The interface uses the system font. It loaded Inter from Google Fonts on every start, a network connection an offline app should not make.
- A content security policy replaces `csp: null`; the unused shell and file system plugins are removed.
- CI starts the smoke test with the embedded frontend; before, a debug build waited for a dev server and showed an empty window that still counted as running.

### Removed

- The plugin system, the folder watcher commands and the OCR claim. None of them did anything: the plugin registry was never filled, the watcher commands only wrote a log line, and there is no OCR. The README no longer lists them.

### Added

- `bench_vision` and `bench_text` examples that measure models through the app's own code, with the sources and licences of the test images in `docs/benchmark`.
- Tests for every fix above: 37 in total, including a stand-in Ollama server that checks what really goes over the wire.

---

## [1.2.4] - 2026-08-27

### Fixed

- **The whole interface had lost its spacing.** A global `* { box-sizing: border-box; margin: 0; padding: 0 }` sat in `index.css` outside any cascade layer. Tailwind 4 puts its utilities into real layers, and an unlayered rule beats a layered one regardless of specificity, so every `p-*`, `px-*`, `py-*`, `gap-*` and `space-y-*` in the application was overridden: 85 uses across 6 files. The product name ran straight into its subtitle, the navigation items had no separation, and the scan button rendered as a bare coloured strip against the window edge.

  Under Tailwind 3 the same CSS was harmless, because those utilities were not layered. The regression therefore arrived with the Tailwind 4 upgrade and was invisible to both the typecheck and the production build. Wrapping the reset in `@layer base` restores the layout the markup has described all along; no markup was touched.

  Found while fixing the same defect in LogLens. A sweep across the other Tauri projects found it here and in StateForge; ClarityDesk, BugRadar, DeviceHealth, LifePlanner, MailLoom and CleanFlow are unaffected.

### Security

- `h2` 0.4.15 to 0.4.19, closing RUSTSEC-2026-0258, unbounded empty DATA frames. The advisory was published on 2026-08-17, after this project's last pipeline run, so it surfaced on the next build rather than through any change here. `h2` arrives transitively through `reqwest` and `hyper`; only that one package moved, everything else in the lockfile is untouched.

---

## [1.2.3] - 2026-08-05

### Changed

- TypeScript 5.9.3 to 7. No source change was needed. The production build runs `tsc` ahead of vite, so the typecheck has to pass for anything to be produced at all, and the output comes out with the same content hashes as before.

---

## [1.2.2] - 2026-08-05

### Changed

- The `glib` advisory GHSA-wrw7-89jp-8q8g is now recorded in `SECURITY.md` and its unreachable versions ignored in `dependabot.yml`, matching the six sibling repositories. It had been dismissed as tolerable risk here, which left it invisible while Dependabot kept attempting an update that cannot succeed: `tauri` 2.11.5 requires `gtk ^0.18`, `gtk` 0.18.2 requires `glib ^0.18`, and cargo rejects 0.20.0 outright. The dismissal has been withdrawn so the entry and the Security tab agree.

---

## [1.2.1] - 2026-08-05

### Added

- A smoke test in CI: the application is built, started, and checked to still be running five seconds later. Until now the pipeline only ever established that the code compiles. A program that builds cleanly and dies on launch would have passed every check and been discovered by whoever downloaded it.
- It runs on Linux and macOS. The Linux job needs `xvfb`, since a GTK window closes immediately without an X server, and that would produce a failure the runner invents rather than one the code has.
- The test also fails on a panic in the output even when the process survives, because a background task that dies quietly leaves the window open and useless.

---

## [1.2.0] - 2026-08-03

### Changed

- `infer` 0.19 to 0.22. The detected MIME type decides which folder a file is sorted into, so this one is checked by tests rather than by a green build: PNG, JPEG, PDF and ZIP still resolve to the same types through magic bytes, and files without a signature still fall back to the extension.
- `recharts` 2 to 3, a real major that this repository actually uses. The dashboard pie chart was rendered in a real DOM under both versions with the same data and produced the same four segments and two labels. The bundle dropped from 596 kB to 553 kB.
- The cargo group: `async-trait` 0.1.89 to 0.1.91, `clap` 4.6.1 to 4.6.5, `tauri-plugin-dialog` 2.7.1 to 2.7.2.
- `vite` 8.1.5 to 8.2.0, `@vitejs/plugin-react` 6.0.4 to 6.0.5 and `postcss` 8.5.24 to 8.5.25.
- `github/codeql-action` 4.37.3 to 4.37.4 and `actions/attest` 4.2.0 to 4.2.1, merged separately and carried by this version.

### Added

- Two tests over MIME detection: four magic-byte signatures through `infer`, and the extension fallback for files without one. A version that reports a different type, or none, would sort files into the wrong folder without any crash or build failure.

---

## [1.1.1] - 2026-08-03

### Fixed

- Corrects a claim in the 1.1.0 entry. It said that leaving `rounded` in place would have halved every corner radius, because version 4 shifted the scale. That is wrong. Measured directly under Tailwind 4.3.3: `rounded` is still 0.25rem and is kept as an alias. The scale did shift, but under the name `rounded-sm`, which now means 0.25rem where it meant 0.125rem before. The dangerous case is source that already used `rounded-sm`, and this repository never did, so the rename changed nothing visually. The migration itself was correct; the reason given for it was not.

---

## [1.1.0] - 2026-08-03

### Changed

- Tailwind CSS 3 to 4. `tailwind.config.ts` is gone; the custom colours and the mono stack are theme variables in the stylesheet now, and PostCSS uses `@tailwindcss/postcss`.
- Three utility renames went through five components: `rounded` to `rounded-sm` six times, `outline-none` to `outline-hidden` three times, `flex-shrink-0` to `shrink-0` five times. The first one matters most, because version 4 shifted the radius scale by one step and the old name now means half as much.
- autoprefixer is no longer a dependency. Built once with it and once without, the stylesheet comes out with the same content hash, so it was contributing nothing.

---

## [1.0.17] - 2026-08-02

### Changed

- React 18 to 19, together with `react-dom` and both type packages. Dependabot had split these across separate pull requests and neither could be merged alone: `@types/react-dom` 18 requires `@types/react` 18, so raising either one left npm unable to resolve the peer dependency. All four move together here.
- No code changes were needed, checked against the list of things React 19 removes rather than assumed: `createRoot` is already in use, and there are no string refs, no `propTypes`, no argument-less `useRef`, no `forwardRef`, no `defaultProps` and no callback refs. Typecheck and production build both clean.

---

## [1.0.16] - 2026-08-02

### Changed

- `notify-debouncer-full` 0.6.0 to 0.7.0, merged since 1.0.15 and carried by this version. The watcher here re-reads on any debounced event rather than filtering by kind, so the Windows defect found in LogLens does not apply.

---

## [1.0.15] - 2026-07-31

### Fixed

- CI checked only macOS while the release builds for macOS, Linux and Windows. The AppImage and the Windows installer went out without ever having been compile-checked, so a fault appearing only on those platforms would have surfaced in a user's download rather than in a pull request. `check` now runs as a matrix over all three. The Linux runner installs the same GTK and WebKit packages the release workflow installs, since Tauri does not build without them.
- The `solo-main-protection` ruleset now requires `Check (ubuntu-latest)`, `(macos-latest)` and `(windows-latest)` instead of the old single `Check`. Renaming a job without moving the required context leaves every later pull request permanently unmergeable while looking green.

---

## [1.0.14] - 2026-07-30

### Changed

- The README opens with what the tool is for instead of what it is built with. Both language versions previously began "AI-powered file organizer", the same phrase CleanFlow used, so a reader looking at both could not tell which one to pick. The repository description is rewritten for the same reason.
- The opening now names the case this tool is **not** for and links to CleanFlow by name. The exclusion is the sentence that saves the wrong reader ten minutes, and between two tools that sound alike it is worth more than any feature list.

---

## [1.0.13] - 2026-07-29

### Security

- The release workflow no longer grants `contents: write` for its whole run. The permission moves to the one job that publishes the release, and everything else runs with `contents: read`. OpenSSF Scorecard scores the Token-Permissions check 0 out of 10 whenever any workflow holds a top-level write permission, regardless of how little of the run needs it, so this single line was what held the check at zero.
### Added

- `frontend/src/vite-env.d.ts`, referencing `vite/client`. Vite has always declared modules for `*.css` and the other asset types it handles, but nothing in this project pulled that declaration in. TypeScript 5 accepts the untyped side-effect import of `index.css` regardless, so the gap stayed invisible; TypeScript 7 rejects it with `TS2882`. The file belongs to Vite's own project scaffold and was simply missing, so this closes an existing hole rather than preparing for a specific upgrade.

---

## [1.0.12] - 2026-07-29

### Changed

- `sqlx` 0.8 to 0.9. This is the last of the eight breaking updates split out of the grouped cargo bump.

### Added

- A runtime test for the database layer. Every call site stayed type-correct across this bump, but a database library can change how migrations are applied or how SQLite values map back into Rust without any of that showing up at compile time. The test opens a fresh database through `db::open`, checks that sqlx recorded applied migrations, and opens it a second time to confirm reopening is a no-op rather than an error, which is what every start after the first one does. It passes against both 0.8 and 0.9, so it measures the behaviour rather than the version.

---

## [1.0.11] - 2026-07-29

### Changed

- `notify` 6 to 8, together with `notify-debouncer-full` 0.3 to 0.6. The two move as a pair: the debouncer wraps a watcher from `notify`, so a version of it that matches `notify` 8 is required and cannot be chosen independently.
- The watcher struct names `RecommendedCache` instead of `FileIdMap`. The cache type `new_debouncer` returns is chosen per platform, so naming one of them concretely compiles only on the platform where that choice happens to match. It built on macOS and failed on the Linux coverage runner with `expected Debouncer<INotifyWatcher, FileIdMap>, found Debouncer<INotifyWatcher, NoCache>`.
- The file watcher registers its path directly on the debouncer. `Debouncer::watcher()` is deprecated in 0.6 and no longer returns a watcher that `watch` can be called on, so `debouncer.watcher().watch(path, ...)` becomes `debouncer.watch(path, ...)`. This is the only source change among the eight breaking updates split out of the grouped cargo bump.

---

## [1.0.10] - 2026-07-29

### Changed

- `reqwest` 0.12 to 0.13, with `rustls` named explicitly in the feature list.

### Security

- The TLS backend changes here, not only the certificate roots. This crate named no TLS feature and lived on the defaults, which meant native-tls under 0.12; in 0.13 `default-tls` points at `rustls`. Naming `rustls` in the manifest makes that switch visible instead of letting it happen silently through a changed default.
- TLS now trusts the operating system's certificate store: the `rustls` feature in 0.13 pulls in `rustls-platform-verifier`. A machine that trusts an internal certificate authority works without extra configuration, and the trust decision moves onto the machine the tool runs on.
- The rustls crypto provider is `aws-lc-rs`, which is what the `rustls` feature selects in 0.13.

---

## [1.0.9] - 2026-07-29

### Removed

- `keyring` as a dependency. It was declared in the workspace and pulled into both `ls-core` and the Tauri app, but no file outside those three manifests ever referenced it. LifeSort talks to a local Ollama instance and holds no API key that would need a credential store.
- It could not have worked as one either. `keyring` 3 ships no default features, and the declaration named none, so no platform backend was compiled in. Anyone wiring it up in that state would have got a store that silently persists nothing. Removing it is therefore better than the bump to 4 it was scheduled for: an unused dependency that cannot do its job still enlarges the dependency surface and the SBOM, and still has to be reviewed on every advisory.

---

## [1.0.8] - 2026-07-29

### Changed

- `base64` 0.22 to 0.23, `dirs` 5 to 6, `infer` 0.16 to 0.19 and `lopdf` 0.42 to 0.44. All four cross a major boundary but need no change in this codebase: the parts of their APIs used here did not move. They are grouped because that is exactly what they have in common, and separating them further would suggest a difference that is not there.

---

## [1.0.7] - 2026-07-29

### Changed

- Lock file updates for `serde_json`, `tokio`, `uuid`, `thiserror`, `anyhow` and `regex`. These are the compatible part of a grouped update that also carried eight breaking bumps. Splitting them out means the routine half can land on its own, and each breaking dependency gets reviewed for what it actually changes rather than waved through inside a pull request that reads as routine.

---

## [1.0.6] - 2026-07-29

### Changed

Dependency and workflow updates merged since 1.0.5:

- chore(ci): bump the actions group across 1 directory with 3 updates
- chore(deps): bump the npm group across 1 directory with 4 updates

---

## [1.0.5] - 2026-07-28

### Fixed

- The CodeQL job requested `packages: read`, `actions: read` and `contents: read` at job level, repeating grants the workflow level already provides. OpenSSF Scorecard counts that as excessive token permissions and scores `Token-Permissions` at 0 out of 10 for it. The job now requests only `security-events: write`, which is the one grant that genuinely exceeds the workflow default.

## [1.0.4] - 2026-07-28

### Changed

- CodeQL moved from GitHub's default setup to an advanced setup with a committed `.github/workflows/codeql.yml`. The default setup skips pull requests that touch no code of a given language, so a dependency pull request changing only a lock file reported `skipping` on the required `Analyze (...)` checks forever and could never be merged. The workflow runs on every pull request regardless of what changed. It also uses the `security-extended` query suite, which the default setup does not allow choosing. Required checks are unchanged: verified on `BugRadar` that all eight, the generic `CodeQL` check included, turn green under this setup.
- Dependabot now groups only minor and patch updates per ecosystem; majors arrive as individual pull requests. The previous grouping put React 18 to 19, Tailwind 3 to 4 and similar breaking changes into one pull request together with urgently needed security patches, which made the whole batch unreviewable and unmergeable. Actions stay grouped wholesale. Follows `engineering-standards` v0.11.0.

## [1.0.3] - 2026-07-28

### Security

- `postcss` updated to 8.5.24, closing a high-severity path traversal in the source map auto-loading via `sourceMappingURL` that affects all versions up to and including 8.5.17.

Applied as a normal pull request rather than by merging Dependabot's, because Dependabot pull requests cannot currently pass this repository's required checks: CodeQL runs through GitHub's default setup, which does not trigger on a pull request that only touches a lock file, so its checks report `skipping` and never turn green. Bypassing a required check is not an option per `standards/ci-cd.md` section 7, so the fix takes the route that runs the full pipeline.

## [1.0.2] - 2026-07-28

### Added

- `.github/dependabot.yml`, covering GitHub Actions, the Cargo workspace and the frontend npm packages, with grouped weekly updates. The file was missing, and without it there are no version updates at all: security alerts only fire for disclosed vulnerabilities. Follows `engineering-standards` v0.10.0.

### Fixed

- `frontend/package.json` carried version 0.2.8 while the workspace and `tauri.conf.json` were on 1.0.1, the tagged version. All manifests now agree, so the next bump can touch every file that carries a version, as `release-process.md` section 2 requires.
- `actions/checkout` was pinned to two different SHAs across the workflows. All now use v7.0.1 with the full version in the comment.

## [1.0.1] - 2026-07-20

### Changed

- OpenSSF Scorecard workflow and badge.
- `copilot-instructions.md` for consistent AI-assisted contributions.
- Coverage reporting in CI (cargo-tarpaulin).
- Split the README's security/CI badges onto their own line, separate from the platform/tech/AI badges (they were rendering as a single merged line).

## [1.0.0] - 2026-07-18

First stable release: a real, packaged, installable distribution exists
for macOS, Windows, and Linux (DMG, EXE installer, deb/rpm, AppImage),
the prerequisite for a 1.0 release per this portfolio's own SemVer
discipline.

## [0.2.9] - 2026-07-17

### Changed

- README/README.de: marked Ollama as "(optional, for AI-assisted
  sorting)": core scan/hash/dedup/move already work without it.

## [0.2.8] - 2026-07-13

### Added

- Documented the EN/DE language toggle in README.md/README.de.md; it was already implemented and working but not mentioned.

## [0.2.7] - 2026-07-12

### Fixed

- Removed em-dashes/en-dashes across ARCHITECTURE.md, CONTRIBUTING.md, and several Rust source comments/string literals (Swiss German orthography rule).
- Removed stale scaffold-tool bookkeeping files SKELETON.md and TEMPLATE_NOTES.md.

## [0.2.6] - 2026-07-12

### Security

- Rewrote SECURITY.md to the portfolio's current standard (GitHub Security Advisory reporting, 48h response target, Latest-only supported version; the previous version incorrectly said "0.1.x" was supported).
- Documented a Dependabot-flagged advisory (glib, transitive via Tauri's Linux GTK bindings) as an accepted, time-boxed exception.

## [0.2.5] - 2026-07-12

### Added

- Release workflow (`.github/workflows/release.yml`): builds and attaches macOS (DMG), Windows (NSIS installer), and Linux (AppImage) bundles to a GitHub Release on every tag push. Previously, no release ever had an installer attached.
- README/README.de.md: Download section linking to the latest release's installers.

### Security

- Bumped `vite` (v5 to v8) and `@vitejs/plugin-react` (v4 to v6) together to resolve a Dependabot-flagged advisory (esbuild dev-server request/response exposure). Dev-server only, does not affect the built application. Also added `esbuild` as an explicit dev dependency: Vite 8 no longer bundles it by default, and this project's `vite.config.ts` explicitly requests `minify: 'esbuild'`.

### Fixed

- All GitHub Actions in `ci.yml` pinned to a commit SHA, matching the portfolio's Action Pinning standard.

## [0.2.4] - 2026-07-11

### Fixed

- SemVer correction: v0.1.1 added a genuine new feature (full English/German UI with a language toggle) but was versioned as a patch. Renumbered v0.1.1 through v0.1.4 to v0.2.0 through v0.2.3 (same commits, tags and releases recreated at identical SHAs), per the portfolio's SemVer discipline (patch = fix, minor = feature, major = finished product).
- Removed an eszett (ß) from TEMPLATE_NOTES.md; the project uses Swiss German orthography (ss, not ß).
- Removed em-dashes from TEMPLATE_NOTES.md's file list.

## [0.2.3] - 2026-07-11

### Added

- Documented Dual-Licensing assessment (Community-only) in ROADMAP.md.

### Fixed

- Removed em-dashes from ROADMAP.md and SECURITY.md.

## [0.2.2] - 2026-07-11

### Fixed

- Updated actions/setup-node to its latest major version in CI, since GitHub is deprecating the Node.js 20 runtime and the previous version was being forced onto Node 24 and crashing during post-run cleanup.

## [0.2.1] - 2026-07-10

### Changed

- Moved the "New here? -> beginners guide" callout in README.md above Features (previously only appeared near Requirements)

### Added

- Added the "New here?" beginner guide callout to README.de.md (was missing)

## [0.2.0] - 2026-07-07

### Fixed
- App crashed on every launch: `main.rs` called `tokio::runtime::Handle::current()` from inside Tauri's synchronous `setup()` closure, which has no active Tokio context; switched to `tauri::async_runtime::block_on()`
- Missing `sqlx` workspace dependency and missing Tauri icon set (caused a `generate_context!` panic)
- CI excluded the `lifesort-tauri` crate from check/clippy/test, so these issues went undetected; CI now covers the full workspace plus a new frontend typecheck/build job
- CSS `@import` ordering issue
- LICENSE copyright line formatting

### Added
- Full English/German UI with a language toggle (English default, German switchable)
- Onboarding sections in README: how the app runs, in-practice summary, uninstall/cleanup steps
- Real EN/DE screenshots of the running app

## [0.1.0] - 2026-06-12

### Added
- Recursive file scanner for arbitrary source directories
- AI classifier via local Ollama model (photos, documents, media recognition)
- Duplicate detection using hash comparison
- Folder structure generator: Photos/People/Places/Events, Documents/Invoices/Contracts/Taxes, Downloads/Installers/Archives, Media/Videos/Audio
- One-click execute with full undo support (SQLite undo log)
- Tauri v2 desktop shell with React/TypeScript frontend
