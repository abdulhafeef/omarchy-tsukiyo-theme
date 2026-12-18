<p align="center"><img src="assets/tsukiyo-fastfetch-moon.png" width="56" alt=""></p>
<h1 align="center">Tsukiyo (月夜)</h1>
<p align="center"><em>Where moonlight meets minimalism.</em></p>

<p align="center">
  <a href="https://themes.omarchy.org/themes/tsukiyo">Omarchy Marketplace</a> ·
  <a href="#installation">Install</a> ·
  <a href="#desktop-screenshots">Desktop</a> ·
  <a href="#wallpapers">Wallpapers</a>
</p>

![A boy watches a train cross the city beneath the Tsukiyo terminal, launcher and editor](preview.png)

<p align="center"><strong>Neo Midnight</strong> · Marketplace showcase mockup</p>

Tsukiyo is a dark theme for Omarchy. Lavender outlines mark the active window against midnight blue, while soft white text and warm cream highlights carry through to the terminal.

## Installation

The Git install includes the Shell styles and optional Fastfetch profiles. Back up any local changes first. Omarchy replaces an existing `tsukiyo` installation, applies the theme immediately and may retint the splash, login screen and browser.

```bash
omarchy theme install https://github.com/abdulhafeef/omarchy-tsukiyo-theme.git
```

The [marketplace install by name](https://github.com/omacom/omarchy-theme-registry) uses a smaller file set. For the city scene shown above, choose **Neo Midnight** after installation. **The Forgotten Forest** comes first in the wallpaper rotation.

<details>
<summary>Use an existing checkout or switch back</summary>

If you keep a checkout at `~/omarchy-tsukiyo-theme`, you can link it instead of installing a second copy. Use this only when the destination is free.

```bash
mkdir -p "$HOME/.config/omarchy/themes"
ln -sT -- "$HOME/omarchy-tsukiyo-theme" "$HOME/.config/omarchy/themes/tsukiyo"
omarchy theme switcher
```

Choose **Tsukiyo** in the selector. If the link already exists, run only `omarchy theme switcher`.

To switch back, select your previous theme. You can restore a specific image with `omarchy theme bg set "/path/to/wallpaper.png"`. After switching away, remove the link you created with `unlink "$HOME/.config/omarchy/themes/tsukiyo"`.

</details>

## Features

- **Window focus** · Lavender active borders and muted blue inactive borders in Hyprland.
- **Native Shell** · Matching menus, app grid, notifications and session lock in the full checkout.
- **Apps and icons** · A shared palette for Foot, Folio, Neovim and btop, with pastel tints for compatible icon sets such as Papercraft.
- **Five 4K wallpapers** · From a lantern-lit bamboo grove to a whale above the clouds.

## Palette

![Deep night #080D19, dark background #0A101E, midnight navy #0D1425, twilight surface #253652, selection #394465, lavender #C5B5E8, moonlight blue #8DA5D4, sakura pink #E7ADDA, warm cream #F3D4AE, and foreground #E3E6EE](assets/tsukiyo-palette.svg)

See [colors.toml](colors.toml) for the full palette, including bright terminal colors, icon tones and window borders.

## Desktop screenshots

![Foot with the crescent Fastfetch profile beside colors.toml in Neovim](screenshots/workspace.png)

| The Silent Samurai · Bar and dock | The Forgotten Forest · App launcher |
| :---: | :---: |
| ![Clean desktop with the native bar above a bamboo grove and the Papercraft dock below](screenshots/desktop.png) | ![Native launcher with a lavender border and Papercraft icons](screenshots/launcher.png) |

## Wallpapers

Open any scene for the original **3840 × 2160 PNG**.

<table>
  <tr>
    <td colspan="2" align="center">
      <a href="backgrounds/03-neo-midnight.png"><img src="backgrounds/03-neo-midnight.png" width="100%" alt="A rooftop view of the city and its elevated railway"></a><br>
      <strong>Neo Midnight</strong>
    </td>
  </tr>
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
      <a href="backgrounds/04-lunar-arcana.png"><img src="backgrounds/04-lunar-arcana.png" alt="Lunar Arcana" width="100%"></a><br>
      <strong>Lunar Arcana</strong>
    </td>
    <td align="center" width="50%">
      <a href="backgrounds/05-ocean-of-dreams.png"><img src="backgrounds/05-ocean-of-dreams.png" alt="Ocean of Dreams" width="100%"></a><br>
      <strong>Ocean of Dreams</strong>
    </td>
  </tr>
</table>

## Optional customization

The [customization guide](docs/optional-customization.md) covers rounding, shadows, blur, Foot opacity, the lavender cursor and Starship accents, including how to undo each change. These are personal desktop settings.

<details>
<summary>Try the crescent Fastfetch profiles</summary>

The commands below use the Git install location. Both profiles show live system information and the terminal’s 16 colors. Running `fastfetch` on its own still uses your usual profile.

**Standard** uses a crescent and star in wide Sixel terminals such as Foot.

```bash
assets="$HOME/.config/omarchy/themes/tsukiyo/assets"
fastfetch -c "$assets/tsukiyo-fastfetch-standard.jsonc" --logo "$assets/tsukiyo-fastfetch-moon.png" --pipe false
```

**Compact** uses a text crescent for smaller tiles.

```bash
assets="$HOME/.config/omarchy/themes/tsukiyo/assets"
fastfetch -c "$assets/tsukiyo-fastfetch.jsonc" --logo "$assets/tsukiyo-fastfetch-compact.txt" --pipe false
```

For narrow splits, replace the logo argument with `--logo none`. The [Fastfetch guide](docs/optional-customization.md#fastfetch-crescent) includes a wide text fallback and standalone checkout paths.

</details>

<details>
<summary>Experimental lock-screen prototype</summary>

Tsukiyo uses Omarchy’s native session lock. This separate branded mockup has no authentication and is excluded from the standard theme.

![Experimental prototype with a crescent and a non-interactive password panel](screenshots/experimental-lockscreen-prototype.png)

</details>

Developed for Omarchy 4.6.0-1, Hyprland 0.57.2-12 and the native Quickshell Shell. Both profiles were tested with Fastfetch 2.72.0 and Foot 1.28.0.

## Credits and licensing

**Tsukiyo** by **abdulhafeef**. The [MIT license](LICENSE) covers only the theme configuration and documentation.

**Wallpapers** by **abdulhafeef**, generated with ChatGPT and curated for Tsukiyo. The five originals in [backgrounds/](backgrounds/) are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) to the extent abdulhafeef holds the necessary rights. MIT does not cover them.

See the [artwork notice](docs/artwork-license.md) for attribution and reuse terms. The wallpaper license excludes the crescent logo, screenshots and showcase mockup as a whole.
