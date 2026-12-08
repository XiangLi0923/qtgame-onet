# 变更记录

## v0.2.1

> 本次只发官网（onet.game.quanttide.com）。广告位服务已提交审核、id 尚未下来，TapTap 包按 CI 硬闸暂不出；审核通过并配好 `TAPTAP_REWARDED_AD_UNIT_ID` 后再补发带真实广告位的 TapTap 包。

### Added

- 看广告换提示/洗牌（照 `qtgame-tycoon` 那套）：提示或洗牌耗尽后，工具栏下方亮起「看广告 +1」，每种资源每局最多换 2 次，封顶防刷；不动三关时长与通关判定，零广告仍可通关。激励视频走 TapTap 容器 `tap.createRewardedVideoAd` 单例，只认 `onClose` 的 `isEnded` 发奖，中途关掉不给；进局先 `load()` 备着，播放失败重试一次，再失败只提示不卡玩法
- 平台开关 `window.QT_FLAGS`：`src/index.html` 默认 `{"ads":false,"adUnitId":""}`，官网与本地双击打开走 3 秒演示位（看完自动 +1，玩法不拦）；`scripts/pack-taptap.mjs` 打包 TapTap 时注入 `{"ads":true,"adUnitId":...}`，id 从 `TAPTAP_REWARDED_AD_UNIT_ID` 读，不进仓库
- CI 硬闸：`deploy-site.yml` 的 taptap job 缺 `secrets.TAPTAP_REWARDED_AD_UNIT_ID` 直接失败（防静默退回演示位少收入），包体自检同时核对 zip 结构、`ads:true` 与广告位 id 都注入

### Changed

- 素材按新界面重出：底部工具栏下多一行广告入口，截图与录屏随之作废重做（`node scripts/intro.mjs`）

## v0.2.0

### Added

- `tests/playtest.mjs` 玩法试玩器：三个水平的机器人（快手/普通/慢手）打真游戏，出通关率、分关通过率、过关余量、每找一对看几眼、冰冻与手误点击、卡盘与资源消耗，末尾按红线给判断，越线退出码 1；`npm run playtest`
- 一局分三关，清空才进下一关，分数跨关保留：第 1 关 12 种图案 75 秒、第 2 关 14 种 60 秒、第 3 关 16 种 45 秒；图案池从 12 种扩到 16 种（补 🍒 🍐 🥑 🫐），48 块仍由「前 a 种各 4 块 + 其余各 2 块」凑出
- 时长按试玩器实测调过一轮（90/80/70 → 75/60/45）：普通档过关余量逐关收到 68% → 57% → 44%，三关通关率 100% → 100% → 67%；末段提醒阈值从固定 20/10 秒改为随关卡时长取 `min(20, 30%)` / `min(10, 15%)`，末关 45 秒不会过半就报警
- 冰冻块：第 2 关 4 块、第 3 关 8 块盖冰，图案照旧可见；第一下只敲冰（碎冰动画 + 冰裂音 +「化冻」飘字），第二下才当普通块用；洗牌后冻着的块数不变、位置重抽
- 关间弹「第 N 关清空」卡，按钮变「继续」；提示与洗牌次数跨关不补不减；三关全清仍按剩余秒数 ×10 折分
- TapTap 提审 `V-20261208-2`：简介改写为三关与冰冻（原「150 秒里清空 24 对」随玩法过期），4 张实机截图与录屏重传，包体 `qtgame-onet-taptap-v0.2.0.zip`

### Fixed

- 洗牌后 `aria-label` 还停在旧图案：读屏与自动化会念错，现已随新图案一起更新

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
