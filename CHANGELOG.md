# 变更记录

## v0.1.1

### Added

- 音效与背景音乐全部 WebAudio 现合成，不引音频文件（TapTap 包只搬 `index.html`，放 mp3 进不了包）：选中、消对（连击升调）、提示、洗牌、胜负；最后 20 秒每秒滴答，跨过 20 秒与 10 秒各两声提醒；BGM 是五声音阶慢琶音循环
- 音效、音乐各一个开关，分别存 `qtgame-onet-muted` / `qtgame-onet-bgm`，刷新与重开都不丢；浏览器不许无交互出声，首次按下屏幕时才建 AudioContext 并起 BGM
- 倒计时末段压迫感：≤20 秒秒数放大转红、进度条脉冲；≤10 秒屏幕四边泛红

### Changed

- 工具栏从 3 个按钮变 5 个：提示 / 洗牌 / 重开 / 音效 / 音乐，字号 14px 收到 13px 以容下五格

## v0.1.0

首版：可玩的一局连连看，官网与 TapTap 两处上线。

### Added

- `src/index.html` 一局连连看：8×6 盘面，12 种水果各 4 块共 24 对，两块同图之间两折以内可连，路径允许绕盘外一圈
- 操作：点两块同图消一对；点不同图或连不通时，选中顺到后点的那块；提示 3 次、洗牌 3 次，盘面无解自动洗牌不收费
- 计分：每对 +100，3 秒内连消每级 +50（单次最多 +200），清空后剩余秒数 ×10 折算
- 150 秒倒计时，归零结束；最高分存 localStorage（键 `qtgame-onet-best`）
- 官网 onet.game.quanttide.com：OSS 桶 `qtgame-onet-site`（私有 + 静态网站托管）→ CDN（私有回源、https_force、TLS1.3、未知路径回 `index.html`）；证书续期脚本一并绑定该域名
- TapTap 上架：`scripts/intro.mjs` 出图标/两张宣传图/实机截图 ×4/实机录屏（内置规格核对，CI 每次跑），`scripts/pack-taptap.mjs` 出 H5 包（zip 根下只有一个 `qtgame-onet/` 文件夹），素材与包体留成 Actions artifact
- 发布改为打 tag（`v*`）触发：官网与 TapTap 包同一条流水线，push main 不再上线

### Fixed

- 连击标签不再长期挂着：3 秒没接着消就退回「得分」
