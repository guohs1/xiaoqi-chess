# 贡献指南 Contributing

欢迎提 Issue 和 Pull Request。Issues and pull requests are welcome.

## 约定 Guidelines

- 纯前端、无后端：新游戏不得依赖服务器（联机走 WebRTC P2P）。Pure frontend; online play via WebRTC P2P only.
- 无构建步骤：原生 HTML/CSS/JS，一个游戏一个 HTML 文件或并入现有页面。No build step.
- 手机优先：触控尺寸足够、棋盘一屏适配、横屏提示。Mobile-first, one-screen boards.
- 提交前自己点测：进局、按钮、模式切换、加减缩放、旧功能回归，手机尺寸看一遍。Test before submitting, including mobile sizes.
- 改样式后升 `sw.js` 缓存版本号。Bump the service-worker cache version after style changes.

## 流程 Workflow

1. Fork 本仓库 / Fork this repo
2. 建分支改代码 / Create a branch
3. 提 Pull Request，说明改了什么、怎么测的 / Open a PR describing changes and tests
