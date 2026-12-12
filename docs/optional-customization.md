# Optional Tsukiyo customization

## Desktop preferences

These settings are optional and affect every theme. The reference setup uses the Omarchy 6 px corner preset, 8 px dark shadows, blur size 3 with one pass, and animations disabled. Preserve the rest of your compositor settings. Existing Glassy bar and dock rules can also inherit the blur.

Use `omarchy hyprland corners rounded` if you want the 6 px preset. To restore your prior setting, run the same command with its recorded value. Before adding the remaining settings, back up your existing files:

```sh
backup=$(mktemp -d "$HOME/tsukiyo-desktop-backup.XXXXXXXX")
cp -p -- "$HOME/.config/hypr/hyprland.lua" "$HOME/.config/foot/foot.ini" "$backup/"
printf '%s\n' "$backup"
```

In `~/.config/hypr/hyprland.lua`, place the following block after the Omarchy toggle loader so it takes precedence over the effects disabled alongside animations. It does not change the animation setting.

```lua
hl.config({
  decoration = {
    shadow = {
      enabled = true,
      range = 8,
      render_power = 3,
      color = "rgba(00000030)",
    },
    blur = {
      enabled = true,
      size = 3,
      passes = 1,
      xray = false,
      popups = false,
    },
  },
})
```

From the desktop, run `hyprctl reload config-only` and check `hyprctl configerrors`. Use `hyprctl getoption decoration:shadow:range`, `hyprctl getoption decoration:blur:size`, `hyprctl getoption decoration:blur:passes`, and `hyprctl getoption animations:enabled` to verify the effective settings. Remove the block and reload to roll back. GPU blur performance depends on the display and renderer.

## Foot and Starship

For a one-window opacity trial, use `foot --override=colors-dark.alpha=0.97` and close that window to undo it. For persistent settings, put the following values in the existing `[colors-dark]` section of `~/.config/foot/foot.ini` after the theme include. Create the section if absent. Keep existing entries and avoid duplicate keys.

```ini
[colors-dark]
cursor=0d1425 c5b5e8
alpha=0.97
```

Run `foot --check-config` and open a new Foot window. Remove only the settings you added, or restore the prior file if it has no later edits.

For the optional Starship prompt accents, keep your existing format and error/status markers. In the corresponding existing tables of `~/.config/starship.toml`, use lavender for the success symbol and moonlight blue for the repository root and branch. The reference values are `"[❯](bold #C5B5E8)"`, `"bold #8DA5D4"` and `"italic #8DA5D4"`, respectively. Back up Starship before editing and restore the original entries to roll back.

## Fastfetch crescent

The standard profile uses a smooth lavender crescent PNG with a cream star, wider system and hardware sections, and the terminal's 16 live color swatches. It uses Fastfetch's Sixel output, which Foot 1.28 supports by default. Use it in an interactive wide terminal.

```sh
fastfetch -c "$HOME/omarchy-tsukiyo-theme/assets/tsukiyo-fastfetch-standard.jsonc" --pipe false
```

The compact profile uses a six-line text crescent, concise live system information, and the same swatches.

```sh
fastfetch -c "$HOME/omarchy-tsukiyo-theme/assets/tsukiyo-fastfetch.jsonc" --pipe false
```

For a very narrow split, append `--logo none` to the compact command. For a wide terminal without Sixel, append the following to the standard command:

```sh
--logo-type file --logo "$HOME/omarchy-tsukiyo-theme/assets/tsukiyo-fastfetch.txt" --logo-color-1 '#C5B5E8' --logo-color-2 '#F3D4AE'
```

Bare `fastfetch` still uses the original Omarchy configuration. The profiles resolve their logo paths under `~/omarchy-tsukiyo-theme`. If the checkout lives elsewhere, pass its logo's full path with `--logo`.

## Startup artwork and other limits

The native boot splash, boot disk-unlock prompt and greeter use packaged artwork tinted by the splash palette. The installed theme code exposes no supported artwork override for those surfaces. A lavender crescent and small cream star on deep navy would match the Fastfetch artwork if a future release exposes an artwork slot. Packaging or installing replacement system artwork is outside this proposal.

The session lock is a separate native Shell view. It takes the current wallpaper and the `[lock]` tokens. The workspace widget uses built-in active glyph and opacity rules. Papercraft provides Folio's application icon, while its in-window folder icons have no independent Tsukiyo palette role verified on this installation.

## Notification and lock checks

Normal and critical cards share one outline. Compare their native presentation with `notify-send -u normal 'Tsukiyo test' 'Normal notification'` and `notify-send -u critical 'Tsukiyo test' 'Critical notification'`.

Backdrop blur and contrast are fixed in the installed lock view. The password panel follows compositor rounding. If the horizontal line recurs, record the wallpaper, output, line position and whether it appears before any input. Compare against the same wallpaper on the unlocked desktop. The authentication failure remains a separate issue.

## Live screenshot checklist

After an authorized refresh, use clean windows and sample content. Save genuine captures under `screenshots/`. Check The Forgotten Forest clean desktop first, then capture each of the five wallpapers, the top bar and workspace indicators, launcher search with keyboard selection, Folio in a sample directory, Foot with Fastfetch, btop, and tiled windows showing active and inactive borders. Send a harmless local test notification to review text and countdown. Test the lock screen manually after saving work, and capture it only if the session permits a privacy-safe screenshot without weakening the lock. Review wake and startup separately. Never include credentials, private paths, or personal notifications.
