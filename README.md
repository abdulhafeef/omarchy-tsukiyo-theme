# Tsukiyo (月夜)

<img src="assets/tsukiyo-fastfetch-moon.png" width="96" alt="Lavender Tsukiyo crescent and cream star">

*Where moonlight meets minimalism.*

Tsukiyo is a cinematic dark theme for Omarchy. Midnight-navy surfaces frame soft lavender window borders, moonlight-blue icons, sakura pink, and warm cream. Five 4K wallpapers bring the palette into forest, samurai, city, lunar, and ocean scenes.

![Tsukiyo developer workspace with Foot, Fastfetch, and the palette open in Neovim](preview.png)

[Clean desktop](screenshots/desktop.png) · [Native app launcher](screenshots/launcher.png)

## Standard theme

- Native Omarchy palette for Hyprland, the Shell, Foot, Folio, and supported editors and utilities such as Neovim and btop
- Palette-driven recoloring for compatible app icon sets such as Papercraft
- Full-checkout Shell styles for the native app grid, menus, notifications, and session lock

The theme was developed against **Omarchy 4.6.0-1**, **Hyprland 0.57.2-12**, and the native Quickshell Shell. The Fastfetch profiles were tested with Fastfetch 2.72.0 and Foot 1.28.0. The base theme works with the desktop's standard settings. Personal compositor effects and Fastfetch are optional.

## Palette

| Role | Color |
| --- | --- |
| Deep night | `#080D19` |
| Dark background | `#0A101E` |
| Midnight navy | `#0D1425` |
| Twilight surface | `#253652` |
| Lavender accent | `#C5B5E8` |
| Moonlight blue | `#8DA5D4` |
| Sakura pink | `#E7ADDA` |
| Warm cream | `#F3D4AE` |
| Foreground | `#E3E6EE` |
| Selection | `#394465` |

## Wallpapers

All five wallpapers are 3840 × 2160 PNGs. Omarchy sorts their filenames, with The Forgotten Forest first for an initial selection. It may restore a remembered wallpaper on later theme switches.

| Order | Artwork |
| --- | --- |
| 01 | [The Forgotten Forest](backgrounds/01-the-forgotten-forest.png) |
| 02 | [The Silent Samurai](backgrounds/02-the-silent-samurai.png) |
| 03 | [Neo Midnight](backgrounds/03-neo-midnight.png) |
| 04 | [Lunar Arcana](backgrounds/04-lunar-arcana.png) |
| 05 | [Ocean of Dreams](backgrounds/05-ocean-of-dreams.png) |

## Local installation

From a full checkout at `~/omarchy-tsukiyo-theme`, register it and then select it from the Omarchy theme menu:

```sh
mkdir -p "$HOME/.config/omarchy/themes"
ln -sT -- "$HOME/omarchy-tsukiyo-theme" "$HOME/.config/omarchy/themes/tsukiyo"
omarchy theme switcher
```

If the link already points to your Tsukiyo checkout, go straight to the selector. If that name belongs to another theme, leave it in place. In the selector, choose **Tsukiyo**. The CLI equivalent is `omarchy theme set tsukiyo`. A theme switch or refresh can run Omarchy's system splash, login, and browser policy retints.

Omarchy can install the full Git checkout with `omarchy theme install https://github.com/abdulhafeef/omarchy-tsukiyo-theme.git`. That command applies the theme and replaces an existing installation of the same name, so use it only if you intend those changes. The current marketplace install-by-name allowlist carries the palette and wallpapers but omits the Shell section overrides and optional Fastfetch files. Use a full checkout for those extras. [Official theme registry](https://github.com/omacom/omarchy-theme-registry)

To roll back, choose your previous theme in the same selector. If Omarchy does not restore the exact artwork, use `omarchy theme bg set <saved-wallpaper-path>`. After switching away from Tsukiyo, you can remove the registration with `unlink "$HOME/.config/omarchy/themes/tsukiyo"` if you installed using the symlink above.

## Optional personal settings

The [customization guide](docs/optional-customization.md) covers 6 px corners, dark shadows, compositor blur, translucent Foot backgrounds, a lavender cursor, and Starship accents. These settings apply locally across themes. The optional standard and compact Fastfetch profiles show live system information and all 16 terminal colors while leaving your original Fastfetch configuration available. The standard theme uses Omarchy's secure native lock screen. The branded lock-screen prototype and source patch are separate experiments with secure-session testing still pending.

### Experimental lock-screen prototype

The [branded lock-screen preview](screenshots/experimental-lockscreen-prototype.png) was captured in a separate visual prototype. Installing Tsukiyo retains the native Omarchy lock screen and its authentication. The branded layout and its source patch are outside the theme package.

## Artwork and licensing

The five wallpapers were generated using ChatGPT image generation and curated by **abdulhafeef**. The [MIT license](LICENSE) covers configuration and documentation. The wallpapers are available under [CC BY 4.0](docs/artwork-license.md) to the extent abdulhafeef holds the necessary rights.

See the [release checklist](docs/release-checklist.md) for packaging and community submission.
