# Mermaid Zoom

[English](README.md) | [简体中文](README.zh-CN.md)

An Obsidian plugin that adds zoom and pan functionality to Mermaid diagrams.

![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fxiaozhuang0433%2Fmermaid-zoom%2Fmain%2Fmanifest.json&query=$.version&prefix=v&label=version&color=2D9CDB)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

## Features

- **Mouse Wheel Zoom** - Opt-in wheel zoom via a per-diagram toggle (off by default, so the page still scrolls normally)
- **Drag to Pan** - Click and drag to move around your diagrams
- **Touch Gestures** - Pinch to zoom and drag to pan on mobile devices
- **Control Buttons** - Quick access to zoom in, zoom out, and reset buttons
- **Scale Indicator** - Real-time display of current zoom level
- **Fullscreen Mode** - Open diagrams in a modal for better viewing
- **Resizable Containers** - Drag the edges or corners of any diagram to resize its container

## Compatibility

Works with both renderers Obsidian has shipped for `mermaid` code blocks:

- **Obsidian 1.15 and later (Pele)** — diagrams follow Obsidian's own responsive sizing: one wider than the note is shown fitted to the column, and zoom steps start from that size. The zoom buttons Pele puts in the top-right corner stay available. While this plugin's gestures are unlocked on a diagram they take over, so a pinch or Ctrl/⌘ + wheel zooms only once.
- **Obsidian 1.14 and earlier (Mermaid), and the Mehrmaid plugin** — unchanged behaviour.

## Installation

### Obsidian Plugin Market (Coming Soon)

Once approved, install directly from Obsidian's community plugins browser.

### Manual Installation

1. Download the latest release from [GitHub Releases](https://github.com/xiaozhuang0433/mermaid-zoom/releases)
2. Extract to your vault's plugins directory:
   ```
   your-vault/.obsidian/plugins/mermaid-zoom
   ```
3. Enable the plugin in Obsidian:
   - Settings → Community Plugins
   - Find "Mermaid Zoom" and enable it

## Usage

### Mouse Controls

| Action | Description |
|--------|-------------|
| **Zoom** | Enable the *Wheel zoom* toggle on a diagram, then scroll the wheel over it |
| **Pan** | Click and drag to move the diagram |
| **Resize** | Drag an edge or corner of the diagram container |
| **Fullscreen** | Click the fullscreen button to open in modal view |

### Touch Controls (Mobile)

| Action | Description |
|--------|-------------|
| **Zoom** | Pinch with two fingers |
| **Pan** | Drag with one finger |

### Control Buttons

Located in the bottom-right corner of each diagram:

- **Wheel zoom** toggle - Enable wheel-to-zoom for this diagram (off by default)
- **`+`** - Zoom in
- **`-`** - Zoom out
- **`↔`** - Fit to width (scale the diagram so its full width fits the note column)
- **`⟲`** - Reset to fit
- **`⛶`** - Toggle fullscreen

## Development

```bash
# Install dependencies
npm install

# Development mode (watch for changes)
npm run dev

# Production build
npm run build
```

## Settings

The plugin provides the following settings in Obsidian's plugin settings:

- **Default zoom level** — Initial zoom percentage when a diagram is rendered (50–300%, default 100%). Set it higher (e.g., 150%) if you prefer diagrams to appear larger without zooming in manually each time. Note: changes only apply to newly rendered diagrams; reload the note to see the effect.

## How It Works

The plugin automatically detects all Mermaid diagrams rendered in Obsidian and wraps each one in a zoomable, resizable container. Each container can be resized by dragging its edges or corners. Zoom range is from 10% to 500%.

Wheel zoom is off by default in the inline view (so the page scrolls normally); enable it per diagram with the **Wheel zoom** toggle. In the fullscreen modal, wheel zoom is always active.

Original SVG dimensions are cached to ensure consistent scaling behavior when resetting or resizing.

## License

[MIT](LICENSE) © [Wang Xiao Zhuang](https://github.com/xiaozhuang0433)

## Support

- Issues: [GitHub Issues](https://github.com/xiaozhuang0433/mermaid-zoom/issues)
- Discussions: [GitHub Discussions](https://github.com/xiaozhuang0433/mermaid-zoom/discussions)
