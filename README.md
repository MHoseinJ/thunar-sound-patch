# Thunar Navigation Sound

A small customization patch for [Thunar](https://docs.xfce.org/xfce/thunar/start) that brings Windows 7-style folder navigation sounds to Linux.

The patch plays the navigation sound associated with the currently selected GTK sound theme whenever you navigate between directories.

It is particularly useful for Windows 7-inspired Linux desktop setups using **AeroThemePlasma** and **GTKAero**.

## Features

- Plays a sound when navigating between directories.
- Reads the active sound theme from GTK settings.
- Supports user-installed and system-wide sound themes.
- Uses `pw-play` for audio playback through PipeWire.
- Does not modify the original sound theme files.
- Avoids playing a sound when opening the initial directory.
- Keeps the original Thunar navigation behavior intact.

## Recommended Desktop Setup

This patch works especially well with the following projects:

### AeroThemePlasma

[Project repository](https://gitgud.io/aean0x/aerothemeplasma)

A Windows 7-inspired KDE Plasma customization project featuring:

- Windows 7-style Plasma appearance.
- Sound themes.
- Icons and cursors.
- Window decorations.
- Additional desktop customization components.

Its included sound themes are particularly relevant to this patch.

Install the sound themes following the instructions provided by AeroThemePlasma, then select your preferred sound theme in KDE System Settings.

### GTKAero

[GitHub repository](https://github.com/User738git/GTKAero)

GTKAero provides a Windows 7-inspired GTK appearance designed to complement AeroThemePlasma.

It also helps bring the classic Windows Explorer appearance to GTK applications such as Thunar.

### Suggested combination

| Component | Project |
|---|---|
| Desktop environment | KDE Plasma |
| Plasma theme | AeroThemePlasma |
| GTK theme | GTKAero |
| File manager | Thunar |
| Navigation sounds | This patch + compatible sound theme |

## Requirements

- Arch Linux (the installation instructions target Arch Linux).
- Thunar 4.20.10.
- GTK 3.
- PipeWire with `pw-play` available.
- A compatible sound theme.
- `base-devel` and Git for building from source.

Check whether `pw-play` is available:

```bash
command -v pw-play
```

## Supported Sound Themes

The patch expects the navigation sound at:

```text
THEME_NAME/og/Windows Navigation Start.wav
```

The following Windows 7 sound themes use this layout:

- Windows 7
- Windows 7 Afternoon
- Windows 7 Calligraphy
- Windows 7 Characters
- Windows 7 Cityscape
- Windows 7 Delta
- Windows 7 Festival
- Windows 7 Garden
- Windows 7 Heritage
- Windows 7 Landscape
- Windows 7 Quirky
- Windows 7 Raga
- Windows 7 Savanna
- Windows 7 Sonata

Other sound themes can work as well if they provide the same expected file layout.

**Note:** Compatibility with every AeroThemePlasma sound theme has not been independently verified.

## How It Works

The patch reads these GTK settings:

- `gtk-sound-theme-name`
- `gtk-enable-event-sounds`

It then searches for the navigation sound in:

1. User sound themes:
   `~/.local/share/sounds/`
2. System-wide sound themes:
   Directories returned by `g_get_system_data_dirs()`, such as `/usr/share/sounds/`.

When the sound file is found, Thunar launches `pw-play` to play it.

The current playback volume is set to `20.0`.

## Installation

These instructions build a customized Thunar package using the Arch Linux packaging repository.

### 1. Install build dependencies

```bash
sudo pacman -S --needed base-devel git
```

Make sure PipeWire and `pw-play` are installed and working.

### 2. Clone the Arch Linux Thunar packaging repository

```bash
git clone https://gitlab.archlinux.org/archlinux/packaging/packages/thunar.git
cd thunar
```

### 3. Download the patch

Download `thunar-navigation-sound.patch` from this repository.

### 4. Extract the Thunar source

```bash
makepkg -o
```

### 5. Apply the patch

```bash
patch -p1 -d src/thunar < /path/to/thunar-navigation-sound.patch
```

Replace `/path/to/` with the actual location of the downloaded patch.

### 6. Build the package

```bash
makepkg -e -s -f
```

### 7. Install the customized package

```bash
sudo pacman -U thunar-4.20.10-1-x86_64.pkg.tar.zst
```

Restart Thunar after installation.

## Limitations

- The patch currently targets Thunar 4.20.10.
- The expected navigation sound filename and directory layout are currently hardcoded.
- Sound themes without the expected WAV file will not produce a navigation sound.
- The playback volume is currently fixed at `20.0`.
- `pw-play` must be available in the user's PATH.
- The patch has not been tested with every GTK desktop environment or sound theme.
- KDE's selected sound theme and GTK's selected sound theme may be configured independently.

## Contributing

Contributions, bug reports, and suggestions are welcome.

Some possible future improvements:

- Configurable playback volume.
- Support for standard XDG sound event filenames.
- Better fallback handling for incompatible sound themes.
- Configurable navigation sound selection.
- Compatibility with newer Thunar versions.

## License

This repository distributes a patch intended to modify Thunar.

The patch does not include Thunar's source code or the Windows 7 sound files. Refer to the original projects for their respective licenses and distribution terms.

- [Thunar](https://gitlab.xfce.org/xfce/thunar)
- [AeroThemePlasma](https://gitgud.io/aean0x/aerothemeplasma)
- [GTKAero](https://github.com/User738git/GTKAero)

Windows 7 sound files remain subject to their respective copyright and licensing terms.
