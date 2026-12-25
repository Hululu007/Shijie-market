# Shijie-market · 视界 插件市场

这是 [视界](https://github.com/fandouniuniune-prog/Shijie)（Android 媒体播放器）的**公开插件市场**：仓库里只放 `catalog.json` 与图标，包体一律走本仓的 Release 资产。

## 在 App 里使用

设置 → 插件管理 → 浏览插件市场 → 顶部「未连接市场 · 点击配置」→ 填入地址，点「保存并连接」。

```
https://raw.githubusercontent.com/fandouniuniune-prog/Shijie-market/main/catalog.json
```

**只有这一个地址。** 下载线路不用改地址，也不用改前缀：目录里已内置 `mirrors`，连上之后：

- 海外或能直连 GitHub 的环境，线路选「直连（推荐）」；
- 国内网络，先在同一个对话框的「自定义加速前缀」填 `https://gh-proxy.com/`（表头能拉到目录），连上后在「下载线路」里选 **gh-proxy.com** 即可。

这样做的原因：地址只写一份，避免出现「前缀化的第二份目录」和用户手输上百字符 URL；也不会因为目录本身已带前缀、又叠加一次前缀而拼成 `gh-proxy.com/https://gh-proxy.com/...` 死链。`gh-proxy.com` 属第三方中转，失效时换个可用镜像，只改 `mirrors` 一处、重新生成目录即可，包不用重打。

## 发布形态：catalog 进 git，包进 Release

| 位置 | 内容 |
| --- | --- |
| 仓库 `main` | `catalog.json`、`icons/*.png`、`README.md`、`.gitattributes` |
| 标签 `market-<版本>` 的 Release 资产 | universal APK + 该版本有变化的 `<id>-<abi>.koreplugin` + `versions.json` |

`catalog.json` 里每个包的 `url` 形如：

```
https://github.com/fandouniuniune-prog/Shijie-market/releases/download/market-1.0.9/<文件>
```

为什么改成这样：一版一个 APK 加十几个插件包，如果每版都提交一次，仓库会线性膨胀——本仓曾因此涨到 500 MB（`.git` 里 22 个 `.koreplugin` 合计 153 MB，9 个 17 MB 的 APK 反复提交）。改成 Release 资产后，git 里每版只多几百行 JSON。

旧标签（`market-1.0.3`～`market-1.0.8`）仍是「文件提交在仓库里 + raw 地址」的老形态，**没动过**；对应版本的安装链照旧可用。目录里没升版本的组件，其地址保持在原标签上，不会指向不存在的资产。

`main` 分支上那 22 个 `.koreplugin` 已经用 `git rm --cached` 摘出索引（本地文件仍在，历史与旧标签里的副本也仍在），并由 `.gitignore` 挡住新的提交——否则每次 clone 都要把这 153 MB 下到工作树里。工作流里有一道断言（「守住：只有 catalog.json 进仓库」），除 `catalog.json` 之外只要出现任何改动就直接失败，防止悄悄退回老形态。

## 同步是自愈的，不需要主仓凭据

`.github/workflows/sync-from-main.yml`：

- 每小时三个 tick（`cron: 7,27,47 * * * *`）自己去看主仓有没有新的稳定 Release（`vX.Y.Z`），已同步过的版本直接跳过。GitHub 的 schedule 是尽力而为：实测本仓会出现连续多个整点不投递，所以一个整点留了三枪，任一命中即可，空跑约 15~25 秒且不写任何东西；发版两小时后仍没有 `market-<版本>` 就手动 Run workflow 补一次。
- 也可以手动 **Run workflow**，填一个版本号立即同步；
- 全程用本仓自带的 `GITHUB_TOKEN`（`contents: write`），不依赖任何 PAT。

主仓的 `release.yml` 只负责发 Release（含 `versions.json` 资产），不再推本仓——跨仓写必须把能写本仓的 PAT 存进主仓 secret，不值得。

发布逻辑不在本仓复刻：工作流从主仓**同一个 tag** 取 `tools/publish-market.py` 执行，脚本与产物版本永远配套。

> GitHub 会在仓库连续 60 天没有活动后暂停 schedule。正常发版都有提交，不会触发；真遇到暂停，手动 Run workflow 一次即恢复。

## 内容说明

| 文件 | 说明 |
| --- | --- |
| `catalog.json` | 市场索引（`schemaVersion: 1`），含本体与 11 个插件、各 ABI 版本号、体积与 SHA-256，以及内置的 `mirrors` 加速线路 |
| `icons/<id>.png` | 各组件图标，由主仓 `tools/make-market-icons.ps1` 生成，可重跑 |
| `market-<版本>` Release | 该版的 APK、插件包与 `versions.json` |

所有包的 `sha256` 按实际文件计算，宿主下载后自行校验；插件包签名证书 SHA-256 为 `b25fde7e99748f121df1d8f0d035761c1e6070429a6e2abb127922f87f92d019`，本体 APK 使用发布签名（指纹见主仓 `docs/开发构建与发布.md`）。

## 重新生成目录（人工排查时用）

在源码仓根目录：

```powershell
pwsh tools/make-market-icons.ps1 -Output ..\Shijie-market\icons
```

平时不需要手工动 `catalog.json`：同步工作流调用主仓的 `tools/publish-market.py --release-assets` 改写它。

## 关于 Git LFS

**本仓不使用 LFS，这是刻意选择**（旧标签里的包仍是普通文件）。实测（2026-12-23）：

| 情况 | 结果 |
| --- | --- |
| LFS 文件走 `raw.githubusercontent.com` | 返回 129 B 的 LFS 指针，不是包体 → 哈希校验必然失败 |
| LFS 文件走 `media.githubusercontent.com/media/...` | 本机直连超时（国内不可用） |
| `gh-proxy.com` + media 地址 | 可用（Range 206），但速度明显差于「代理 + raw」 |

新包走 Release 资产，本来就绕开了 raw/LFS 的差别：`releases/download/...` 直接给二进制。

## 来源与授权

本项目以 AGPL-3.0 授权，版权与来源声明见主仓 `LICENSE` 与 `NOTICE`。
