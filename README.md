# qtgame-onet

连连看单页游戏：8×6 的盘面摆着 48 块水果，两块同图之间若能在两次转弯内走通（可以绕到盘外那一圈），就连上一起消掉。一局三关，图案逐关变多、时间逐关收紧，第 2 关起有冰冻块要多敲一下才解封。零外部依赖，`src/index.html` 一个文件即整局，浏览器直接打开就能玩。

## 当前状态

| 模块 | 状态 |
|------|------|
| 对局（`src/index.html`） | 可玩：一局三关（12/14/16 种图案、75/60/45 秒，第 2 关起 4/8 块冰冻），两折以内连线、提示 3 次、洗牌 3 次、死锁自动洗牌、3 秒连击加分、末段倒计时提醒（阈值随关卡时长收窄）、合成音效与 BGM（各有开关）、最高分本地保存 |
| 广告 | 提示/洗牌耗尽后可看广告各 +1（每局每种最多 2 次）；时间不足 15 秒时可看广告 +15 秒续时（每局最多 2 次）——按群里「第三关过不去」的反馈加的，改了原来「广告不动时长」的原则，零广告仍可通关。TapTap 包走平台激励视频，官网与本地走 3 秒演示位（照 `qtgame-tycoon` 那套）。广告位服务已提交审核、id 未下，v0.2.3 只发官网演示位，真实广告位待审核通过后补发 TapTap 包 |
| 站点发布 | 已上线 onet.game.quanttide.com：打 tag（`v*`）→ OSS 桶 `qtgame-onet-site` → CDN（见 `.github/workflows/deploy-site.yml`） |
| TapTap 上架 | App 1140579：`V-20261208`、`V-20261208-1`（v0.1.1）已上线；v0.2.0 提审为 `V-20261208-2`，审核中。v0.2.3 只发官网、不出 TapTap 包（广告位审核中）；审核通过并配好 `TAPTAP_REWARDED_AD_UNIT_ID` 后补发。`node scripts/pack-taptap.mjs v0.2.0` 出 H5 包，素材在 `docs/intro/`，打 tag 时 CI 跑规格核对并留存产物 |

## 目录结构

```
qtgame-onet/
├── src/index.html              整局游戏（单文件，零外部依赖）
├── scripts/intro.mjs           图标/宣传图/实机截图/实机录屏生成与规格核对
├── scripts/pack-taptap.mjs     打 TapTap H5 包（根下只有一个 qtgame-onet/ 文件夹）
├── tests/playtest.mjs          玩法试玩器：三个水平的机器人打真游戏，出难度与阻力数字
├── docs/intro/                 TapTap 上架素材（规格见该目录 README）
├── .github/workflows/          deploy-site.yml（打 tag 发站 + 出 TapTap 包）
├── AGENTS.md                   AI 协作约定
└── CHANGELOG.md                变更记录
```

广告位 id 属账号数据，不进仓库：打包 TapTap 时用 `TAPTAP_REWARDED_AD_UNIT_ID` 传入，CI 缺该 secret 直接失败。官网构建保持 `ads:false`，本地双击打开为 3 秒演示位。

## 本地运行

```bash
python3 -m http.server 8080 --directory src
# 打开 http://127.0.0.1:8080/

npm run playtest        # 玩法试玩器：三个水平的机器人打真游戏，详见 tests/README.md
```

## 发布

打 tag 即可：

```bash
git tag v0.2.3 && git push origin v0.2.3
```

CI 把 `src/index.html` 上传为桶根的 `index.html`、刷新 CDN，同时打出 TapTap 包与素材 artifact。

## 上架 TapTap

```bash
npm ci
node scripts/intro.mjs                  # 出图标、宣传图、实机截图与录屏到 docs/intro/
node scripts/intro.mjs check            # 只核对规格
node scripts/pack-taptap.mjs v0.2.0     # 出 qtgame-onet-taptap-v0.2.0.zip
```

包体 zip 根下只有一个 `qtgame-onet/` 文件夹、`index.html` 在第一层——这是平台硬要求，不是随手平铺。
上传与提审走官方 `taptap-cli`，流程见 `data/library/taptap`。
