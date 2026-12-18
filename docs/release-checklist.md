# Tsukiyo release checklist

## Repository contents

- Root `README.md`, `colors.toml`, and the three native `shell.<section>.toml` overrides for full-checkout installs.
- The five approved PNGs directly under `backgrounds/`. Preserve their original bytes.
- Both optional Fastfetch profiles, the crescent PNG, and text fallbacks under `assets/`.
- The customization guide and this checklist under `docs/`. Keep personal settings, backups, and the experimental QML lock preview and patch outside this repository.
- The Neo Midnight showcase mockup at `preview.png` and MIT `LICENSE` are included. The separate wallpaper notice records the approved CC BY 4.0 terms and attribution. The approved AI-generated PNGs are larger than the registry's suggested pack size. Expect a size warning and keep the original files.

## Capture

Use the live desktop on Tsukiyo and clean sample windows. A single 16:9 monitor capture at 1920 × 1080 or higher is a good target. Review the PNG at full size and keep it below the registry caps. Keep live captures separate from the composed marketplace showcase.

```sh
mkdir -p "$HOME/omarchy-tsukiyo-theme/screenshots"
OMARCHY_SCREENSHOT_DIR="$HOME/omarchy-tsukiyo-theme/screenshots" omarchy capture screenshot fullscreen save
```

Rename the saved PNG after each capture. Keep the approved Neo Midnight mockup at the repository root as `preview.png`. Use a 16:9 monitor or capture a 16:9 area with `omarchy capture screenshot region save` if the desktop output has a different aspect ratio. Keep the screenshot's native proportions.

| File | Capture |
| --- | --- |
| `preview.png` | Neo Midnight marketplace showcase mockup |
| `screenshots/workspace.png` | Original developer workspace with Foot, Fastfetch, and Neovim |
| `screenshots/desktop.png` | Clean desktop with the native bar and dock |
| `screenshots/launcher.png` | Native application grid |
| `screenshots/experimental-lockscreen-prototype.png` | Separate non-authenticating branded prototype |

Use clean sample content for future revisions. Keep the experimental capture labeled wherever it is linked.

## Current registry requirements

The official registry asks for a public GitHub repository named `omarchy-<name>-theme`, with the theme at the root, a valid palette, a `backgrounds/` directory, and a 16:9 root `preview.png` at least 1000 pixels wide. Its validator rejects symlinks, images over 50 MB or 40 megapixels, and repositories over 400 MB. A README, recognizable license file, and `omarchy-theme` topic help avoid warnings. Add a descriptive topic such as `anime` if appropriate. Marketplace installs use a sparse file list. The Shell overrides and optional Fastfetch assets require a full checkout. [Official registry instructions](https://github.com/omacom/omarchy-theme-registry) · [Marketplace file list](https://github.com/omacom/omarchy-theme-registry/blob/master/packages/schema/src/constants.ts)

## Licensing

The root [MIT license](../LICENSE) covers configuration and documentation only. The [wallpaper notice](artwork-license.md) records ChatGPT image generation, attribution to abdulhafeef, and the scope of the CC BY 4.0 grant.

## After publication

- Verify the public Git URL install on a disposable Omarchy profile.
- Check that GitHub identifies the default branch license as MIT.
- After the registry refreshes, verify the license and Neo Midnight preview on the [existing listing](https://themes.omarchy.org/themes/tsukiyo).
