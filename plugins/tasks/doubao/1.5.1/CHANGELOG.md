---
changelogVersion: 1
plugin: "doubao"
version: "1.5.1"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.5.1]

### Fixed

- Seedance now receives a single URL in `input_reference` or `image` as the first frame on `/v1/videos`. Explicit media and draft tasks still take precedence.
- You can now reuse a draft on `/v1/videos` by sending its gateway task ID in `metadata.content`. Both JSON and multipart requests use the channel that created the draft.
