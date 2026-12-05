# Changelog

All notable changes to this project will be documented in this file.

## [1.9.0] - 2026-12-05

### Fixes

- Fixed macOS builds being reported as "damaged" on Apple Silicon: when no Developer ID certificate
  is configured the release now publishes an ad-hoc signed app instead of an unsigned one.
- Enabled the hardened runtime with explicit entitlements so Developer ID signing and notarization
  work as soon as the Apple secrets are added; incomplete notarization secrets no longer break the
  build.
- Added a signature check to the macOS release job and a pull request workflow that builds,
  verifies, and launches the ad-hoc signed app.
- Added App Store Connect API key (`.p8`) support for macOS notarization alongside Apple ID
  credentials. macOS signing secrets now live in the `macos-signing` environment and are only
  exposed to the packaging step, not to dependency installation.

### Dependencies

- Updated Electron from 42 to 45, electron-builder to 26.18, electron-vite to 6, Vite to 8,
  Vitest to 5, Pinia to 4, jsonpath-plus to 11, @peculiar/x509 to 3, happy-dom to 21, and all
  other dependencies to their latest minor and patch releases.
- Raised the `undici` and `js-yaml` overrides to patched releases; the production dependency audit
  reports no known vulnerabilities.
- Updated `actions/setup-node` to v7 in CI workflows.

## [1.8.0] - 2026-07-28

### Features

- Expanded Textonom from 100 to 127 local transformations after reviewing the official DevToys,
  CyberChef, and DevUtils catalogs.
- Added GZIP compression, JavaScript-style backslash escaping, URL inspection, HTML-to-JSX
  conversion, Nano ID generation, indicator defanging, and Unicode string inspection.
- Added JSONPath queries, JSON Schema 2020-12 validation, unit conversion, PHP serialization, and
  JSON-to-TypeScript, PHP, and Python code generation.
- Added X.509 certificate inspection, Atbash and repeating-key XOR ciphers, IPv4/CIDR inspection,
  and conservative hash-family identification.
- Added fully local QR reading/generation and image conversion/compression with dedicated
  drag-and-drop interfaces, previews, and downloads.

### Improvements

- Extended Smart Paste detection to suggest tools for URLs, defanged indicators, certificates,
  CIDR ranges, hashes, PHP serialized data, JSONPath, and JSON Schema workflows.
- Updated application, README, documentation, and website transformation counts and catalogs.
- Updated vulnerable runtime dependencies and constrained transitive dependencies to patched
  releases; production dependency audit now reports no known vulnerabilities.
- Moved the lint-only TypeScript ESLint configuration out of production dependencies to reduce
  shipped package overhead.

### Tests

- Added round-trip and fixture coverage for compression, escaping, QR pixels, image dimensions,
  ciphers, certificates, structured-data validation, code generation, units, indicators, URLs, and
  Smart Paste detection.

## [1.7.1] - 2026-07-28

### Fixes

- Prevented absent macOS and Windows signing secrets from being exported as empty certificate paths
  during release builds.
- Updated cross-platform release runners from unsupported Node.js 23 to Node.js 24.

## [1.7.0] - 2026-07-28

### Features

- Added **Smart Paste** to the home page. It reads the clipboard only after an explicit click,
  detects JSON, JWT, Base64, XML, dates, query strings, delimited data, and useful plain-text
  patterns locally, then ranks relevant tools and opens the selected tool with the input prefilled.
- Added content-aware fallbacks for multi-line and plain text, including deduplication, sorting,
  statistics, slug, and title suggestions.

### Improvements

- Redesigned the home page, navigation, tabs, transformation workspace, and themes for clearer
  hierarchy, faster category browsing, stronger local-processing cues, responsive layouts, and more
  consistent interaction states.
- Added category filters, richer recent/favorite tool sections, improved search feedback, and clearer
  empty states.
- Focused project support around a concrete goal: funding Windows code signing and Apple
  notarization. Ko-fi is now the primary support action, with Open Collective and Patreon as
  alternatives.
- Updated the GitHub Pages site to the current 100 transformations and 9 categories, added Smart
  Paste messaging, platform-specific download choices, and an explicit signing/notarization funding
  goal.
- Platform download buttons now resolve the matching asset from the latest GitHub release after the
  user clicks, with a release-page fallback.
- Prepared release automation to consume macOS, Apple notarization, and Windows signing credentials
  from GitHub Actions secrets when they become available, while cleanly omitting absent certificate
  variables so unsigned builds continue to work.
- Synchronized the Linux desktop application name so desktop environments can associate the running
  window with its launcher entry.

### Privacy and trust

- Removed the website's third-party affiliate tracker so the public no-telemetry claim matches its
  behavior.
- Corrected the website footer and documentation to consistently identify the Apache License 2.0.
- Removed unused camera and microphone permission descriptions from the macOS bundle configuration.
- Removed the unavailable GitHub Sponsors destination from funding surfaces.

### Tests

- Added unit coverage for Smart Paste detection, explicit clipboard access, ranked suggestions, and
  prefilling transformation tabs.

## [1.6.1] - 2026-07-28

### Improvements

- Replaced the small text-based favorite control with a reusable SVG icon button featuring clearer inactive and selected states, larger click targets, hover and press feedback, keyboard focus styling, tooltips, and reduced-motion support.
- Applied the improved favorite control consistently across transformation cards and the History & Favorites panel.

### Fixes

- Prevented the raised hover state from clipping the top border of cards in the horizontally scrolling Favorites row.
- Prepared a single draft release before parallel platform builds, added per-tag release serialization, regenerated checksums after all artifacts finish, and published releases only after checksum completion.

## [1.6.0] - 2026-07-28

### Features

- **Data Explorer**: Added an interactive tree view for JSON, YAML, and TOML with automatic format detection, path/value copying, and expand/collapse controls.
- **Regex Tester**: Added live match highlighting, capture and named-group details, quick pattern helpers, configurable flags, and JSON result copying.
- **History and favorites**: Added persisted recent-transformation history and favorites, including a dedicated panel and favorites on the home page.
- **System tray tools**: Added optional tray integration with clipboard-based quick transformations and configurable minimize-to-tray behavior.
- **Keyboard shortcuts**: Added a discoverable shortcuts overlay and shortcuts for Settings and History & Favorites.

### Fixes

- Applied tray settings at startup and immediately when changed, restored hidden or closed windows from the tray, and kept explicit Exit behavior distinct from closing to the tray.
- Allowed tray UUID generation with an empty clipboard and removed unused renderer clipboard IPC access.
- Fixed previous-tab navigation and added Command-key parity for tab navigation on macOS.
- Made regex matching work when the global flag is omitted, reported invalid expressions without requiring input text, and synchronized highlighted-preview scrolling.
- Correctly rendered valid JSON primitives, detected single-line TOML, produced safe paths for non-identifier keys, and bounded cyclic or deeply nested tree data.
- Recorded every opened transformation in history, including bespoke transformation pages, and validated persisted history before hydration.

## [1.4.9] - 2026-06-20

### Improvements

- **Donation infrastructure**: Added "Support the Project" section to About dialog and README with links to GitHub Sponsors, Ko-fi, Open Collective, and Patreon. Added GitHub Sponsors to FUNDING.yml.
- **Error handling**: Replaced all `console.error` calls in transformation functions and page components with visible user feedback via toast notifications. Errors are now shown both in the output text area and as toast alerts.
- **Dead code removal**: Removed legacy `save-app-state`/`load-app-state` IPC handlers, preload APIs, and type definitions that were superseded by the per-key persistence system. Removed empty `saveStateBeforeUnload` handler in App.vue.

### Fixes

- **License consistency**: All references now correctly say "Apache License 2.0" to match the LICENSE file.
- **Badge spelling**: Fixed "vibe_debuged" → "vibe_debugged" in README.
- **CHANGELOG accuracy**: Corrected v1.1.0 changelog entry that incorrectly claimed "Migration to React 19" (the app uses Vue 3).
- **AppUserModelId**: Changed from generic `com.electron` to `com.github.netroforge`.
- **Zustand reference**: Removed stale Zustand comment in themes.ts.

### Chores

- Added Dependabot configuration for npm and GitHub Actions dependency updates.
- Stripped redundant `console.error` calls from 43 transformation functions and 24 page components.

## [1.3.0] - 2026-05-02

### Features

- **New Transformations**:
  - UUID Generator (v4, with count and uppercase options)
  - Lorem Ipsum generator (paragraphs, sentences, or words)
  - Slugify (URL-friendly slug)
  - Unix Timestamp ↔ ISO 8601 (both directions)
  - Color Converter (hex / rgb() / hsl())
  - Number Base Converter (binary / octal / decimal / hex)
  - New "Generators" category on the home page
- **PBKDF2 Hash**: Replaces the previous Argon2 transformation, which was a PBKDF2 simulation in disguise. PBKDF2 is now exposed honestly with configurable HMAC algorithm (SHA-1/256/512), iterations, key length, and salt.
- **Global keyboard shortcuts**: Ctrl/Cmd+W closes the active tab, Ctrl/Cmd+H jumps to the home page (alongside the existing Ctrl+K, Ctrl+Tab, and Ctrl+1–9 shortcuts).

### Improvements

- **Hashing off the main thread**: bcrypt and PBKDF2 now run in a Web Worker, so the UI no longer freezes on high cost factors or iteration counts.
- **Update error UX**: Update errors now show a dedicated notification with **Retry** and **Copy details** buttons instead of a generic browser alert.
- **Accessibility**: Tab bar tabs are now exposed as a proper `tablist` with keyboard activation; tab context menu items are keyboard-navigable; home page categories are wrapped in semantic `<section>` elements with `aria-labelledby`.

### Changes

- **Removed**: Argon2 transformation (replaced by PBKDF2).
- **Build**: Removed the unused legacy `.eslintrc.cjs` config; ESLint now uses only the flat `eslint.config.mjs`.

## [1.1.0] - 2025-04-23

### Features

- **New Transformations**: Added several new text transformations:
  - JWT Decode
  - SHA-512 Hash
  - HMAC Generation
  - Markdown to HTML
  - CSV to JSON and JSON to CSV conversion
  - SQL Formatter
  - HTML/CSS/JS Formatter
  - Text Case Converter
  - Remove Empty Lines
  - Remove Duplicate Words
  - Hex Encode/Decode

### Improvements

- **Word Wrap**: Added option to enable/disable word wrap for all text areas
- **Status Bar**: Improved status bar to display the current open tab name
- **Tab Behavior**: Adjusted tab behavior to switch to another open tab when closing a tab
- **CRT Effects**: Optimized CRT effects for better performance
- **Styling**: Fixed various styling issues throughout the application

### Changes

- **Removed Features**:
  - Removed localization support to simplify the codebase
  - Removed saving of content tabs between application restarts

### Other Changes

- **Website**: Updated the project website with new information
- **Funding**: Added GitHub funding configuration
- **Dependencies**: Updated several dependencies to their latest versions:
  - @typescript-eslint/eslint-plugin from 8.30.1 to 8.31.0
  - @typescript-eslint/parser from 8.30.1 to 8.31.0
  - eslint from 9.25.0 to 9.25.1

## [1.0.2] - 2025-04-22

For changes in version 1.0.2, please see the [GitHub release page](https://github.com/Netroforge/textonom/releases/tag/v1.0.2).
