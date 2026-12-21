# Changelog

All notable changes to **kiro-sway** are documented here.
Format: one dated entry per day (`YYYY.MM.DD`), newest first.

## 2026.12.21

### What Changed
- **Super+Ctrl+Space opens the Variety wallpaper selector**, the same key as on ohmychadwm, every X11 TWM
  and the full desktops (Erik: "should be on all wayland"). Alt+W no longer opens it: Super+Ctrl+Space is the
  only selector key now. Ctrl+Alt+W (fastfetch-tweak-tool) is unchanged.
- Super+Ctrl+Space was `focus mode_toggle`; that key is gone, not moved (Erik).

### Files Modified
- `etc/skel/.config/sway/config.d/60-keybindings`
- `etc/skel/.config/sway/keybindings.txt`

## 2026.12.20

### What Changed
- **Super+Ctrl+Shift+G opens the Gaming Tweak Tool.** The key runs `gaming-tweak-tool`; when the paid Premium is installed the same command opens Premium. It sits next to Super+Ctrl+S (kiro-keybindings) and is listed in the keybindings cheatsheet.

### Technical Details
- Added in the same syntax as the existing `kiro-keybindings` (Super+Ctrl+S) binding, directly after it; no existing Super+Ctrl+Shift+G binding was present. Cheatsheet line: `super + ctrl + shift + g  gaming-tweak-tool (Steam, GameMode, game tweaks)`.

### Files Modified
- `etc/skel/.config/sway/config.d/60-keybindings`, `etc/skel/.config/sway/keybindings.txt`

## 2026.12.06

### What Changed
- **Brightness keys only change the screen.** `brightnessctl` now runs with `-c backlight`. Without it, it takes the first device it finds, and on a PC without a screen backlight that is a keyboard LED (picard: the caps-lock light). Found by the new `bright:` check of the desktop test (2026-12-06, picard, en_US).

### Technical Details
- The two `bindsym --locked XF86MonBrightness*` lines.

### Files Modified
- `etc/skel/.config/sway/config.d/60-keybindings`

## 2026.12.05

### What Changed
- **The keyboard layout picked in the installer is used.** Before, the edition always started on US + Belgian (`us,be`), so a user who picked e.g. Belgian or German in Calamares typed US until Alt+Shift. On Belgian AZERTY, Super+1..9 (and with Ctrl/Shift) now switch workspaces (scroll binds the same way; Super+2 did nothing there on picard).
- **App menu: leftwm's** (Erik, same as labwc/mango/river/scroll): Super+D, Super+Space and Super+F11/F12 open rofi with leftwm's `launcher2.rasi` look, and the bar gets an app-menu icon at top left that opens the same menu.
- **pavucontrol tiles** (Erik): its floating rule is gone.
- **Super+Shift+R (reload) no longer stacks a second bar.** Each reload started one more waybar on top of the old one (seen on picard).
- **Super+Ctrl+L opens the lock-screen wallpaper picker (archlinux-betterlockscreen), as on every X11 edition; it
  no longer locks** (Erik: the same key on all systems, never a lock). Locking: archlinux-logout (Lock) or idle
  (hypridle). keybindings.txt says "Lock-screen wallpaper (archlinux-betterlockscreen)".
- **The app menu highlights the selected entry** (Erik: amber). leftwm's launcher2 theme colours it with `@sa`,
  which colors.rasi did not define: rofi warned on every start and drew no highlight.

### Technical Details
- `kiro-sway-session` replaces the untouched shipped `xkb_layout "us,be"` line in `~/.config/sway/config.d/10-input` with `XKBLAYOUT` (+ `xkb_variant`) from `/etc/vconsole.conf`. A changed line is kept; no stamp; no-op on the live ISO.
- Every digit binding in `config.d/60-keybindings` is a `bindcode` (keycode 10..18 = 1..9, 19 = 0): the physical key, on any layout. `bindsym --to-code` was tried first and failed on picard: it only looks at the unshifted level of the first layout, and on `be` that is `é`.
- A config from before this change gets its digit lines converted to `bindcode` by the session, so an existing user switched to `be` keeps working workspace keys.
- The waybar line in `config.d/40-autostart` is `exec_always sh -c 'pkill -x -u "$(id -u)" waybar; exec … waybar …'`: the old bar closes before the new one starts. Three reloads on picard: 1 waybar. Users with the old file keep it until they restore the defaults.
- `swaybg_command -` in `config.d/20-output`: on reload the compositor also started a bare `swaybg` of its own; the wallpaper stays with the `swaybg` from `40-autostart`. Three reloads on picard: 1 swaybg, 1 waybar, wallpaper intact.
- The super+ctrl+L line runs archlinux-betterlockscreen instead of loginctl lock-session; the comment about the
  hypridle lock path is replaced. Existing users keep their seeded config until skell.
- colors.rasi: `sa: #ffb30033` (the existing `bga` amber). Checked on picard (labwc): amber block on the selected entry.

### Files Modified
- `usr/bin/kiro-sway-session`, `etc/skel/.config/sway/config.d/60-keybindings`, `etc/skel/.config/sway/config`, `etc/skel/.config/sway/config.d/50-window-rules`, `etc/skel/.config/sway/rofi/` (new: `launcher2.rasi`, `colors.rasi` from kiro-leftwm), `etc/skel/.config/waybar/config-sway.jsonc`, `etc/skel/.config/sway/config.d/40-autostart`, `etc/skel/.config/sway/config.d/20-output`
- `etc/skel/.config/sway/config.d/60-keybindings`, `etc/skel/.config/sway/keybindings.txt`
- `etc/skel/.config/sway/rofi/colors.rasi`

## 2026.12.03

### What Changed
- **The new ohmychadwm keys** (MASTER_TODO P2 "Wayland keybindings", twin first): 11 new binds, only where free, never overwriting: super+K cheatsheet, super+shift+F/B/N/M files, browser, editor, spotify; super+ctrl+A volume control; super+ctrl+shift+A AI agent (`claude` in alacritty); super+ctrl+L lock; alt+volume keys 1%; XF86AudioMicMute. `keybindings.txt` updated. Tested on picard with real key presses (a uinput keyboard, so through the compositor's own `us,be` keymap) as a second user: all 11 pass.
- New testing twin `kiro-sway-nemesis` (opt-in, not on any ISO), cloned with full history from
  production `4ed52c5`. First change: a user without the edition's config (made before it was installed, or a
  deleted folder) gets it at login; before, sway then runs on /etc/sway/config, without Kiro's config.

### Technical Details
- Keys: one block at the end of `config.d/60-keybindings`, `bindsym` with the edition variables (`$keybindings`, `$files`, `$editor`, `$term`); volume keys `--locked` like the existing ones. Lock = `loginctl lock-session`, so hypridle runs its lock_cmd (hyprlock); mic and volume through `wpctl`, like the existing audio keys.
- its own session entry "Kiro Sway" (`usr/share/wayland-sessions/kiro-sway.desktop` → `usr/bin/kiro-sway-session`)
  seeds `.config/sway .config/waybar/config-sway.jsonc` with `kiro-seed-config`, exports `DESKTOP_SESSION=sway` and execs sway; the upstream entry
  is hidden (`kiro-sway-hide-upstream-session` + pacman hook; the recipe's `.install` hides on install, un-hides on removal).

### Files Modified
- `etc/skel/.config/sway/config.d/60-keybindings`, `etc/skel/.config/sway/keybindings.txt`
- `usr/bin/kiro-sway-session`
- `usr/bin/kiro-sway-hide-upstream-session`
- `usr/share/wayland-sessions/kiro-sway.desktop`
- `usr/share/libalpm/hooks/kiro-sway-hide-upstream-session.hook`
- `CLAUDE.md`, `README.md`, `CHANGELOG.md`

## 2026.11.01

### The waybar clock follows the system language

**What Changed.** The clock in the bar showed English day and month names ("Sun 01 Nov") on every system, whatever language was chosen. It now uses the system's date format, so a French system shows "dim. 01 nov.". Found in the KiroTux language test on a French and a Japanese install.

**Technical Details.** waybar formats the clock with C++ `std::format`, which ignores the locale for `%a`/`%b` unless the format carries the `L` flag: `{:%a %d %b  %H:%M}` → `{:L%a %d %b  %H:%M}`. waybar takes the language from `LC_TIME`, which Calamares writes from the region chosen at install. Tested live on a wayfire install: `L` + `LC_TIME=fr_FR.UTF-8` gave "dim. 01 nov.", either one alone stayed English. Only `/etc/skel` changes, so existing users keep their own `~/.config/waybar` (run `skell` or add the `L` by hand).

**Files Modified.** `etc/skel/.config/waybar/config-sway.jsonc`, `CHANGELOG.md`

## 2026.10.23

### What Changed

- **Variety + recolour works on every wallpaper, with the right colours.** Same two fixes as kiro-wayfire 26.10-12:
  - The theme now uses **pywal16** (`python-pywal16`), the maintained fork of pywal. The old pywal 3.3 (archived
    upstream) gave up on flat wallpapers with few colours and then nothing was recoloured (about 1 in 25 Variety
    wallpapers). `set-theme.sh` is unchanged.
  - Alt+Shift+N, Alt+Shift+P, Alt+Shift+T and Alt+Shift+F wait 3 seconds instead of 1 before asking Variety for the
    new wallpaper: after 1 second Variety could still report the previous one, so the colours lagged one wallpaper
    behind. New installs only; existing users can change `sleep 1` to `sleep 3` in their `~/.config/sway/config.d/60-keybindings`.

### Technical Details

- pywal 3.3's imagemagick backend needs 16 distinct colours and exits 1 when it can't find them; `set-theme.sh` runs
  under `set -e`, so it stopped before waybar and the borders. The package dependency (KIRO-PKG-BUILD-APPS
  PKGBUILD) moves to `python-pywal16`, built from its AUR recipe into nemesis_repo. It `provides`/`conflicts`
  `python-pywal`, so an update replaces the old package. Both fixes were tested on wayfire on bare metal.

### Files Modified

- `etc/skel/.config/sway/config.d/60-keybindings`

## 2026.10.10

### What Changed
- Source repo moved from `~/KIROTUX/kiro-sway` to `~/KIRO/kiro-sway` and its recipe to `~/KIRO-PKG-BUILD-APPS/kiro-sway`: ATT installs it from nemesis_repo, so it is a Kiro package, not KiroTux-only. Paths and links in the docs follow. The package itself is unchanged.

### Files Modified
- `CLAUDE.md`, `CHANGELOG.md`

## 2026.09.05

### What Changed
- **Print now leaves a file behind.** The screenshot binds ran `grim … | wl-copy`, which put the
  image on the clipboard and nowhere else — no file, no notification, so the key looked dead next to
  chadwm's scrot bind that writes into `~/Pictures`. Both binds now call the shared
  `kiro-screenshot region` / `kiro-screenshot screen`, which saves a timestamped PNG in
  `~/Pictures/Screenshots`, still copies to the clipboard, and notifies with a thumbnail.

### Technical Details
- The helper is `/usr/bin/kiro-screenshot`, shipped by `kiro-wayland-dotfiles` — already a dependency
  of this package. The same clipboard-only line had been copy-pasted into twelve editions, so it now
  lives in exactly one place instead of being fixed twelve times.
- `sway/config.d/60-keybindings`: `bindsym Print exec kiro-screenshot region`.
- **Build `kiro-wayland-dotfiles` first**: it provides the binary this edition's binds call.

### Files Modified
- `etc/skel/.config/sway/config.d/60-keybindings`
- `etc/skel/.config/sway/keybindings.txt`

## 2026.07.07

### Keyboard: US default + Alt+Shift layout toggle

**What Changed**
- Flipped the layout order `be,us` → **`us,be`**: US QWERTY is now the default at login, Belgian AZERTY the secondary layout.
- Added **`grp:alt_shift_toggle`** to the xkb options (now `grp:alt_shift_toggle,compose:caps`) so **Alt+Shift** switches `us`↔`be`. Before, the second layout was loaded but had no switch key — unreachable.

**Technical Details**
- `grp:alt_shift_toggle` matches the CachyOS Calamares reference (`keyboard/Config.cpp` defaults the group switcher to it when a second layout exists). `compose:caps` (Caps = Compose) unchanged. `xkb_layout` / `xkb_options` in `config.d/10-input`.

**Files Modified**
- `etc/skel/.config/sway/config.d/10-input`

## 2026.07.02

### What Changed
- **Moved `/etc/dconf/profile/user` + `/etc/dconf/db/local.d/00-kiro.conf` to
  `kiro-wayland-dotfiles`.** All 9 Kiro Wayland editions had shipped identical copies of these
  files, which conflicted in pacman whenever two editions were installed on the same machine.
  Settings unchanged — now owned once in the shared package (already a dependency here).

### Files Modified
- `etc/dconf/` (removed, moved to `kiro-wayland-dotfiles`)

## 2026.07.01

### What Changed
- **Added Variety wallpaper-rotator autostart + keybinds.** `variety` (configured by
  `kiro-variety-config`) now autostarts alongside the existing static `swaybg` wallpaper. Ported
  the ohmychadwm `keybindings.txt` scheme (Mod1+N/P/T/F/arrows/Up/Down/W): next/previous/trash/
  favorite/pause/resume/selector, plus Mod1+Shift+N/P/T/F/U combos that also trigger this
  edition's `set-theme.sh` pywal recolor (waybar/mako/`config.d/35-colors`). `variety` +
  `kiro-variety-config` added to `depends=()`.

### Technical Details
- sway's `exec` treats a bare `;` as its own command separator, so the recolor combos are wrapped
  in `exec sh -c '...; ...'` (matching how other multi-step sway commands in this file avoid the
  ambiguity), rather than chaining bare `exec cmd1; exec cmd2` as an early draft did.
- Verified no existing `Mod1+`(alt) binds collided with the new letters/arrows before adding (only
  `Ctrl+Mod1` combos existed on those keys).

### Files Modified
- [etc/skel/.config/sway/config.d/60-keybindings](etc/skel/.config/sway/config.d/60-keybindings)
- [etc/skel/.config/sway/config.d/40-autostart](etc/skel/.config/sway/config.d/40-autostart)
- [etc/skel/.config/sway/keybindings.txt](etc/skel/.config/sway/keybindings.txt)
- [../KIROTUX-PKG-BUILD/kiro-sway/PKGBUILD](../KIROTUX-PKG-BUILD/kiro-sway/PKGBUILD)

## 2026.06.30

### What Changed
- **Moved shared dotfiles into the new `kiro-wayland-dotfiles` base** — mako, hyprlock/hypridle,
  and the waybar `colors.css`/`style.css` now come from that package (resolves the cross-edition
  file conflict, e.g. kiro-hyprland ↔ kiro-river both owning `~/.config/mako/config`). This edition
  now ships only its `waybar/config-<wm>.jsonc` and launches `waybar -c` against it.
- **Initial config package** for the Kiro sway edition — the rock-solid i3-style tiler of the
  KIROTUX Wayland line. Ships the same waybar + mako + swaybg shell as kiro-hyprland, so the look
  and feel match the Hyprland edition; the SUPER keybind grammar is ported onto sway's i3 vocabulary.
- **Fixed waybar appearing ~25s late at login** — `config.d/40-autostart` now launches
  `env GTK_A11Y=none waybar`, skipping the at-spi accessibility bus that stalled the GTK bar before
  it painted (same fix applied across the Wayland line; first found on kiro-river).
- **swayfx as the shipped compositor** — the eye-candy sway fork (blur, rounded corners, shadows,
  dim-inactive) so the edition stays visually in step with hyprland/wayfire. Config-compatible with
  upstream sway; plain `sway` is a one-line `depends` swap.
- **Native waybar workspaces** — sway's `sway/workspaces`/`sway/mode`/`sway/window` modules work
  natively (the gap wayfire had to paper over with `wlr/taskbar`).
- **pywal theming** — one wallpaper drives every colour: `set-theme.sh` runs pywal at login and
  fans the palette out to waybar, mako, and sway's window borders, then live-reloads each.

### Technical Details
- `etc/skel/.config/sway/config` is a thin entrypoint (variables + `include config.d/*`); the real
  config is the modular `config.d/*` split modelled on the EndeavourOS Sway layout: `10-input`,
  `20-output`, `30-appearance` (swayfx effects — ignored by plain sway), `35-colors`
  (pywal-regenerated), `40-autostart`, `50-window-rules`, `60-keybindings`.
- Keybinds in i3 grammar (`bindsym`): app launchers (CTRL+ALT + SUPER+F1..F12), arrows for
  focus/move, h/j/k/l for resize, `workspace number 1..10`, scratchpad, `autotiling` for automatic
  split direction. `kiro-keybindings` on SUPER+CTRL+S.
- **Shell ported from kiro-hyprland** — `waybar/config.jsonc` keeps the same layout with native
  sway modules; `mako/config` + `style.css` carry Tokyo Night defaults, overwritten at login by pywal.
- **Lock pipeline** = hyprlock + hypridle, reusing kiro-hyprland's `hyprlock.conf` + the
  betterlockscreen blur cache (matches kiro-wayfire for cross-edition consistency).
- `set-theme.sh` (pywal) — regenerates `waybar/colors.css`, rewrites the mako colour lines and the
  sway `config.d/35-colors` block, then SIGUSR2-reloads waybar + `makoctl reload` + `swaymsg reload`.
- Everything from `extra` + chaotic-aur (`swayfx`) — **nothing built into `nemesis_repo`**.

### Files
- `etc/skel/.config/sway/config` + `config.d/{10-input,20-output,30-appearance,35-colors,40-autostart,50-window-rules,60-keybindings}`
- `etc/skel/.config/sway/{keybindings.txt,bg/kiro.jpg,scripts/set-theme.sh,scripts/import-gsettings.sh}`
- `etc/skel/.config/waybar/{config.jsonc,style.css,colors.css}`
- `etc/skel/.config/mako/config`
- `etc/skel/.config/hypr/{hyprlock.conf,hypridle.conf}`
- `README.md`, `CLAUDE.md`, `up.sh`, `setup.sh`, `.gitignore`, `kiro.jpg`

### Not yet verified
- The sway config is **not validated on a real sway/swayfx boot** (not installed on the build box) —
  run `sway --validate` on a real session before/at first ISO test, same caveat niri/wayfire carried.
  In particular confirm the swayfx `layer_effects` syntax and that swayfx tracks the live sway version.
- `kiro-keybindings` / `/kiro-create-keybindings` still need **sway** added to their WM-detection
  table (known gap, same one Hyprland/niri/wayfire hit).
