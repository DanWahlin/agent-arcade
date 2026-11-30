# Changelog

All notable changes to Agent Arcade.
## [0.6.5] - 2026-11-30

### ⚙️ CI/CD & Build

- Chore: update application dependencies
## [0.6.4] - 2026-10-20

### ⚙️ CI/CD & Build

- Sign Windows release builds with Azure Artifact Signing ([#12](https://github.com/DanWahlin/agent-arcade/issues/12))
- Release v0.6.4
## [0.6.3] - 2026-10-04

### ⚙️ CI/CD & Build

- Chore: update dependencies and sync canvas
- Release v0.6.3

### 📦 Updates

- Update Omarchy package for v0.6.2
## [0.6.2] - 2026-09-14

### 🚀 Features & Improvements

- Add Omarchy Package Repository packaging for agent-arcade-bin

### 📚 Documentation

- Document Omarchy package install for Linux

### 🧪 Testing

- Respect system package managers

### ⚙️ CI/CD & Build

- Release v0.6.2

### 📦 Updates

- Bump agent-arcade-bin packaging to 0.6.1

### 💼 Other

- Use Agent Arcade game names in OPR PR body
## [0.6.1] - 2026-09-05

### 🚀 Features & Improvements

- Docs: add Surface Defense gameplay GIF
- Improve rendering performance and cross-platform reliability

### ⚙️ CI/CD & Build

- Remove Copilot co-author trailer from release script
- Release v0.6.1

### 💼 Other

- Optimize Linux performance and portability
## [0.6.0] - 2026-08-13

### 🚀 Features & Improvements

- Add Surface Defense game with docs site and arcade canvas updates

### ⚙️ CI/CD & Build

- Release v0.6.0
## [0.5.3] - 2026-07-24

### 🐛 Bug Fixes

- Fix stale shortcut registration on inactive swaps and paused-hidden restore

### ⚙️ CI/CD & Build

- Release v0.5.3
## [0.5.2] - 2026-07-23

### 🚀 Features & Improvements

- Feat: enhance GIF loading with retry mechanism and error handling
- Add contributor tooling: CI, issue templates, skills, and docs
- Add Copilot CLI arcade canvas

### 🐛 Bug Fixes

- Fix global shortcut handling and multi-monitor window placement
- Fix HUD cursor tracker stall after resume

### 📚 Documentation

- Remove unused GIF preload tags from docs index
- Update README.md
- Update README with project development details

### 🧪 Testing

- Only run CI when code/test/asset files change
- Test end-user flows: mute, pause/resume, settings, and game switching

### ⚙️ CI/CD & Build

- Release v0.5.2

### 📦 Updates

- Update arcade canvas credits
- Update arcade canvas catalog id

### 💼 Other

- Optimize header image
- Remove ability to enter blank issue
- Save uncommitted changes
- Refine arcade canvas extension behavior
## [0.5.1] - 2026-04-27

### 🔧 Refactoring

- Rename Planet Guard to Planet Guardian

### ⚙️ CI/CD & Build

- Release v0.5.1
## [0.5.0] - 2026-04-27

### 🚀 Features & Improvements

- Feat: Planet Guard game, crash fixes, scene cleanup, and UI improvements

### ⚙️ CI/CD & Build

- Release v0.5.0
## [0.4.0] - 2026-04-24

### 🚀 Features & Improvements

- Add dual-shot power-up to Galaxy Blaster
- Feat: add ready screen, fix game switching, improve Galaxy Blaster enemies

### 🐛 Bug Fixes

- Fix: update credits and remove a planning doc

### ⚙️ CI/CD & Build

- Release v0.4.0
## [0.3.3] - 2026-04-22

### ⚙️ CI/CD & Build

- Release v0.3.3
## [0.3.2] - 2026-04-22

### 🚀 Features & Improvements

- Feat: add blog post link about creation process and remove outdated blog file

### 🐛 Bug Fixes

- Fix: make update banner clickable during gameplay

### ⚙️ CI/CD & Build

- Release v0.3.2
- Expand Running Locally prerequisites with explicit install steps ([#5](https://github.com/DanWahlin/agent-arcade/issues/5))

### 📦 Updates

- Feat: auto-download and install updates via Tauri updater

### 💼 Other

- Feat: display app version in settings dialog
## [0.3.1] - 2026-04-22

### 🚀 Features & Improvements

- Docs: add acknowledgment for John Papa's Alien Onslaught game PR
- Feat: add Valkyrie Drift sound asset
- Add background image cover to header of website

### 🐛 Bug Fixes

- Fix: narrow artifact upload globs to exclude deb/app internals
- Fix: unregister ESC shortcut when window is hidden

### ⚙️ CI/CD & Build

- Release v0.3.1
## [0.3.0] - 2026-04-22

### 🚀 Features & Improvements

- Add Copilot CLI install instructions and clarify asset downloads
- Use auto mode for Copilot CLI prompt and add macOS sudo note
- Add Copilot CLI install and Assets guidance to release notes template
- Add --allow-all flag to copilot install prompt
- Add Alien Onslaught — Space Invaders-style game ([#2](https://github.com/DanWahlin/agent-arcade/issues/2))
- Add game screenshots to README and Playwright tests for all games ([#3](https://github.com/DanWahlin/agent-arcade/issues/3))
- Feat: implement updater and opener plugins, add update notification banner
- Fix: CI signature concatenation, update checker guard, add aliens GIF and robot voice
- Add test-updater script and new image assets for updater simulation

### 🐛 Bug Fixes

- Tune Alien Onslaught layout and fix game-over bug

### 📚 Documentation

- Refine installation instructions in README.md

### ⚙️ CI/CD & Build

- Update build.yml
- Update build.yml
- Release v0.3.0

### 💼 Other

- Use copilot --autopilot -p for install prompt
- Remove --autopilot flag from copilot install prompt
## [0.2.0] - 2026-04-21

### 🚀 Features & Improvements

- Add asset references for space shooter and platformer resources
- Add macOS quarantine command and update tagline in release notes
- Update README to refine project description and add new gameplay video
- Add Windows SmartScreen instructions to release notes
- Add Linux AppImage chmod instructions to release notes
- Add blog for now
- Add webp image
- Add AGENTS.md with project overview, repository structure, tech stack, and CI/CD details
- Update installation instructions and add local running guide in README.md
- Enhance gameplay mechanics in CosmicRocks and NinjaRunner scenes
- Refactor invincibility duration in tests, update player position checks, and implement HUD logic
- Add git-cliff changelog generation and update release workflow
- Add release script to bump version across all config files
- Add NSIS installer config for smoother Windows upgrades

### 🐛 Bug Fixes

- Fix hero tagline to fit on one line
- Fix margin
- Update .gitignore to include blog.md and fix GitHub Copilot CLI link in README
- Fix image format in blog.md for Agent Arcade banner
- Rename game, fix icons

### 🔧 Refactoring

- Rename asset folders to match game names

### 📚 Documentation

- Update homepage tagline: remove 'stress-relief'
- Update README and HTML files: refine descriptions, update Phaser version, and remove unnecessary tagline
- Redesign homepage with GIF carousel, lightbox, responsive layout
- Update README to include GitHub Copilot CLI in project description
- Update README to include website link for easier access
- Update webpage
- Document release process in AGENTS.md

### ⚙️ CI/CD & Build

- Reduce section spacing by half
- Move release script to scripts/release.js for readability

### 📦 Updates

- Update copyright holder in LICENSE file to Dan Wahlin
- Update GIF assets for agent arcade visuals
- Update text
- Bump version to 0.2.0
- Use Node.js 24 for GitHub Actions, bump setup-node to Node 22

### 💼 Other

- Change order of elements
- Revise blog content for clarity and detail on project development and artwork generation
## [0.1.0] - 2026-04-20

### 🚀 Features & Improvements

- Add CI/CD: GitHub Actions build for Windows/Mac/Linux
- Add README with controls, build instructions, and sprite credits
- Improve release: organize downloads by platform, exclude blockmaps
- Add AgentDrift scene: Implement Asteroids-style space shooter with ship controls, asteroids, bullets, and UFO enemy mechanics
- Add pause UX: shrink to HUD bar, close button, reduce glow
- Rename games, add sounds, UI improvements
- Add Ninja Runner sounds, draggable HUD, UI polish
- Add Ninja Runner sound effects, fix pause overlay, tighten hitbox
- Heart extra-life, enhanced sounds, fire glow, safe respawn
- Add icon.ico and icon.icns to bundle icon list
- Add GitHub Pages site and deploy workflow
- Add visual effects, platform variety, Playwright tests, and bug fixes
- Add minimize button to hide app and update HUD styles
- Add mute toggle, Galaxy Shooter spritesheet swap, and meteor hazards

### 🐛 Bug Fixes

- Code review fixes: localStorage safety, leaderboard dedup, DRY respawn
- Fix CI: set Linux .deb maintainer in electron-builder config
- Fix code review issues: security, memory leaks, cross-platform
- Fix CI/CD: set electron-builder output to build/, disable auto-publish
- Fix pause/unpause with global Escape shortcut
- Fix code review issues and update CI for Tauri
- Fix icon.ico and icon.icns to use proper formats
- Fix: gate RunEvent::Reopen behind target_os macos (Linux build fix)

### 🔧 Refactoring

- Rename to Agent Arcade + gameplay polish
- Major update: Galaga gameplay, asset cleanup, rename, Phaser 4

### 📚 Documentation

- Standardize release asset names and update README controls

### 🎨 Styling

- Initial commit: Agent Break - Mario-style desktop overlay game

### 📦 Updates

- Replace Nintendo sprites with free JuhoSprite assets + major upgrades
- Update macOS install instructions: use sudo xattr -rd for Gatekeeper bypass

### 💼 Other

- Modular scene architecture + gameplay features
- Migrate from Electron to Tauri v2
- Enable HUD interaction during gameplay via cursor polling
- Restore help button, always-visible close button, UI tweaks
- Tighten hero tagline line-height
