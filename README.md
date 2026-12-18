# 小柒棋牌 Xiaoqi Chess

纯前端棋牌桌游合集：人机对弈、双人联机，PWA 可安装到主屏幕离线玩。无后端、无构建步骤。

A pure-frontend collection of board & card games: play vs AI or online with a friend. Installable PWA with offline support. No backend, no build step.

**演示 Demo:** https://guohs0824.cc.cd/chess/

## 功能 Features

| 游戏 Game | 说明 Description |
|---|---|
| 五子棋 Gomoku | 15/19/25 路，五档 AI + 开局库，WebRTC 双人联机 / 5 AI levels, online P2P |
| 中国象棋 Xiangqi | 五档 + 专业一至九段，185 讲开局库，7 套质感主题，吃子/将军语音，联机 / Pro ranks 1–9, 7 textured themes, voice calls |
| 围棋 Go | 人机对弈 / vs AI |
| 国际象棋 Chess | 五档 AI / 5 AI levels |
| 军棋 Junqi | 正规棋盘、自由布阵、明棋/暗棋 / deployment & hidden pieces |
| 斗兽棋 Jungle | 人机对弈 / vs AI |
| 麻将 Mahjong | 川麻血战、河南推倒胡、广东鸡平胡、国标简化四种玩法 / 4 regional variants |
| 三国杀 Sanguosha | 40 武将、125 张牌、1v1/3/5/8 人身份局 / 40 generals, identity modes |
| 狼人杀 Werewolf | 9 人局人机 / 9-player vs AI |
| 斗地主 Dou Dizhu | 人机对弈 / vs AI |
| 塔罗 Tarot | 六种牌阵、78 张正逆位、每日一牌 / 6 spreads, daily card |

通用：选边（先手/后手）、每步倒计时、主题切换、音效/背景音乐开关、提建议入口。
Common: side selection, move timer, themes, sound/BGM toggles.

## 本地运行 Run locally

```bash
git clone https://github.com/guohs1/xiaoqi-chess.git
cd xiaoqi-chess
python3 -m http.server 8000
# 打开 http://localhost:8000
```

也可以直接用浏览器打开 `index.html`（PWA 离线与联机功能需通过 http 服务）。

Or simply open `index.html` in a browser (PWA offline / online play require serving over http).

## 技术 Tech

- 原生 HTML/CSS/JavaScript，无构建步骤 / Vanilla, no build step
- 象棋 AI：Alpha-Beta + 置换表 + 静止搜索，Web Worker 后台思考 / Xiangqi engine in a Web Worker
- 双人联机：PeerJS (WebRTC P2P)，经 CDN 加载 / PeerJS via CDN
- Service Worker 离线缓存 / offline caching
- 三国杀武将立绘为 AI 生成水墨风图片（`portraits.js` 内嵌），非官方原画 / General portraits are AI-generated, not official art

## 许可证 License

MIT，见 [LICENSE](LICENSE)。
