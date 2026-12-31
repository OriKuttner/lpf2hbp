# lpf2hbp - W3C LPF Audiobook to Helicon Book Package (HBP) Converter

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

`lpf2hbp` is a standalone CLI tool written in **[OmniFlux](https://github.com/OriKuttner/omniflux)** that converts W3C Audiobooks (Lightweight Packaging Format `.lpf` or `.audiobook` ZIP archives conforming to the [W3C Audiobooks specification](https://www.w3.org/TR/audiobooks/)) into standard, compressed **HBP** (`.hbp`) audiobooks for Helicon Books.

> **Note on Language & Repository Statistics:**
> This project is written entirely in **[OmniFlux](https://github.com/OriKuttner/omniflux)** (source code in `lpf2hbp.of`), not JavaScript. Because OmniFlux compiles ahead-of-time to JavaScript for execution under Node.js, GitHub language detection identifies the bundled executable as JavaScript.

For full technical details and architecture of the format, see the [HBP Specification (hbp.md)](hbp.md).

Audio tracks (typically MP3) are compressed into highly optimized **Opus audio packed inside MP4 containers** (`.mp4`), providing full native compatibility across Apple devices (iOS, Safari, AVFoundation), Android, and desktop environments.

## Features

- **Full W3C Manifest Support:** Extracts metadata from `publication.json` or `manifest.json`, including title, authors, narrators (`readBy`), language, unique identifiers, and root-level `description`.
- **Cover Image Handling:** Automatically discovers and embeds book cover images from manifest resources or root directory.
- **High-Efficiency Opus Audio Compression:** Converts audio tracks to Opus inside MP4 containers with `+faststart` (default: 8 kbps mono for clear speech at ~3.6 MB/hour, with selectable bitrates such as 16 kbps).
- **HBP & EPUB Compliance:** Generates standard `mimetype` (`application/hbp+zip`), `META-INF/container.xml`, `OPF/content.opf`, and `OPF/toc.xhtml` navigation.
- **hbpmaker Compatible:** The produced `.hbp` files can be opened and edited directly in `hbpmaker`.
- **Automatic Cleanup:** Works safely inside an isolated temporary directory and cleans up all intermediate files upon completion.

## Prerequisites

- **Node.js:** Required to run the bundled executable.
  - **Linux:** Usually pre-installed or install via system package manager (`sudo apt install nodejs`).
  - **macOS:** Download the package installer from [nodejs.org](https://nodejs.org/) or install via Homebrew:
    ```bash
    brew install node
    ```
  - **Windows:** Download the installer (`.msi`) from [nodejs.org](https://nodejs.org/) or install via Winget terminal command:
    ```cmd
    winget install OpenJS.NodeJS.LTS
    ```
- **OmniFlux:** (Optional) Required only if compiling from source (`.of`). Repository: [https://github.com/OriKuttner/omniflux](https://github.com/OriKuttner/omniflux)
- **ffmpeg:** With `libopus` support (`ffmpeg -encoders | grep libopus`).
- **unzip** & **zip**: Standard command-line archive utilities.

## Installation / Build

### Running the pre-compiled executable:

- **Linux / macOS:** Make `lpf2hbp` executable and run:
  ```bash
  chmod +x lpf2hbp
  ./lpf2hbp input.lpf
  ```
- **Windows:** Use the bundled command script `lpf2hbp.cmd` in Command Prompt (CMD) or PowerShell:
  ```cmd
  lpf2hbp --bitrate=16k input.lpf
  ```

### Compiling from source (OmniFlux):

```bash
cd ~/work/lpf2hbp
omniflux lpf2hbp.of --compile-only
```

This generates/updates the executable `lpf2hbp` in the project root.

## Usage

```bash
lpf2hbp <input.lpf> [output.hbp] [--bitrate 8k|16k]
```

### Examples

Convert an audiobook with default settings (8 kbps Opus):
```bash
lpf2hbp audiobook.lpf
```

Specify custom output path and 16 kbps bitrate:
```bash
lpf2hbp audiobook.lpf /path/to/output.hbp --bitrate 16k
```

## How It Works

1. **Extraction:** The tool unpacks the `.lpf` archive into an isolated temporary directory (`/tmp/lpf2hbp_<timestamp>`).
2. **Parsing:** Parses `publication.json` to extract book metadata and the ordered audio track list (`readingOrder`).
3. **Audio Encoding:** Runs `ffmpeg` sequentially on each audio track to encode to Opus/MP4 (`-c:a libopus -b:a <bitrate> -ac 1 -vbr on -application voip -movflags +faststart`).
4. **Package Assembly:** Generates standard HBP package structure (`content.opf`, `toc.xhtml`, `container.xml`).
5. **Archiving:** Compresses the files into a `.hbp` archive (ZIP container with uncompressed `mimetype` header).
6. **Cleanup:** Automatically removes the temporary working directory.

## License

This project is licensed under the GNU General Public License v3.0 (GPL-3.0-or-later) - see the [LICENSE](LICENSE) file for details.
