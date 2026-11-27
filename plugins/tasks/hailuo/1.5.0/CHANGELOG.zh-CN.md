---
changelogVersion: 1
plugin: "hailuo"
version: "1.5.0"
locale: "zh-CN"
---
# Changelog

## [1.5.0]

### Added

- `MiniMax-H3-Max` 可生成 5 到 15 秒的 480P 或 768P 视频。通过 Video、Responses 或 MiniMax H3 接口调用时，都可以使用参考图片、视频和音频。

### Migration

- 要提供 `MiniMax-H3-Max`，请为 480P 和 768P 两档设置每秒视频生成价格。如果对参考素材收费，请设置每张输入图片和每秒输入视频的价格，再将模型加入提供服务的渠道。
