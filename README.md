# 应用下载仓库 · 随身帖 CardWallet / ReadKeep

> 本仓库用于存放自用 Android 应用的发布产物，与代码仓库分离。
> 现有应用：**随身帖 CardWallet**、**ReadKeep**。

## 下载

- **信息卡包 CardWallet 最新版**：[v5.2.0](apk/cardwallet-latest.apk)（APK MD5 `233148d51052c2681dd3e3e5ebd05853`，15.22MB）
- **ReadKeep 最新版**：[v1.0.16](apk/readkeep-latest.apk)
- **历史版本**：见 [apk/](apk/) 目录
- **统一下载页**：[download.html](download.html) / [index.html](index.html)

### ReadKeep

- 离线长文书柜 Android 客户端，正式签名 v1.0.16（versionCode 17，包名 `com.readkeep.app`）
- 主下载：<https://gitee.com/zhongda-st/readkeep/releases/download/v1.0.16/readkeep-v1.0.16.apk>
- 备用直链：<https://tony-zd.github.io/cardwallet-release/apk/readkeep-latest.apk>
- 校验 MD5：`6ce0171f6e439759dd34f57114ab8f2b`
- 源码：<https://gitee.com/zhongda-st/readkeep>（自研部分 MIT，上游 Karakeep AGPL-3.0）

## 文件结构

| 文件/目录 | 说明 |
|---|---|
| `apk/cardwallet-latest.apk` | CardWallet 最新版 APK（始终是最新） |
| `apk/cardwallet-vX.Y.Z.apk` | CardWallet 历史归档 APK |
| `apk/readkeep-latest.apk` | ReadKeep 最新版 APK |
| `apk/readkeep-vX.Y.Z.apk` | ReadKeep 历史归档 APK |
| `CHANGELOG.md` | 版本更新日志（App 内检查更新会读取此文件） |
| `index.html` | 下载引导页（部署到 Gitee Pages / GitHub Pages） |
| `obtainium-badge.png` | Obtainium 徽章（自托管，供下载页一键导入使用） |
| `pay-qrcode.png` | 激活码购买付款码（App 内购买激活码弹窗展示） |
| `promo/` | 推广物料：海报 poster.png（1080×1440）+ 小红书软文 + 二维码与海报源文件 |

## 检查更新机制

App 内「我的 → 检查更新」通过 **Capacitor HttpNative**（原生 HTTP 客户端）直接拉取本仓库的 `CHANGELOG.md`，提取最新版本号与用户对比：

```
https://gitee.com/zhongda-st/cardwallet-release/raw/main/CHANGELOG.md
```

> HttpNative 走原生网络层，**不受 WebView CORS 限制**。
> 公开仓库匿名访问，无需 token。

## Obtainium 自动更新（推荐）

[Obtainium](https://github.com/ImranR98/Obtainium) 直接从 GitHub Releases 安装并更新应用，无需应用商店、无需备案，新版本自动提醒。**本仓库的 GitHub Release 即为它的更新源**：

| 项 | 值 |
|---|---|
| 源地址 | `https://github.com/Tony-zd/cardwallet-release` |
| 版本检测 | Release tag（如 `v5.2.0`），非 draft / 非 prerelease |
| APK 附件 | 每个 Release 附一个 `cardwallet-vX.Y.Z.apk` |
| 包名 | `com.cardwallet.app` |

接入方式：

1. **一键导入**（下载页徽章）：`https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.cardwallet.app%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FTony-zd%2Fcardwallet-release%22%2C%22author%22%3A%22Tony-zd%22%2C%22name%22%3A%22%E4%BF%A1%E6%81%AF%E5%8D%A1%E5%8C%85%22%7D`
2. **手动添加**：Obtainium → 添加应用 → 粘贴源地址
3. **简易深链**：`obtainium://add/https://github.com/Tony-zd/cardwallet-release`

> ⚠️ **每版发版必须同步创建 GitHub Release**（见下方发布流程第 5 步），否则 Obtainium 端检测不到新版本，自动更新会断档。

## 下载源

| 通道 | URL | 备注 |
|---|---|---|
| Gitee Release 附件（主） | https://gitee.com/zhongda-st/cardwallet-release/releases/download/v5.2.0/cardwallet-latest.apk | 国内主通道；gitee.com 域名（重定向至 foruda.gitee.com 附件），不触发域名信誉拦截；**微信 WebView 内会跳微信 OAuth 登录墙**，需在浏览器打开 |
| Gitee Release 下载页 | https://gitee.com/zhongda-st/cardwallet-release/releases/tag/v5.2.0 | 版本说明 + 手动选择全部附件（普通浏览器匿名可看） |
| GitHub Pages 备用 | https://tony-zd.github.io/cardwallet-release/apk/cardwallet-latest.apk | 备用 CDN（无登录，国内时快时慢） |
| GitHub Release（Obtainium 源） | https://github.com/Tony-zd/cardwallet-release/releases/tag/v5.2.0 | 自动更新源，附 `cardwallet-v5.2.0.apk` |
| GitHub Pages | https://tony-zd.github.io/cardwallet-release/ | 备用入口，页面内含全部下载通道 |
| GitHub Raw | https://raw.githubusercontent.com/Tony-zd/cardwallet-release/main/apk/cardwallet-latest.apk | 海外直链，国内访问慢 |
| Gitee Raw | https://gitee.com/zhongda-st/cardwallet-release/raw/main/CHANGELOG.md | CHANGELOG 直链，App 检查更新源 |

> **Gitee 行为备注（2026-10 实测）**：
> - `gitee.com` 域名的 raw/attach 路径对**微信 WebView（UA 含 MicroMessenger）强制跳转微信 OAuth**——微信内扫码会撞登录墙
> - `raw.giteeusercontent.com` 独立域名（路径需带 `/raw/`）虽可直下，但 2026-12 发现被部分安全软件/浏览器信誉库标记为风险域名，点击 APK 直链会出现安全拦截 → **不再用作主下载链**（App 内 `DOWNLOAD_URL_APK` 已于 v2.7.1 切换为 Gitee Release 附件）
> - Gitee 官方规则：公开仓 raw 文件 **>10MB 需认证**，APK 须保持 <10MB（v5.2.0 为 15.22MB，**已超 10MB**：raw 直链需认证，主链必须走 Release 附件 / Pages）
> - jsDelivr（cdn.jsdelivr.net）无登录但国内时快时慢，仅作兜底
> - Gitee Pages（gitee.io 域名）完全无验证，但需实名认证 + 网页端手动开启 + 每次推送后手动点「更新」

## 部署下载页

### Gitee Pages

1. 进入仓库 → 服务 → Gitee Pages
2. 部署分支：`main`，目录：`/`
3. 访问地址：`https://zhongda-st.gitee.io/cardwallet-release/`

### GitHub Pages

1. 进入仓库 → Settings → Pages
2. Source：`Deploy from a branch`，分支 `main` / `root`
3. 访问地址：`https://tony-zd.github.io/cardwallet-release/`

## 新版本发布流程

1. 在代码仓库打包新版 APK
2. 复制 APK 到本仓库 `apk/` 目录，同时覆盖 `cardwallet-latest.apk`
3. 更新 `CHANGELOG.md`，在顶部新增 `## vX.Y.Z — YYYY-MM-DD` 段落
4. 提交并推送到 Gitee 和 GitHub
5. **创建 GitHub Release（Obtainium 更新源，必做）**：tag `vX.Y.Z`、非 draft / 非 prerelease、附 `apk/cardwallet-vX.Y.Z.apk`；否则 Obtainium 端检测不到新版本，自动更新断档
6. **创建 Gitee Release 并上传 APK 附件**（API，约 1 分钟；二维码指向 `cardwallet-latest.apk` 固定路径，无需改动）：
   ```bash
   TOKEN=<gitee token>
   # 建 Release（target_commitish 必填）
   curl -X POST "https://gitee.com/api/v5/repos/zhongda-st/cardwallet-release/releases?access_token=$TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"tag_name":"vX.Y.Z","name":"随身帖 vX.Y.Z","target_commitish":"main","body":"<下载页 Markdown>"}'
   # 上传附件（取上一步返回的 id）
   curl -X POST "https://gitee.com/api/v5/repos/zhongda-st/cardwallet-release/releases/<id>/attach_files?access_token=$TOKEN" \
     -F "file=@apk/cardwallet-latest.apk;type=application/vnd.android.package-archive"
   ```
7. App 检查更新时即时拉取最新 CHANGELOG（GitHub raw 有约 5 分钟缓存）

## 联系反馈

- 邮箱：sunt.flow@gmail.com


> 发布口径：GitHub Pages 根地址（`/`）默认打开 `index.html`，下载页更新时必须 **`download.html` 与 `index.html` 同时更新**（内容保持一致），否则用户看到的还是旧版本。
