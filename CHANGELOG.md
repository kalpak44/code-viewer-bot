# Change Log

All notable changes to the "code-viewer-bot" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## [0.1.59]

- Dependency updates: #188

## [0.1.58]

- Dependency updates: #186, #187

## [0.1.57]

- Dependency updates: #185

## [0.1.56]

- Dependency updates: #184

## [0.1.55]

- Dependency updates: #183

## [0.1.54]

- Dependency updates: #182

## [0.1.53]

- Dependency updates: #181

## [0.1.52]

- Dependency updates: #180

## [0.1.51]

- Dependency updates: #179

## [0.1.50]

- Dependency updates: #177, #178

## [0.1.49]

- Dependency updates: #175

## [0.1.48]

- Dependency updates: #174

## [0.1.47]

- Dependency updates: #173

## [0.1.46]

- merged prettier 3.10.2 to 3.10.3 dependency patch update

## [0.1.45]

- merged patch updates for caniuse-lite and @babel dev dependencies

## [0.1.44]

- minor and patch npm dev dependency updates; no consumer-facing change

## [0.1.43]

- dev dependency patch bumps (@babel/helpers, @babel/core)

## [0.1.42]

- two dev-dependency patch/minor bumps merged; lockfile-only, no consumer-facing change

## [0.1.41]

- merged npm patch-level dev dependency updates

## [0.1.40]

- two merged @babel patch dependency bumps

## [0.1.39]

- merged dependabot patch/minor indirect dev-dependency bumps (#150)

## [0.1.38]

- merged two bot dependency updates with no consumer-facing API changes

## [0.1.37]

- merged transitive dev-dependency patch/minor bumps (#147); no shipped behavior change

## [0.1.36]

- merged patch-level Babel dev dependency updates

## [0.1.35]

- patch-level Babel dev dependency updates

## [0.1.34]

- merged patch bump of dev transitive caniuse-lite via #132

## [0.1.33]

- dev dependency bumps: eslint 10.16.0 (#130) and cross-spawn 7.1.2 (#131)

## [0.1.32]

- merged five dependabot patch dev-dependency bumps (#124 #125 #126 #127 #129)

## [0.1.31]

- merged patch and minor dev dependency updates (#123)

## [0.1.30]

- merged caniuse-lite patch bump (#122)

## [0.1.29]

- dev-only npm dependency maintenance merged; no consumer-facing change

## [0.1.28]

- patch/minor dev dependency updates in #114

## [0.1.27]

- merged a patch/minor dev dependency update

## [0.1.26]

- merged electron-to-chromium 1.5.485 to 1.5.489 dependency update

## [0.1.25]

- patch and minor dependency updates merged in #111

## [0.1.24]

- npm minor and patch dependency updates merged in #110

## [0.1.23]

- merged npm dev-dependency minor/patch group (#109)

## [0.1.22]

- merged five npm dev-dependency updates in the sweep

## [0.1.21]

- patch and indirect dev dependency updates merged

## [0.1.20]

- merged dependabot dev dependency patch/minor updates

## [0.1.19]

- merged marked 18.1.3 and napi-postinstall 0.3.8 dependency updates

## [0.1.18]

- patch and minor dev dependency updates merged; no consumer-facing change

## [0.1.17]

- merged unrs-resolver 1.12.2 to 1.13.0 dependency update

## [0.1.16]

- semver patch updates merged

## [0.1.15]

- merged npm minor/patch dependency group

## [0.1.14]

- dev dependency updates merged in #84

## [0.1.13]

- merged @babel/traverse 7.29.10 to 7.29.12 (dev dependency patch)

## [0.1.12]

- merged npm patch-level dev dependency group

## [0.1.11]

- merged @napi-rs/wasm-runtime 1.2.5 to 1.2.6

## [0.1.10]

- merged baseline-browser-mapping patch update

## [0.1.9]

- three dependency maintenance updates merged; no consumer-facing API changes

## [0.1.8]

- patch updates to indirect dev dependencies

## [0.1.7]

- dependency maintenance only; no consumer-facing change

## [0.1.6]

- completed the dependency maintenance sweep

## [0.1.5]

- merged dev-dependency patch bumps (electron-to-chromium, marked)

## [0.1.4]

- patch dev-dependency bumps (prettier, @types/node, fb-watchman) merged

## [0.1.3]

- patch/minor dev dependency bumps merged in #68

## [0.1.2]

- minor/patch dev-dependency lockfile bumps from #67

## [0.1.1]

- Added a Content-Security-Policy to the configuration webview, with a per-session nonce
  on its inline script.
- Fixed the cross-window instance lease logging and re-emitting state on every 4-second
  heartbeat even when ownership hadn't changed, because the change check compared the
  full lease payload instead of just who owns it.
- Fixed disabling single-window coordination leaving a stale lock file on disk instead of
  releasing it, because `updateConfig` applied the new config before the release check
  that depends on the old one.
- Added full test coverage for the cross-window instance coordinator (previously
  untested), including the two bugs above and the lease handoff between two windows.

## [0.1.0]

- Fixed `robotjs` failing to load on every platform since 0.0.6: `.vscodeignore` dropped
  `node-gyp-build` and the `robotjs` native prebuilds from the packaged VSIX.
- Added `linux-arm64` and `win32-arm64` as built and published platform targets, for six total.
- Added a release-pipeline smoke test that loads `robotjs` from each packaged VSIX before
  it's accepted, so a packaging regression like the one above fails the build instead of shipping.
- Rewrote `README.md` for the Marketplace listing: Marketplace badges, a features summary,
  required OS permissions, a supported-platforms table, and a troubleshooting section.

## [0.0.5]

- Added `SECURITY.md` with the supported-version policy, private vulnerability reporting process, scope, and the extension's security model.
- Documented the two-stage release pipeline in `README.md`: automatic GitHub Release on push to `main`, followed by a manual Marketplace publish of those same artifacts.

## [0.0.4]

- Added a separate motion toggle so mouse movement can be enabled or disabled independently of workspace file rotation.

## [0.0.3]

- Added single-window coordination so the bot runs in only one VS Code window when multiple instances are open.
- Added instance visibility in the configuration panel to show which window is active and which window you are viewing.
