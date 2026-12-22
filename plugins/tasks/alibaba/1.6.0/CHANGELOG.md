---
changelogVersion: 1
plugin: "alibaba"
version: "1.6.0"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.6.0]

### Added

- Transcribe recordings up to 5 minutes with `qwen-audio-3.0-asr-flash` on the DashScope multimodal endpoint. Receive the text in one reply or as an SSE stream. Usage is measured in seconds of processed audio.
- Submit a recording up to 12 hours long with `qwen-audio-3.0-asr-flash-filetrans`. Select one or more tracks, poll the task and download the JSON transcript. Usage counts speech across the selected tracks and excludes silence.
- Generate videos with `happywan` at 480p, 720p or 1080p. Choose 2 to 45 seconds or let the model set the length. You can supply a last frame without a first frame.

### Fixed

- Image generation and editing now work when a channel maps an image model to a custom endpoint ID. The plugin applies the requested model's image limits and pricing fields.

### Migration

- Before enabling `happywan`, set a per-second price for each resolution you offer. When a request includes a reference video, the billable duration includes both the input and output videos.
- Upgrade the gateway to a version that supports `maxSeconds` before installing this release. Older hosts reject the plugin.
