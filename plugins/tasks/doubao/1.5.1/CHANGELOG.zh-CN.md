---
changelogVersion: 1
plugin: "doubao"
version: "1.5.1"
locale: "zh-CN"
---
# Changelog

## [1.5.1]

### Fixed

- 通过 `/v1/videos` 生成 Seedance 视频时，`input_reference` 或 `image` 里的单张图片链接现在会作为首帧发给上游。若同时指定了其他素材或草稿任务，优先使用这些内容。
- 在 `/v1/videos` 的 `metadata.content` 中填入网关返回的草稿任务 ID，现在就能复用草稿。JSON 和 multipart 请求都会使用创建草稿的渠道。
