# Koreplay-market · Free 插件市场

这是 [Free](https://github.com/fandouniuniune-prog/Koreplay)（Koreplay 的非官方二次开发版本）的**公开插件市场目录**，只存放构建产物，不含源码。

## 在 App 里使用

设置 → 插件管理 → 浏览插件市场 → 顶部「未连接市场 · 点击配置」→ 填入地址，点「保存并连接」。

```
https://raw.githubusercontent.com/fandouniuniune-prog/Koreplay-market/main/catalog.json
```

**只有这一个地址。** 下载线路不用改地址，也不用改前缀：目录里已内置 `mirrors`，连上之后：

- 海外或能直连 GitHub 的环境，线路选「直连（推荐）」；
- 国内网络，先在同一个对话框的「自定义加速前缀」填 `https://gh-proxy.com/`（表头能拉到目录），连上后在「下载线路」里选 **gh-proxy.com** 即可，所有包（含 37 MB 的 Node 运行时）都实测可下。

这样做的原因：地址只写一份，避免出现「前缀化的第二份目录」和用户手输上百字符 URL；也不会因为目录本身已带前缀、又叠加一次前缀而拼成 `gh-proxy.com/https://gh-proxy.com/...` 死链。`gh-proxy.com` 属第三方中转，失效时换个可用镜像，只改 `mirrors` 一处、重新生成目录即可，包不用重打。

## 重新生成

在源码仓 `H:\Koreplay` 里：

```powershell
pwsh tools/make-market-icons.ps1 -Output ..\Koreplay-market\icons
pwsh tools/build-plugin-market.ps1 -FlatUrls `
  -BaseUrl "https://raw.githubusercontent.com/fandouniuniune-prog/Koreplay-market/main/" `
  -IconBase "https://raw.githubusercontent.com/fandouniuniune-prog/Koreplay-market/main/icons/" `
  -Mirrors "gh-proxy.com=https://gh-proxy.com/"
```

`-Mirrors` 可给多条（`名称=前缀`），宿主会把它们列成可选线路。换加速服务时改这一处重跑即可；`-IconBase` 留空则条目不带图标。

## 关于 Git LFS

**本仓不使用 LFS，这是刻意选择。** 实测（2026-12-23）：

| 情况 | 结果 |
| --- | --- |
| LFS 文件走 `raw.githubusercontent.com` | 返回 129 B 的 LFS 指针，不是包体 → 哈希校验必然失败 |
| LFS 文件走 `media.githubusercontent.com/media/...` | 本机直连超时（国内不可用） |
| `gh-proxy.com` + media 地址 | 可用（Range 206），但 4 MB 实测约 175 KB/s，37 MB 包需数分钟 |

也就是说，一旦转 LFS，所有下载地址都得改成 `media.githubusercontent.com`，国内只能靠「代理 + media」中转，速度明显差于现在的 `代理 + raw`。本仓是**纯分发仓**，保持普通文件是为了让 raw 通道能直接取到二进制。仓库体积靠「只保留当前版本」控制，需要压缩历史时再做一次 squash。


## 内容说明

| 文件 | 说明 |
| --- | --- |
| `catalog.json` | 市场索引（`schemaVersion: 1`），含本体与 11 个插件、各 ABI 版本号、体积与 SHA-256，以及内置的 `mirrors` 加速线路 |
| `icons/<id>.png` | 各组件图标，由主仓 `tools/make-market-icons.ps1` 生成 |
| `Free_Mobile_1.0.5-universal.apk` | 本体 APK（与主仓 `v1.0.5` 同一产物；旧版本包见对应 `market-1.0.x` 标签） |
| `<id>-<abi>.koreplugin` | 插件包，`id` 为 ui / media3 / ijk / python / node / quickjs / java / demo / zhuiju / nodeprojects / webpages |

所有包均由 `H:\Koreplay` 仓库的 `tools/build-plugin-market.ps1 -FlatUrls` 从同一次 release 构建产物生成，`sha256` 按实际文件计算，宿主下载后会自行校验；签名证书 SHA-256 为 `b25fde7e99748f121df1d8f0d035761c1e6070429a6e2abb127922f87f92d019`。

## 来源与授权

本项目是社区镜像与二次开发，与原开发者（ingriddaleusag-dotcom）无隶属关系。上游代码以 AGPL-3.0 授权，原始版权与许可见主仓 `LICENSE` 与 README 顶部声明。
