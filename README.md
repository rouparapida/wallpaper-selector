# Wallpaper Selector

A lightweight terminal-based wallpaper selector for Linux, built with Python and powered by [awww](https://github.com/wayland-wallpapers/awww).

Browse, preview, filter and apply wallpapers directly from your terminal through an interactive TUI.

## Features

- **Interactive TUI:** Navigate your wallpaper collection using a keyboard-driven interface built with Python `curses`.
- **Image previews:** Display image previews directly in the terminal using `chafa`.
- **Multiple preview formats:** Automatic terminal detection with support for Kitty graphics, Sixel and Unicode symbols.
- **Search and filtering:** Quickly find wallpapers by typing part of their filename or path.
- **Random wallpaper:** Select and apply a random wallpaper, avoiding the currently active one whenever possible.
- **Recursive scanning:** Optionally include images from subdirectories.
- **Transition effects:** Apply wallpapers with customizable `awww` transitions.
- **Wallpaper restoration:** Automatically cache the last applied wallpaper and restore it later.
- **Command-line support:** Apply, randomize or restore wallpapers without opening the interface.

## Preview

The interface is divided into two main sections:

- **Left panel:** Displays the available wallpapers and allows keyboard navigation.
- **Right panel:** Displays a preview of the currently selected image, along with its file size.

## Requirements

- Linux with a compatible terminal.
- Python 3.
- [awww](https://github.com/wayland-wallpapers/awww) — Wallpaper management backend.
- [chafa](https://github.com/hpjansson/chafa) — Image preview generation.

`chafa` is optional for applying wallpapers, but required for image previews.

## Usage

Run the selector:

```bash
python wallpaper-selector.py
```

By default, the program scans:

```text
~/Pictures/Wallpapers
```

### Keyboard shortcuts

| Key | Action |
|---|---|
| `↑` / `↓` | Navigate wallpapers |
| `j` / `k` | Navigate wallpapers (Vim-style) |
| `Enter` | Apply selected wallpaper |
| `r` | Apply a random wallpaper |
| `/` | Enter search mode |
| `g` / `G` | Jump to first / last item |
| `Home` / `End` | Jump to first / last item |
| `Page Up` / `Page Down` | Navigate by page |
| `q` / `Esc` | Quit |
| `Backspace` | Remove a search character |
| `Enter` (search mode) | Confirm filter |
| `Esc` (search mode) | Clear filter |

## Command-line options

| Option | Description |
|---|---|
| `-d`, `--dir DIR` | Specify a custom wallpaper directory |
| `-r`, `--recursive` | Include subdirectories |
| `--format FORMAT` | Choose the image preview format |
| `--transition TYPE` | Set the wallpaper transition type |
| `--duration SECONDS` | Set transition duration |
| `--set FILE` | Apply a specific image and exit |
| `--random` | Apply a random wallpaper and exit |
| `--restore` | Restore the previously applied wallpaper |

### Examples

Scan a custom directory:

```bash
python wallpaper-selector.py --dir ~/Pictures
```

Include subdirectories:

```bash
python wallpaper-selector.py --recursive
```

Use a specific preview format:

```bash
python wallpaper-selector.py --format kitty
```

Apply a wallpaper directly:

```bash
python wallpaper-selector.py --set ~/Pictures/Wallpapers/example.jpg
```

Apply a random wallpaper:

```bash
python wallpaper-selector.py --random
```

Restore the previously applied wallpaper:

```bash
python wallpaper-selector.py --restore
```

Customize transition effects:

```bash
python wallpaper-selector.py --transition grow --duration 1.0
```

## Image preview formats

The selector uses `chafa` to generate terminal-compatible image previews.

| Format | Description |
|---|---|
| `auto` | Automatically detect a supported terminal |
| `kitty` | Kitty graphics protocol |
| `sixel` | Sixel graphics |
| `symbols` | Unicode-based image representation |

Automatic detection recognizes Kitty and Ghostty terminals, as well as Foot. When running inside tmux, it defaults to Unicode symbols.

## Wallpaper cache

The last successfully applied wallpaper is stored through a symbolic link at:

```text
~/.cache/current_wallpaper
```

This allows the selector to identify the currently active wallpaper and restore it using `--restore`.

## How it works

The project uses Python's standard library for terminal interaction, filesystem operations, image discovery and process management.

- `curses` handles the interactive terminal interface.
- `chafa` generates image previews.
- `awww` applies wallpapers and manages transition effects.
- `pathlib` and `os` handle filesystem operations.
- `subprocess` communicates with external applications.

## License

No license has been specified yet.
