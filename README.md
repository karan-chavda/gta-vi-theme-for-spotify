<div align="center">
  <img src="assets/banner.svg" alt="GTA VI Theme for Spotify — Welcome to Leonida" width="100%" />

  <h1>GTA VI Theme for Spotify</h1>
  <p><strong>Your music. Your city. Your rules.</strong></p>

  <a href="https://spicetify.app/"><img alt="Spicetify" src="https://img.shields.io/badge/Powered%20by-Spicetify-9363D4?style=for-the-badge" /></a>
  <img alt="Spotify desktop" src="https://img.shields.io/badge/Platform-Spotify%20Desktop-F65AAE?style=for-the-badge" />
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/Code-MIT-FF936E?style=for-the-badge" /></a>
  <img alt="Version 1.0.0" src="https://img.shields.io/badge/Version-1.0.0-5474D5?style=for-the-badge" />

  <p><a href="https://github.com/karan-chavda/gta-vi-theme-for-spotify/archive/refs/heads/main.zip"><img alt="Download theme ZIP" src="https://img.shields.io/badge/DOWNLOAD%20THEME-ZIP-FF5AAE?style=for-the-badge&logo=github&logoColor=white&labelColor=24143B" /></a></p>

  <p><a href="#first-time-setup-on-windows">Install</a> · <a href="#preview">Preview</a> · <a href="#palette">Palette</a> · <a href="#updating-and-troubleshooting">Troubleshooting</a></p>
</div>

A GTA VI-inspired sunset theme for Spotify, built with Spicetify. Midnight purple surfaces meet ocean blue, neon pink and golden-hour orange. Enjoy the Vice City aesthetic without replacing album art or restructuring the player.

## Preview

![Actual Spotify desktop screenshot showing the installed GTA VI theme, with sunset gradients, dark purple panels and peach lyrics](assets/spotify-preview.webp)

*Actual screenshot supplied by the theme creator, showing the theme running on Spotify for Windows. The artist page, album art and lyrics are Spotify content, not assets installed by the theme.*

## Features

- Dark plum panels, tinted navigation and a sunset-inspired home header.
- Gradient playback progress and main transport button where supported.
- Pink active controls and peach active lyrics on a dark background.
- Native home-card play button visibility and icons are intentionally left alone.
- CSS and color configuration only: no JavaScript extensions, external artwork, or theme network requests.

## Requirements

- Spotify desktop (not the browser player). For Windows, the [official desktop installer](https://www.spotify.com/download/windows/) is recommended.
- [Spicetify CLI](https://spicetify.app/docs/getting-started), compatible with your Spotify version.
- Windows PowerShell for the walkthrough below. Manual installation on macOS/Linux is also described.

Marketplace is optional. Premium is not required by the theme itself; this theme does not change Spotify account features.

## First-time setup on Windows

### 1. Install and initialize Spotify

Install Spotify, sign in and leave it running for about a minute so it can create its preferences and application files. Close Spotify completely before making modifications.

### 2. Install Spicetify

Open regular PowerShell (not as administrator). Choose one installation method:

```powershell
winget install Spicetify.Spicetify
```

Alternatively, use the official installation script documented by Spicetify. Review the script before running it:

```powershell
iwr -useb https://raw.githubusercontent.com/spicetify/cli/main/install.ps1 | iex
```

If the installer asks about Marketplace, either choice is fine. This theme is installed manually. Reopen PowerShell if the `spicetify` command is not immediately recognized.

Initialize the configuration and back up the original Spotify files:

```powershell
spicetify
spicetify backup apply
```

If you already have a working Spicetify installation, skip this initial backup step and proceed below. See the [official setup guide](https://spicetify.app/docs/getting-started) for alternative installation methods.

### 3. Download the theme

**[Download the theme ZIP directly](https://github.com/karan-chavda/gta-vi-theme-for-spotify/archive/refs/heads/main.zip)**, then extract it. This downloads the latest version of the theme and its setup guide (not a standalone installer). You can also use GitHub’s **Code → Download ZIP** option. Open the extracted repository folder in File Explorer. It should contain `README.md` and a folder called `ViceCityVI` with both `color.ini` and `user.css` inside it.

Open PowerShell in that repository folder (type `powershell` in File Explorer's address bar and press Enter), then run:

```powershell
$source = Join-Path (Get-Location).Path 'ViceCityVI'
if (!(Test-Path "$source\user.css") -or !(Test-Path "$source\color.ini")) {
    throw 'Open PowerShell in the extracted repository folder first.'
}
$config = (spicetify -c | Select-Object -Last 1).Trim()
$themes = Join-Path (Split-Path $config) 'Themes'
$dest = Join-Path $themes 'ViceCityVI'
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item "$source\color.ini", "$source\user.css" -Destination $dest -Force
```

You can also copy the two files manually to `%APPDATA%\spicetify\Themes\ViceCityVI` (the usual Windows location).

### 4. Apply the theme

```powershell
spicetify config current_theme ViceCityVI color_scheme Sunset inject_css 1 replace_colors 1
spicetify apply
```

Open Spotify if it does not restart automatically. Enjoy the sunset.

## macOS and Linux (manual installation)

Install Spotify and Spicetify using the platform-specific [official instructions](https://spicetify.app/docs/getting-started). Initialize Spotify and create the original backup as described in those instructions. From the extracted repository folder, copy `ViceCityVI` into your Spicetify Themes directory. The usual path is `~/.config/spicetify/Themes/`; use `spicetify config-dir` to locate a custom configuration directory.

```sh
mkdir -p ~/.config/spicetify/Themes
cp -R ViceCityVI ~/.config/spicetify/Themes/
spicetify config current_theme ViceCityVI color_scheme Sunset inject_css 1 replace_colors 1
spicetify apply
```

These platform instructions are provided for convenience; the theme has not been live-tested on macOS or Linux.

## Palette

![Sunset palette](assets/palette.svg)

| Color | Hex |
| --- | --- |
| Midnight | `#0C0913` |
| Dark plum | `#100C17` |
| Ocean blue | `#5474D5` |
| Vice purple | `#9363D4` |
| Miami pink | `#F65AAE` |
| Sunset coral | `#FF936E` |
| Golden hour | `#FFC36B` |

## Updating and troubleshooting

- **Theme not loading:** run `spicetify -c` to find the configuration file. Check that `Themes/ViceCityVI/` directly contains both theme files. Avoid extra nested folders. Confirm `current_theme` is `ViceCityVI` and `color_scheme` is `Sunset`.
- **Theme looks wrong:** temporarily disable other themes/snippets/extensions that affect the same interface. This theme does not override the visibility of home-card controls, but another customization might.
- **Spotify updated:** consult [Spicetify's compatibility instructions](https://spicetify.app/docs/getting-started) and update Spicetify using the same method you used to install it. When a compatible version is available, `spicetify restore backup apply` can rebuild the backup and reapply your configuration.
- **Backup fails:** stop and follow the [official FAQ](https://spicetify.app/docs/faq). Do not delete the original Spotify backup or reinstall repeatedly without identifying the error.
- **Lyrics / Cinema Mode:** this theme styles the available lyrics interface. It does not change Spotify's server-side layout experiments, force a particular lyrics layout, or dynamically match the album cover color.

To update the theme itself, download the newer repository ZIP, replace the two theme files in the same folder, and run `spicetify apply`.

## Remove or revert

To stop using this theme while retaining other Spicetify customizations, clear the active theme in the configuration. In PowerShell, `spicetify config-dir` opens the config folder; edit `config-xpui.ini` so that `current_theme` and `color_scheme` are blank, save, then run:

```powershell
spicetify apply
```

To restore the original, unmodified Spotify client instead:

```powershell
spicetify restore
```

Restoring Spotify also removes other active Spicetify modifications from the app, but keeps Spicetify's configuration. For full removal, see the [official uninstallation guide](https://spicetify.app/docs/uninstallation).

## Compatibility and contributions

This is an initial community theme. Spotify's internal selectors and UI experiments can change at any time. The screenshot shows the theme running on Windows; the CSS and color file have been checked structurally. Other Spotify builds and platforms have not been independently live-tested. Report visual issues through GitHub Issues with your OS, Spotify and Spicetify versions, and a screenshot (hide private account information). Pull requests are welcome.

## License and disclaimer

The original theme code is released under the [MIT License](LICENSE). This is an unofficial fan-made theme, not affiliated with or endorsed by Rockstar Games, Take-Two Interactive, Spotify, or Spicetify. The theme itself does not install game artwork or logos. The README screenshot depicts third-party Spotify content for demonstration only; the MIT license covers the original theme code, not that content or third-party trademarks. All third-party rights remain with their respective owners.