# qtgame-onet

连连看单页游戏：8×6 的盘面摆着 48 块水果，两块同图之间若能在两次转弯内走通（可以绕到盘外那一圈），就连上一起消掉；150 秒内清空即胜。零外部依赖，`src/index.html` 一个文件即整局，浏览器直接打开就能玩。

## 当前状态

| 模块 | 状态 |
|------|------|
| 对局（`src/index.html`） | 可玩：两折以内连线、提示 3 次、洗牌 3 次、死锁自动洗牌、3 秒连击加分、150 秒倒计时、最高分本地保存 |
| 站点发布 | push main → OSS + CDN（见 `.github/workflows/deploy-site.yml`，桶与域名待配置） |

## 目录结构

```
qtgame-onet/
├── src/index.html              整局游戏（单文件，零外部依赖）
├── .github/workflows/          deploy-site.yml（push main 发布站点）
├── AGENTS.md                   AI 协作约定
└── CHANGELOG.md                变更记录
```

## 本地运行

```bash
python3 -m http.server 8080 --directory src
# 打开 http://127.0.0.1:8080/
```

## 发布

推到 main 即可，CI 把 `src/index.html` 上传为桶根的 `index.html` 并刷新 CDN。建桶、绑域名、签证书的前置条件写在 workflow 头部注释里，做完才能真发出去。
