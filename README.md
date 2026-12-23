# Koreplay-market · Free 插件市场

这是 [Free](https://github.com/fandouniuniune-prog/Koreplay)（Koreplay 的非官方二次开发版本）的**公开插件市场目录**，只存放构建产物，不含源码。

## 在 App 里使用

设置 → 插件管理 → 浏览插件市场 → 顶部「未连接市场 · 点击配置」→ 填入：

```
https://raw.githubusercontent.com/fandouniuniune-prog/Koreplay-market/main/catalog.json
```

国内网络可同时填写「自定义加速前缀」，或把上面地址的 `https://raw.githubusercontent.com` 换成任意可用的 GitHub 反代前缀。

## 内容说明

| 文件 | 说明 |
| --- | --- |
| `catalog.json` | 市场索引（`schemaVersion: 1`），含本体与 11 个插件、各 ABI 版本号、体积与 SHA-256 |
| `Free_Mobile_1.0.0-universal.apk` | 本体 APK（与 Release `v1.0.0` 同一产物） |
| `<id>-<abi>.koreplugin` | 插件包，`id` 为 ui / media3 / ijk / python / node / quickjs / java / demo / zhuiju / nodeprojects / webpages |

所有包均由 `H:\Koreplay` 仓库的 `tools/build-plugin-market.ps1 -FlatUrls` 从同一次 release 构建产物生成，`sha256` 按实际文件计算，宿主下载后会自行校验；签名证书 SHA-256 为 `b25fde7e99748f121df1d8f0d035761c1e6070429a6e2abb127922f87f92d019`。

## 来源与授权

本项目是社区镜像与二次开发，与原开发者（ingriddaleusag-dotcom）无隶属关系。上游代码以 AGPL-3.0 授权，原始版权与许可见主仓 `LICENSE` 与 README 顶部声明。
