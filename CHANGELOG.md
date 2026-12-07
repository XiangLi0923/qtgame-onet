# 变更记录

## 未发布

### Added

- 初始化仓库：`src/index.html` 一局连连看（8×6 盘面，12 种水果各 4 块共 24 对，两块同图之间两折以内可连，路径允许绕盘外一圈）
- 操作：点两块同图消一对；点不同图或连不通时，选中顺到后点的那块；提示 3 次、洗牌 3 次，盘面无解自动洗牌不收费
- 计分：每对 +100，3 秒内连消每级 +50（单次最多 +200），清空后剩余秒数 ×10 折算
- 150 秒倒计时，归零结束；最高分存 localStorage（键 `qtgame-onet-best`）
- 发布链路：已上线 onet.game.quanttide.com——OSS 桶 `qtgame-onet-site`（私有 + 静态网站托管）→ CDN（私有回源、https_force、TLS1.3、未知路径回 `index.html`）；录证书续期脚本一并绑定该域名
- TapTap 上架准备：`scripts/intro.mjs` 出图标/两张宣传图/实机截图 ×4/实机录屏（内置规格核对，CI 每次跑），`scripts/pack-taptap.mjs` 出 H5 包（zip 根下只有一个 `qtgame-onet/` 文件夹），素材与包体作为 Actions artifact 留存
- 连击标签修好不再长期挂着：3 秒没接着消就退回「得分」
