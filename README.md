# @local/pixel-whale

DeepSeek Harness 背景插件：官方首页同款点阵鲸鱼反复破水翻越。

- 动画素材：`breach-atlas.webp`（192×108，12 列，137 帧），已以 data URL 内嵌在 `client.js`
- 一轮约 5.7 秒，间隔 0.9 秒后自动重播
- 要求 DSH `^0.4.0-rc.2`

## 安装

把仓库克隆到本地，让 DSH 代理用 `plugin_manager` 的 `install_bundle` 安装该目录。

## 调整

都在 `client.js` 里：

| 内容 | 位置 |
|---|---|
| 鲸鱼大小与位置 | `resize()` 中的 `sceneWidth`、`top` |
| 画布透明度 | `.pw-canvas` 样式 |
| 点阵浓度 | `activeOpacity` |
| 循环间隔 | `loopGapMs` |

改完后在插件管理里停用再启用一次即可生效。

## 已知限制

- 画布挂在 `shell.overlay`，位于界面内容之上（不拦截鼠标），靠低透明度减少对阅读的影响。
- 插件会覆盖部分主题颜色（页面底色、面板层、侧栏填充）。

## 素材版权

鲸鱼动画素材与渲染方式来自 `@deepseek-ai/dsh-client-ui-brand-official`（MIT），见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。鲸鱼是 DeepSeek 的品牌形象，仅作本机个性化使用。
