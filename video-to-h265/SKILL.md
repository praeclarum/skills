---
name: video-to-h265
description: "Convert video files to H.265/HEVC in a MOV container using ffmpeg. Use when: converting video, re-encoding to HEVC, reducing file size, transcoding to H.265, making ProRes-compatible MOV files."
argument-hint: "Path to the input video file"
---

# Convert Video to H.265 MOV

Convert a video file to H.265 (HEVC) in a QuickTime MOV container with good visual quality.

## When to Use

- Converting any video to H.265/HEVC for smaller file sizes
- Re-encoding screen recordings, camera footage, or rendered video
- Producing MOV files compatible with macOS/iOS workflows

## Procedure

1. **Confirm ffmpeg is available** — run `which ffmpeg` to verify it's installed.

2. **Determine the input file** — the user provides the path. If not provided, ask for it.

3. **Choose quality preset** — unless the user specifies otherwise, use these defaults:
   - **CRF 22** (visually near-lossless; lower = better quality / bigger file)
   - **Preset: medium** (balanced speed vs compression)
   - **Audio: AAC 192k** (copy audio instead if the user prefers speed)

4. **Detect hardware acceleration** — check if VideoToolbox is available on macOS:
   ```
   ffmpeg -hide_banner -encoders 2>/dev/null | grep hevc_videotoolbox
   ```
   - If available, offer the **hardware-accelerated** command (much faster, slightly larger files).
   - Otherwise, fall back to **software encoding** with libx265.

5. **Run the conversion** using one of the commands below.

6. **Verify the output** — check the file was created and print its size and duration:
   ```
   ffprobe -hide_banner -i "<output>"
   ```

## Commands

### Software encoding (libx265) — best quality/size ratio

```sh
ffmpeg -i "<input>" \
  -c:v libx265 \
  -crf 22 \
  -preset medium \
  -tag:v hvc1 \
  -c:a aac -b:a 192k \
  -movflags +faststart \
  "<output>.mov"
```

### Hardware-accelerated (macOS VideoToolbox) — much faster

```sh
ffmpeg -i "<input>" \
  -c:v hevc_videotoolbox \
  -q:v 55 \
  -tag:v hvc1 \
  -c:a aac -b:a 192k \
  -movflags +faststart \
  "<output>.mov"
```

`-q:v` range for VideoToolbox: 1–100, lower = higher quality. **55** is a good default; use **40** for higher quality.

## Key Flags

| Flag | Purpose |
|------|---------|
| `-crf 22` | Constant Rate Factor — quality target (18 = near-lossless, 28 = smaller) |
| `-preset medium` | Encoding speed/compression tradeoff (ultrafast → veryslow) |
| `-tag:v hvc1` | Tag needed for Apple device / QuickTime compatibility |
| `-movflags +faststart` | Moves metadata to file start for streaming/fast preview |
| `-c:a aac -b:a 192k` | Re-encode audio to AAC at 192 kbps |
| `-c:a copy` | Copy audio stream without re-encoding (faster) |

## Quality Guidance

| Use Case | CRF (libx265) | `-q:v` (VideoToolbox) |
|----------|---------------|----------------------|
| Archival / high quality | 18 | 35–45 |
| Good quality (default) | 22 | 55 |
| Smaller file / sharing | 28 | 70 |

## Output Naming

Default output name: same as input with `.mov` extension. If the input is already `.mov`, append `-h265` before the extension.
