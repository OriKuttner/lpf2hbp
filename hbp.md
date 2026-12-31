# Helicon Book Package (HBP) 1.0

**Specification and Architecture Overview**  
**Editor:** Ori Kuttner, Helicon Books  
**Status:** Informational Specification  
**Date:** December 2026  
**License:** GNU General Public License v3.0 (GPL-3.0-or-later)

---

## Abstract

The **Helicon Book Package (HBP)** specification defines a unified, high-efficiency digital publication format optimized specifically for standalone audiobooks and structured digital audio publications. HBP builds upon the Open Container Format (OCF) and package architecture established by EPUB 3, but simplifies the requirement stack by replacing bloated audio structures with **Opus audio streamable containers (`.mp4`)**.

Unlike legacy EPUB 3 formats, **HBP does not support Media Overlay (SMIL)**. Instead, HBP focuses purely on native, high-efficiency standalone audio tracks organized sequentially with a lightweight navigation document (`toc.xhtml`).

---

## 1. Introduction & Design Goals

### 1.1 Goals
- **Optimal Audio Efficiency:** Utilize speech-optimized Opus compression at 8 kbps or 16 kbps inside MP4 containers, reducing audiobook storage requirements by up to 80-90% compared to traditional MP3.
- **Universal Compatibility:** Ensure native playback on Apple platforms (iOS, Safari, AVFoundation), Android, and desktop environments without requiring proprietary audio codecs.
- **EPUB 3 Compatibility:** Retain the OCF directory structure (`META-INF/container.xml`, `content.opf`) so reading engines and editing tools (such as `hbpmaker`) can process HBP packages seamlessly.
- **Clean Architecture:** Eliminate unnecessary legacy components such as Media Overlays (SMIL), fallback scripts, or complex DRM wrappers.

### 1.2 Comparison with Other Formats

| Feature | EPUB 3 Audio | W3C Audiobook (LPF) | Helicon Book Package (HBP) |
| :--- | :--- | :--- | :--- |
| **Container Format** | ZIP (OCF) | ZIP (`.lpf`) | ZIP (`.hbp`) |
| **Manifest Format** | OPF (`content.opf`) | JSON-LD (`publication.json`) | OPF (`content.opf`) |
| **MIME Type** | `application/epub+zip` | `application/audiobook+zip` | `application/hbp+zip` |
| **Audio Codec** | MP3 / AAC | MP3 / AAC | Opus in MP4 (`libopus` + `+faststart`) |
| **Media Overlays** | Supported (SMIL) | Not Supported | **Not Supported** |
| **Typical Bitrate** | 64 - 128 kbps | 64 - 128 kbps | **8 - 16 kbps (Opus)** |

---

## 2. Package Physical Structure

An HBP publication is packaged as a standard ZIP archive with the `.hbp` file extension.

### 2.1 Directory Layout

```text
my_audiobook.hbp
├── mimetype
├── META-INF/
│   └── container.xml
└── OPF/
    ├── content.opf
    ├── toc.xhtml
    ├── cover.jpg
    └── audio/
        ├── track01.mp4
        └── track02.mp4
```

### 2.2 The `mimetype` File
The first file in the ZIP archive **MUST** be named `mimetype`. It **MUST** be uncompressed (`Compression Method: Stored` / `-0`), and its content **MUST** be exactly:

```text
application/hbp+zip
```

### 2.3 Container Directory (`META-INF/`)
The `META-INF/container.xml` identifies the location of the root package manifest (`content.opf`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<container version="1.0" xmlns="urn:oasis:names:tc:opendocument:xmlns:container">
  <rootfiles>
    <rootfile full-path="OPF/content.opf" media-type="application/oebps-package+xml"/>
  </rootfiles>
</container>
```

---

## 3. Package Manifest (`content.opf`)

The `OPF/content.opf` file contains all metadata, manifest entries, and spine playback order.

### 3.1 Metadata Requirements
The `<metadata>` block **MUST** contain Dublin Core elements (`xmlns:dc="http://purl.org/dc/elements/1.1/"`):

- `<dc:title>`: Book title.
- `<dc:language>`: Primary language tag (e.g., `en`, `he`).
- `<dc:identifier>`: Unique identifier.
- `<dc:creator>`: Author or narrator.
- `<dc:description>`: Optional detailed synopsis or description of the audiobook.

### 3.2 Manifest Requirements
All audio files, navigation documents, cover images, and resources **MUST** be declared in the `<manifest>` section:

```xml
<manifest>
  <item id="toc" href="toc.xhtml" media-type="application/xhtml+xml" properties="nav"/>
  <item id="cover" href="cover.jpg" media-type="image/jpeg" properties="cover-image"/>
  <item id="track01" href="audio/track01.mp4" media-type="audio/mp4"/>
  <item id="track02" href="audio/track02.mp4" media-type="audio/mp4"/>
</manifest>
```

### 3.3 Spine Requirements
The `<spine>` element defines the exact playback order of audio tracks:

```xml
<spine>
  <itemref idref="track01"/>
  <itemref idref="track02"/>
</spine>
```

---

## 4. Navigation Document (`toc.xhtml`)

The table of contents is provided via `OPF/toc.xhtml` conforming to EPUB 3 NAV structure:

```html
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:epub="http://www.idpf.org/2007/ops">
<head>
  <title>Table of Contents</title>
</head>
<body>
  <nav epub:type="toc" id="toc">
    <h1>Table of Contents</h1>
    <ol>
      <li><a href="audio/track01.mp4">Chapter 1</a></li>
      <li><a href="audio/track02.mp4">Chapter 2</a></li>
    </ol>
  </nav>
</body>
</html>
```

---

## 5. Audio Media Specification

### 5.1 Codec and Container Format
- **Codec:** `libopus` (Opus Interactive Audio Codec).
- **Container:** MP4 container (`.mp4`).
- **Media Type:** `audio/mp4`.
- **Fast Start Optimization:** MP4 files **MUST** be written with `-movflags +faststart` to place the `moov` atom at the beginning of the file for instant streaming.

### 5.2 Recommended Bitrates

| Profile | Bitrate | Channels | Application Mode | Target Content | File Size / Hour |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`opus8`** *(Default)* | **8 kbps** | 1 (Mono) | `voip` | Male / deep narration, speech | **~3.6 MB / hour** |
| **`opus16`** | **16 kbps** | 1 (Mono) | `voip` | Female / higher pitch narration | **~7.2 MB / hour** |

### 5.3 FFmpeg Encoding Command
```bash
ffmpeg -i input.mp3 \
  -c:a libopus \
  -b:a 8k \
  -ac 1 \
  -vbr on \
  -application voip \
  -movflags +faststart \
  output.mp4
```

---

## 6. License

The HBP specification and the `lpf2hbp` converter tool are licensed under the **GNU General Public License v3.0 (GPL-3.0-or-later)**.
