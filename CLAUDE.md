# kiro-sway — Claude project instructions

**This is kiro-sway-nemesis, the testing twin of `~/KIRO/kiro-sway`** (cloned with full history from production `4ed52c5`,
2026-12-03). Package `kiro-sway-nemesis` (recipe `~/KIRO-PKG-BUILD-APPS/kiro-sway-nemesis`, flow `flow-kiro-sway-nemesis`,
nemesis_repo) provides/conflicts `kiro-sway`: an opt-in swap, never on an ISO list. Every change to this edition is
tested here first (Erik, 2026-12-03: a `-nemesis` twin for every tiling WM). **Hold:** nothing goes to production
until Erik promotes all KiroTux ISOs at once, after considerable testing.

**Sync production → twin before every flow:** `git fetch production && git merge production/main` (remote
`production` = `~/KIRO/kiro-sway`). **Differs from production:** its own session entry "Kiro Sway" (`usr/share/wayland-sessions/kiro-sway.desktop` → `usr/bin/kiro-sway-session`)
  seeds `.config/sway .config/waybar/config-sway.jsonc` with `kiro-seed-config`, exports `DESKTOP_SESSION=sway` and execs sway; the upstream entry
  is hidden (`kiro-sway-hide-upstream-session` + pacman hook; the recipe's `.install` hides on install, un-hides on removal). Also (2026-12-05): the session writes the installer keyboard layout (`/etc/vconsole.conf`) into `config.d/10-input`; digit binds are `bindcode` (physical key; the session converts older configs). Study: Kiro-HQ
`STUDIES/TWM-CONFIG-FOLDER-STUDY.md`; test plan `Kirotux/TWM-TWINS-TESTPLAN.md`. **Break test** every round:
`~/.bin/kirotux-break-test.sh --host <box-ip> kiro-sway-nemesis`.

## Overview
Config package for the **Kiro sway edition** — the rock-solid i3-style tiler of the KIROTUX Wayland
line (sibling to [kiro-hyprland](../kiro-hyprland/CLAUDE.md)). Public, open-core, shipped via
`nemesis_repo`. Full research + decisions live in the internal `Kiro-HQ/Kirotux/study-of-sway.md`.

## Edition spec (the WM-variable matrix)
- **Compositor:** **swayfx** (the eye-candy sway fork — blur/rounded corners/shadows). Config-
  compatible with upstream sway; swayfx `Provides`/`Conflicts` sway, so it replaces it. To ship
  plain sway, swap `swayfx` → `sway` in the PKGBUILD `depends` — the config tree is unchanged
  (the swayfx effect lines in `30-appearance` are simply ignored by upstream sway).
- **Config language:** i3-style, **modular** `~/.config/sway/config` (entrypoint: variables +
  `include config.d/*`) → `config.d/NN-*` snippets (sorted-glob load order). Edit the snippet, not
  the entrypoint.
- **Desktop shell:** **waybar + mako + swaybg** — same stack as kiro-hyprland. waybar uses its
  **native** `sway/workspaces` modules (the gap wayfire papered over with `wlr/taskbar`).
- **Autostart:** sway's `exec`/`exec_always` in `config.d/40-autostart` (run via `/bin/sh -c`).
  `autotiling` for automatic split direction. XDG-autostart-only items (`xdg-user-dirs-update`)
  added by hand.
- **Theming:** **pywal**. `set-theme.sh` runs pywal at login → regenerates `waybar/colors.css`,
  rewrites mako + the sway `config.d/35-colors` block, then `swaymsg reload`. Same pipeline shape
  as kiro-wayfire (sway colours are hex, so no float conversion).
- **Lock/idle:** hyprlock + hypridle (wlroots-compatible), reusing kiro-hyprland's `hyprlock.conf`
  + the betterlockscreen blur cache — matches kiro-wayfire for cross-edition lock consistency.
  (swaylock-effects is the sway-native alternative, kept as an optdepend.)
- **Dependencies:** `swayfx` from chaotic-aur/cachyos; everything else from `extra` — **nothing
  into `nemesis_repo`**. This is the cleanest packaging gate in the line alongside wayfire.

## Keybindings
- SUPER grammar ported from kiro-hyprland in i3 vocabulary (`bindsym`): CTRL+ALT launchers +
  SUPER+F1..F12 + `kiro-keybindings` on SUPER+CTRL+S. Arrows = focus/move, h/j/k/l = resize,
  `workspace number 1..10`, scratchpad. Manual tiling (not master/dwindle/column).
- `etc/skel/.config/sway/keybindings.txt` mirrors `config.d/60-keybindings` — keep in lockstep; a
  duplicate-chord scan must pass. (`kiro-keybindings` / `/kiro-create-keybindings` still need
  **sway** in their WM-detection table — known gap, same one Hyprland/niri/wayfire hit.)

## Patterns / gotchas
- **swayfx vs sway is a one-line `depends` swap** — the config is identical; swayfx effect lines in
  `30-appearance` are no-ops on upstream sway. Decision is reversible at the package level.
- **`app_id` not `class`** in `for_window` rules — `class` only matches XWayland clients.
- **Wallpaper is set once** by swaybg in `40-autostart`; the native `output * bg` line is left out
  to avoid a double-set race.
- Config **not yet validated on a real sway/swayfx boot** — run `sway --validate` on a real session
  before the first ISO test (same caveat niri/wayfire carried). Confirm the swayfx `layer_effects`
  syntax and that swayfx tracks the live sway version (study §6 flagged the version-lag risk).

## Build / delivery
- Source-of-truth for the config; delivered as the `kiro-sway` package via
  `~/KIRO-PKG-BUILD-APPS/kiro-sway/build.sh` (public recipe → `~/EDU/nemesis_repo/`). After editing
  here: rebuild the package (recipe `build.sh`), then the ISO to test a fresh install.
- See [KIROTUX/CLAUDE.md](../../KIROTUX/CLAUDE.md) for the full KIROTUX delivery architecture.
