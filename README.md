<h1 align="center">Tsukiyo (月夜)</h1>

<p align="center"><em>Where moonlight meets minimalism.</em></p>

<p align="center">A cinematic dark theme for Omarchy, with midnight-navy surfaces, lavender accents, and five painterly nightscapes.</p>

![Tsukiyo developer workspace with Foot, Fastfetch, and the palette open in Neovim](preview.png)

**Install Tsukiyo on Omarchy**

```bash
omarchy theme install https://github.com/abdulhafeef/omarchy-tsukiyo-theme.git
```

## Desktop showcase

![Tsukiyo desktop with a moonlit forest, native bar, and Papercraft dock](screenshots/desktop.png)

*The clean desktop pairs painterly scenery with a quiet bar and pastel dock icons.*

![Omarchy's native application launcher styled with Tsukiyo and the Papercraft icon set](screenshots/launcher.png)

*The native app grid uses a navy surface, a lavender outline, and palette-tinted Papercraft icons.*

## Features

- **Midnight-navy surfaces and lavender borders** across the native Shell and Hyprland desktop.
- **Moonlight-blue and pastel icons** through palette-driven recoloring of compatible icon sets such as Papercraft.
- **Native Omarchy integration** for Foot, Folio, Neovim, btop, and other supported apps. A full checkout also includes Shell styles for menus, the launcher, notifications, and the native session lock.
- **Five cinematic 4K wallpapers** with a shared palette of moonlit blues, lavender, and warm highlights.
- **Optional extras** include two Fastfetch profiles and a guide to personal desktop settings.

## Color palette

![Deep night #080D19, dark background #0A101E, midnight navy #0D1425, twilight surface #253652, selection #394465, lavender #C5B5E8, moonlight blue #8DA5D4, sakura pink #E7ADDA, warm cream #F3D4AE, and foreground #E3E6EE](assets/tsukiyo-palette.svg)

## Wallpaper collection

Each preview opens the original **3840 × 2160** PNG. The Forgotten Forest is first in the default wallpaper order.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="backgrounds/01-the-forgotten-forest.png"><img src="backgrounds/01-the-forgotten-forest.png" alt="The Forgotten Forest" width="100%"></a><br>
      <strong>The Forgotten Forest</strong>
    </td>
    <td align="center" width="50%">
      <a href="backgrounds/02-the-silent-samurai.png"><img src="backgrounds/02-the-silent-samurai.png" alt="The Silent Samurai" width="100%"></a><br>
      <strong>The Silent Samurai</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="backgrounds/03-neo-midnight.png"><img src="backgrounds/03-neo-midnight.png" alt="Neo Midnight" width="100%"></a><br>
      <strong>Neo Midnight</strong>
    </td>
    <td align="center" width="50%">
      <a href="backgrounds/04-lunar-arcana.png"><img src="backgrounds/04-lunar-arcana.png" alt="Lunar Arcana" width="100%"></a><br>
      <strong>Lunar Arcana</strong>
    </td>
  </tr>
</table>

<p align="center">
  <a href="backgrounds/05-ocean-of-dreams.png"><img src="backgrounds/05-ocean-of-dreams.png" alt="Ocean of Dreams" width="50%"></a><br>
  <strong>Ocean of Dreams</strong>
</p>

## Installation

```bash
omarchy theme install https://github.com/abdulhafeef/omarchy-tsukiyo-theme.git
```

This installs the full checkout and applies Tsukiyo. Omarchy replaces an existing theme with the same name and may run its usual splash, login, and browser policy retints. The marketplace's install-by-name flow uses a smaller file list. Use the Git URL or a local full checkout for Tsukiyo's Shell overrides and Fastfetch assets. [Omarchy Theme Registry](https://github.com/omacom/omarchy-theme-registry)

If you already have a full checkout at `~/omarchy-tsukiyo-theme`, you can register it locally:

```bash
mkdir -p "$HOME/.config/omarchy/themes"
ln -sT -- "$HOME/omarchy-tsukiyo-theme" "$HOME/.config/omarchy/themes/tsukiyo"
omarchy theme switcher
```

Choose **Tsukiyo** in the selector. If the link already points to your checkout, open the selector directly. To roll back, select your previous theme. If needed, restore its exact image with `omarchy theme bg set <saved-wallpaper-path>`. After switching away, remove a symlink registration with `unlink "$HOME/.config/omarchy/themes/tsukiyo"`.

## Custom Fastfetch

<img src="assets/tsukiyo-fastfetch-moon.png" width="96" alt="Tsukiyo Fastfetch crescent and cream star">

Both optional profiles show live system information and the active terminal's 16 colors. Bare `fastfetch` still opens your original profile. These commands assume a checkout at `~/omarchy-tsukiyo-theme`. For another location, update the config path and pass `--logo` with the matching image from its `assets/` directory: `tsukiyo-fastfetch-moon.png` for Standard or `tsukiyo-fastfetch-compact.txt` for Compact.

**Standard** · wide terminals with Sixel support, such as Foot

```bash
fastfetch -c "$HOME/omarchy-tsukiyo-theme/assets/tsukiyo-fastfetch-standard.jsonc" --pipe false
```

**Compact** · smaller tiled terminals, with a text crescent and fewer system fields

```bash
fastfetch -c "$HOME/omarchy-tsukiyo-theme/assets/tsukiyo-fastfetch.jsonc" --pipe false
```

Append `--logo none` in very narrow splits. The [customization guide](docs/optional-customization.md#fastfetch-crescent) also has a wide text fallback.

## Experimental branded lock screen

> **Experimental lock-screen prototype. This branded preview is not included in the standard Tsukiyo theme and is not an authenticated production lock screen.**

![Experimental Tsukiyo lock-screen prototype with a crescent, tagline, and non-interactive password panel](screenshots/experimental-lockscreen-prototype.png)

## Compatibility and optional customization

Tsukiyo was developed for **Omarchy 4.6.0-1**, **Hyprland 0.57.2-12**, and the native Quickshell Shell. Both Fastfetch profiles were tested with **Fastfetch 2.72.0** and **Foot 1.28.0**.

The standard theme retains Omarchy's native session lock and uses your desktop's existing settings. Rounding, shadows, compositor blur, Foot opacity, the lavender cursor, and Starship accents are personal preferences. The [optional customization guide](docs/optional-customization.md) covers setup and rollback.

## Credits and licensing

Tsukiyo by **abdulhafeef**. The five wallpapers were generated using ChatGPT image generation and curated for the theme.

- Theme configuration and documentation use the [MIT license](LICENSE).
- The five wallpapers use [CC BY 4.0](docs/artwork-license.md) to the extent abdulhafeef holds the necessary rights.
