---
changelogVersion: 1
plugin: "hailuo"
version: "1.5.0"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.5.0]

### Added

- Generate videos from 5 to 15 seconds at 480P or 768P with `MiniMax-H3-Max`. The model accepts reference images, video and audio through the Video, Responses and MiniMax H3 APIs.

### Migration

- To offer `MiniMax-H3-Max`, set its video price per second for the 480P and 768P tiers. If you charge for reference media, set the price per input image and per second of input video. Add the model to the channel that will serve it.
