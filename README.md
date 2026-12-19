# Omarchy XP Horizon — base theme

**A familiar feeling. A fresh horizon.**

![XP Horizon desktop with separately installed optional Start menu and bar add-ons](preview.png)

A coastal Omarchy colour theme with an original Horizon wallpaper. This repository is the **base theme only**: it contains `colors.toml`, `icons.theme`, `backgrounds/horizon-coast.webp` and `preview.png`. It does **not** install the XP Start menu, Quick Launch, Show Desktop, Task Buttons, 4 px window borders/6 px corners, screensaver branding or startup sound.

Install the base theme with Omarchy's **Install → Style → Theme** menu and paste:

```text
https://github.com/rogunlimited-hub/omarchy-xp-horizon-theme
```

Equivalent command: `omarchy theme install https://github.com/rogunlimited-hub/omarchy-xp-horizon-theme.git`. This is the same standard one-URL installation flow as other community themes. Do not use the combined-package ZIP as a theme repository: its theme files are nested in `theme/`.

The preview is a real 1920×1080 desktop screenshot with a terminal, an editor displaying a theme-palette excerpt, the open Horizon Start menu and the full bottom bar. It shows the **optional, separately installed add-ons**, not what the base theme alone installs. The base theme will not move your bar. Yaru-blue is a separately installed system icon theme, referenced but not bundled.

## Optional desktop add-ons

The **[latest combined package](https://github.com/rogunlimited-hub/omarchy-xp-horizon-theme/releases/latest)** is a separate manual installation with four plugins, window styling, screensaver integration and opt-in startup audio. See its release notes for tested versions and compatibility. **Choose either the base theme above or the full package on a clean system.** The full installer refuses an existing XP Horizon path and does not migrate it. The combined archive has its own scoped uninstaller and safety checks; ordinary repository-theme installation never executes it. No security filter is bypassed.

## Coastal background and licensing

Roger supplied `backgrounds/horizon-coast.webp` following a ChatGPT image-generation workflow. This WebP was resized to 3840×1080 and re-encoded at quality 82 with metadata stripped. It is not a camera photograph or represented as exclusively owned. Screens narrower than 32:9 crop the sides when filling the display.

Original code/configuration is MIT; covered original media is CC BY 4.0. See `LICENSE`, `LICENSES/CC-BY-4.0.txt`, and [attribution and license scope](ATTRIBUTION.md). XP Horizon is independent of Microsoft and is not endorsed by it.
