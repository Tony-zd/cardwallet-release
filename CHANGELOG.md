# 信息卡包版本日志（CHANGELOG）

> 本文件记录所有正式发布的版本。每次发版前必须更新此文件，并在 app.js 的 `openChangelog()` 函数中同步更新用户可见的更新日志。

---

## v5.2.0 — 2026-12-26

> 四项：**身份证正反面并入顶部拍照识别并自动分面**、**识别后的照片支持预览与旋转裁剪**、**裁剪结果贯穿详情与 PDF 导出**、**发布仓根下载页 `index.html` 没跟着更新**。versionCode 141 / sw v3.70.0。

### 1. 身份证正反面 → 顶部拍照识别（自动分面）

- 新建页不再有「字段里的反面拍照位」：所有拍照入口统一在顶部快录条 / 照片区占位；身份证在照片区显示「正面 / 反面」两格，缺哪面哪面是虚线占位，点它去拍。
- **自动分面**：`baiduIdCardOCR` 改为正、反两面都试（先正面、认不出再反面），返回带 `side` 的结构化结果；纯文本兜底（通用识别 / 本地 Tesseract）用 `detectSideOfIdCard` 按「签发机关 / 有效期限 → 反面、公民身份号码 / 住址 → 正面」判断；照片按识别结果放进 `photo`（正面）或 `photoBack`（反面），toast 写明「已放进身份证正面/反面」，快录条来源行也标出正反面。
- 其它卡片类型仍只有一格原图（固定正面）；编辑态同样使用新的照片区。
- 删掉 `baiduIdCardBackOCR`（不再需要单独的反面接口）。

### 2. 照片区（新建 / 编辑共用）：预览 + 裁剪

- 识别后的原图以缩略图展示（身份证两格并排，带「正面 / 反面」角标）；点图看大图（`openPhotoViewer`），右下角「裁剪」与「×」。
- **裁剪进入表单**：`openCropEditor(card, side, opts)` 支持草稿对象 —— 新建/编辑页点「裁剪」打开原旋转裁剪器（旋转 / 翻转 / 自动裁边 / 拖框），确认后写回草稿的 `photoCorrected` / `photoBackCorrected`；草稿模式 `save:false`，由 `onDone` 回表单并提示「已裁剪，导出 PDF 会用裁剪后的图片」。详情页行为不变（仍 `save()` + `renderDetail()`）。
- 样式新增 `.ph-area / .ph-tile / .ph-empty / .ph-op`（全部走设计令牌，过六项样式门禁），删除旧 `.photo-slot` 表单内拍照位。

### 3. 裁剪贯穿详情 / PDF，删图不残留

- 详情图、PDF 导出（`exportCardPdf` / 水印导出）本就优先取 `photoCorrected || photoBackCorrected`；本轮补齐来源端：裁剪可发生在表单里、且随卡保存。
- 修两处残留：删除某面照片时**连带删除该面裁剪结果**；保存编辑时若照片已被删，同步清掉 `photoCorrected / photoBackCorrected`（避免「删了图但 PDF 还导出旧裁剪图」）。换新照片识别时也会清掉该面旧裁剪。

### 4. 下载页没更新：根地址是 `index.html`，此前只更新了 `download.html`

- 发布仓同时有 `index.html`（GitHub Pages 根地址 `/` 默认打开）与 `download.html`，上一版只更新了后者，`index.html` 还停在 v5.0.1（甚至旧名「随身帖」）。
- 已把 `index.html` 与 `download.html` 对齐（标题 / 版本号 / 下载链接 / MD5 / SHA-256 / 更新说明），并更新发布仓 `README.md` 里的版本号与链接。

### 验证

- `tests/run_all.py` **101 / 101**（新增 v5.2 四条）；`now-rules` 192；六项样式门禁 + 样式新鲜度；PWA 冒烟 19/19。
- 手机端 UI 自动化（Edge headless + CDP，390×844，Capacitor mock）：新增 D26–D33 —— 身份证两格占位、反面自动落格与字段回填、正面回填、表单内裁剪打开/确认/缩略图替换、保存后 `photo + photoBack + photoBackCorrected` 落盘。
- 未在真机验证：真机拍身份证时正反面识别命中率（百度 `idcard` 两面请求的耗时约翻倍）、裁剪框在表单弹层里的手感。

---

## v5.1.0 — 2026-12-26

> 四项：**新增卡片改成方案 B「表单即家 + 顶部快录条」**（手动 / 粘贴 / 拍照三入口，不再先选模式）、**防截屏开关关闭后仍不能截屏**、**OCR 百度主链路与本地降级双双失效**、**桌面小组件玻璃重做为半透明白玻璃**。versionCode 140 / sw v3.69.0。

### 1. 新增卡片：方案 B「表单即家 + 顶部快录条」

- 进「添加」**直接就是表单**，不再有「先选哪种方式」的模式选择。表单顶部只加一行 46px 的「快录条」：
  - 剪贴板里有**像卡片内容的文字**（能判出类型或含 6 位以上数字）→ 顶成主推卡「识别刚复制的文字」+ 卡号/证号预览，右侧保留 46px 相机方钮；
  - 剪贴板为空或不像卡片内容 → 退成两个等权按钮「粘贴识别 / 拍照识别」；
  - 识别完 → 变绿色「已识别 N 项，已填入表单 · 撤销」，本次填入的字段淡绿底 + 右侧「识别」小标，仍可直接改。
- **粘贴识别**：展开虚线粘贴框（写明「只在本机解析，不会上传」）或直接读剪贴板；纯文本走与 OCR 同一套字段解析（`fillFormFromOCR`），并新增 **`detectKindFromText` 按内容自动判类型**（银行卡 / 信用卡 / 身份证 / 驾驶证 / 护照…），撤销时连同类型一起还原。
- **拍照识别**：相机方钮 / 「拍照识别」弹底部面板选「拍照 / 从相册选择」（复用现有 `openActionSheet` 与 `startOCR`，不新增相机能力）；识别结果同样进「已识别 N 项」条并给撤销机会。
- 新建态表单里**去掉重复的前置「卡片原图」拍照位**（入口已收进快录条）；身份证反面拍照位保留；编辑态保持原样不动。
- 新增 `detectBankName`（26 家常见发卡行）补上粘贴/通用识别文本缺的「发卡银行」字段。
- 断言语义：`quickRowHTML / quickReadClipboard / recognizePastedText / quickUndo / quickHostHTML / quickFilledKeys`；样式 `.qr-*` / `.field-qk` / `.f-qk-tag`；新增 `--ok-on-soft` 令牌（深色主题覆盖）。

### 2. 防截屏开关关闭后仍不能截屏（根因：窗口操作不在主线程）

- 根因：`SecurityPlugin.setScreenSecurityCheck` 由 Capacitor 调度在**后台线程**（`CapacitorPlugins` HandlerThread），`Window.addFlags/clearFlags` 在后台线程抛 `CalledFromWrongThreadException` 又被 `catch` 吞掉。开启靠 `MainActivity.onCreate`（主线程）生效，**关闭永远不生效**。
- 修复：`SecurityPlugin.applyScreenSecurity` 统一切主线程（已在主线程则直接执行，否则 `activity.runOnUiThread`）；并记日志 `CW-Security`。

### 3. OCR：百度主链路 + 本地降级都失效（三个独立根因）

- **百度（中转）413**：CloudBase HTTP 触发器请求体上限实测 **102400 字节**，而手机照片压到 1280px@0.85 仍有 300~800KB（base64 再 +33%）→ 必然 413 `EXCEED_MAX_PAYLOAD_SIZE`。新增 `imageToBase64UnderBudget(file, 96000)`：按 1280→480px、0.7→0.26 逐档重压直到装得下（实测 23KB 的卡片图 accurate_basic/bankcard 均可正常出结果）。中转 413 / 400 给出明确文案（不再静默变「百度失败」）。
- **本地降级两个引擎都从 `cdn.jsdelivr.net` 动态加载**，该 CDN 不可达时 PaddleOCR 与 Tesseract 同时失败（实测 `cdn.jsdelivr.net` 直连失败、unpkg 正常）→ 现在**把 Tesseract.js 随包内置**：`vendor/tesseract/{tesseract.min.js, worker.min.js, tesseract-core-simd-lstm.wasm.js, lang/chi_sim.traineddata}`（约 6.5MB；语料用未压缩 `.traineddata` + `gzip:false`——Android 打包会吃掉 `.gz` 后缀导致 404），`vendor/tesseract/` 加载本地引擎、worker 复用、离线可用；删掉 PaddleOCR 的 CDN 动态 import。
- **结构化接口假成功**：中转 400（如驾驶证 `driver_license` 不在白名单 → `path_not_allowed`）时 `baiduDriverLicenseOCR` 读不到 `error_code` 就当成功返回空对象 → 「提示识别完成但什么都没填」。新增 `hasAnyStructuredValue` 校验 + 百度结构化失败**先换百度通用文字识别再试一次**（`isBaiduFatal` 排除限额/未部署/图片过大），仍失败才降级本地；云函数白名单补 `driver_license`（**需重新部署 `cw-ocr-proxy` 才生效**）。
- 本地 Tesseract 中文输出会夹空格（「持 卡 人」），`localOCR` 收拢汉字间空白后再走原有正则。

### 4. 桌面小组件「玻璃」重做为半透明白玻璃

- 旧实现是**不透明**的：白化底色 + 壁纸柔光后，再按平均亮度压最多 80% 墨色遮罩把亮度压到 0.24 → 桌面上永远是一块深灰板，透不出壁纸。  
- 现在：`GlassBackdrop` 产出**带 alpha 的位图**（白底 alpha 0.46~0.80 随不透明度档位）+ 壁纸三色柔光（先与白混合再低 alpha）+ 顶部弧光 + 底部极淡冷影 + 1dp 内描边高光 + 圆角遮罩；文字几何改**深色墨**（`CwPalette` glass 档：ink `#14171C`、accent `#2563EB`、圆角 24dp），亮/暗壁纸下深墨对比度均可读；底图生成失败时兜底底色也改为半透明白（不再退回深色板）。

### 验证

- `tests/run_all.py` **97 / 97**（新增 v5.1 六条）、`now-rules` 192；六项样式门禁 + 样式新鲜度；Web 自检 18 + 10。
- 手机端 UI 自动化（Edge headless + CDP，390×844，Capacitor mock）：**146 / 146**，含新增快录条 8 条（剪贴板主推 / 粘贴识别 / 自动判类型 / 撤销还原类型 / 空态 / 粘贴框）。
- OCR 实测：中转小图 `general_basic` 正常返回 4 行文本（含「6214830012345678」）；内置 Tesseract 在本地 http 服务下识别测试卡图输出「招商银行 储蓄卡 / 6214 8300 1234 5678 / 持卡人 ZHANG MING / 有效期 09/29」。
- 未在真机验证：真机桌面玻璃观感与对比度、Tesseract 在真机 WebView（Android System WebView）下的 WASM 首次加载耗时、剪贴板前台读取在各厂商 ROM 的表现。

---

## v5.0.1 — 2026-12-26

> 三项修复：**应用名回到「信息卡包」**（版本已回退，不再叫随身帖）、**设置页配置项下拉不再透明/不遮挡**、**本地加密失败提示与数据保护**。versionCode 139 / sw v3.68.1。

### 1. 应用名回到「信息卡包」

- Android `app_name` / `title_activity_main` / 三款小组件标签（信息卡包 · 顺手三张 / 顺手一张 / 快捷条）、小组件头部落款、桌面标签。
- PWA `index.html` 标题（信息卡包 · CardWallet）、`apple-mobile-web-app-title`、description、`manifest.json` name / short_name、`capacitor.config.json` appName。
- 随包法律文档 `legal/*.html` 与 `06-在线法律文档/`（标题与正文统一为「信息卡包」）；Web 端标题 / 服务提示；下载页；README 与当前文档；设计稿 `v5-B-随身帖.html` 一并改名。
- 历史 CHANGELOG 条目保留原样（记录当时的改名事实）；本轮之后产品名统一为**信息卡包**。

### 2. 设置页配置项下拉（主题 / 默认排序 / 提前提醒天数 / 每日提醒时间 / 组件样式 / 组件明暗）

- **不再透明**：下拉面板底色由 `var(--surface)`（玻璃半透明 0.74）改为 `var(--input-bg)`——浅色纯白、深色 `#1c212a`、暖纸 / 深夜各自实色，下面设置项的文字不再透出来。
- **不再遮挡 / 不被裁剪**：
  - 设置页行内下拉（`.dd-inline`）面板改为**右对齐向左侧展开、最小宽度 176px**（原 120px 太窄，长文案挤成两行并压住文字）；
  - 打开下拉时给所在 `.menu-list` 加 `dd-open-host`（`position: relative; z-index: 30`），面板从所在列表抬到同级之上——此前 `.menu-list` 因 `backdrop-filter` 自成层叠上下文，打开较早设置组的下拉会被后面设置组盖住；
  - 关闭（选值 / 点外部 / 再点按钮）时统一清理该 class。
- 首页分类筛选下拉复用同一面板样式，随之一并不透明。

### 3. 本地加密「总是提示失败」修复 + 数据保护

- **根因**：v3.22 给新建的 Keystore 密钥加了 `setUnlockedDeviceRequired(true)`，个别 ROM 生成/使用这种密钥会抛异常；旧密钥条目损坏或为空时也会一直失败 → `isAvailable` 恒为 false → v5 的 fail-closed 让每次保存都弹「本机加密不可用，数据未保存」。
- **原生 `CryptoPlugin`**：
  - 旧密钥读不出 / 条目为空时**删除并重建**，不再永久失败；
  - 先按 `setUnlockedDeviceRequired(true)` 生成，**失败自动降级**为普通硬件密钥重试；
  - `isAvailable` 改为做一次真实加解密校验（早暴露不可用密钥），失败时清缓存并重建后再判。
- **前端**：
  - 新增 `isNativeApp()` 区分原生 App 与纯浏览器 PWA：**浏览器没有 Keystore，沿用 v2.6 明文存储、不再每次保存弹错**；原生端保持 fail-closed 绝不落明文；
  - `checkCrypto()` 首次失败等 260ms 重试一次（规避首帧桥未就绪）；`encryptData` 在原生端失败前现场再确认 `isAvailable`；
  - 提示文案改为「本机安全存储暂不可用，本次数据未保存，请重启应用后重试」，8 秒节流；
  - **数据保护**：`decryptData` 在密钥不可用时不再把 ENC1 密文当明文残片返回（旧逻辑会让卡片列表变空，再保存就覆盖旧数据）；读不出密文时置 `state.cryptoBlocked`，启动提示并**禁止 `save()` / `saveSettings()` 写入**，旧密文原样保留。
- 验证（UI 自动化新增 4 条）：浏览器无插件→明文正常存、不弹错、重载仍在；原生加密不可用→启动提示新文案、保存被拦截存储不变；密文+密钥不可用→不显示乱数据、旧密文原样保留、尝试新增也不覆盖。

### 4. 验证与发布

- 回归：`tests/run_all.py` **91**（新增 v5.0.1 五条）/ `now-rules` 192 / 六项样式门禁 / Web 自检 18/18 + 10/10。
- 浏览器 UI 自动化（手机视口 390×844 + 原生桥模拟）：`.scratch/pwa-v5-ui-auto.cjs` **138/138**（原 131 条 + 下拉四主题 1 条 + 加密三分支 6 条；含 6 个设置下拉 × 4 主题的「不透明 / 不出屏 / 不被遮挡」逐项断言与截图）。
- APK：**139 / 5.0.1 / sw v3.68.1**；11,978,115 字节，MD5 `6ea1bb827f76d759eaa36a47bf1154b5`，SHA-256 `8bdaf298c663da197bfa3d50cd6418f777b59e5c3e72adc206af43a9617d9057`，签名证书不变 `25191dce…8ab313`（可直接覆盖 v3.36~v5.0.0）；应用标签 `信息卡包`；APK 内 `assets/public` 与源码 MD5 一致。
- **顺带修构建脚本**：`build-apk.sh` 第 0 步原用 `rm -rf res` 同步资源，被沙箱 safe-delete 拦截导致 res 未同步（APK 仍是旧应用名）→ 改为 `cp -r` 覆盖拷贝，并同步 `assets/capacitor.config.json`。

---

## v5.0.0 — 2026-12-26

> **功能页面再向前回退到「此刻」之前 —— v2.6.0（aec330b，versionCode 92）**。取消「此刻」首屏、粘贴即记、环境光视觉与 v2.9「一屏一个黑」重设计；恢复 v2.6 的信息列表 / 详情 / 添加编辑 / 自定义类型与字段 / 标签 / 照片与裁剪 / 到期提醒 / PDF 导出 / 图片水印 / OCR 设置 / 坚果云备份 / 多主题等全部页面。在 v2.6 基线上继续保留并接入：**长按 App 快捷方式、桌面小组件、Web 端（v3.38）、蓝白玻璃皮肤、安全加固、法律文档、检查更新、零依赖 PDF、加密备份携带坚果云配置**。versionCode 138 / sw v3.68.0。

### 1. 回退基线与范围

- `01-PWA应用源码/{app.js,index.html,sw.js,styles-src,styles.css}` 恢复到 `0e98465`（与 v2.6.0 · aec330b 前端完全一致；该提交只在其上补了 `tests/run_all.py` 与构建脚本，无 UI 变化）。
- 移除 App 内的「此刻」相关能力：此刻首屏（`now-home` / 主角卡 / 备选行 / 此刻推荐设置）、粘贴即记（`nowPasteTab` / 粘贴面板 / 剪贴板角标）、now-rules.js 加载（`now-rules.js` 文件保留：Web 端的剪贴板/文本识别仍引用，`tests/now-rules.test.cjs` 192 条继续有效）。
- 恢复 v2.6 的页面与交互：首页信息列表（分类 / 标签 / 搜索 / 排序 / 统一信息卡 ucrad）、详情、添加 / 编辑（类型瓦片 + 字段表单 + 照片 / 旋转裁剪）、我的、设置（隐私与安全 / 卡片类型 / 显示设置 / 识别设置 / 法律与关于）、自定义类型管理与字段编辑、到期提醒页与通知、工具（PDF 导出 / 图片水印 / OCR 设置）、数据（导出备份 / 导入合并与替换 / 坚果云配置与备份恢复 / 清空数据）、法律与关于、帮助 / 反馈 / 更新日志。
- 恢复 v2.6 的测试基线 `tests/run_all.py`（81 条），按当前原生与集成情况适配后补 v5 组共 **87 条**。

### 2. 在 v2.6 基线上保留 / 接入的 v3.x 能力

- **长按快捷方式**：`shortcuts.xml` 四项与 `MainActivity` 路由原样保留；旧 app.js 新增 `runRoute`（scan → 添加页并拉起相机 / paste、compose → 添加页 / library → 首页列表 / card:<id> → 详情）与 `__cwOnRouteAvailable`、`__cwOnAppBackground / __cwOnAppForeground`（回前台补锁屏、同步组件与检查提醒）。
- **桌面小组件**：原生 `WidgetPlugin / WidgetStore / Glance 三款组件` 保留；旧 app.js 新增 `syncWidgetSnapshot / consumeWidgetCopies / pullPendingRoute`，`save()` 与启动时推送快照（钉住优先 → 最近使用，最多 12 条；`style / theme / opacity / pinEnabled`），组件抄写次数回传计入 `copyCount`；设置新增「桌面小组件」分组（墨条 / 玻璃 / 纸白 / 夜墨 + 跟随系统 / 浅色 / 深色），下拉变更即时刷新快照。
- **Web 端（v3.38）**：原样保留——只留本地服务入口、账号卡显示所属平台、新建不预置类型（按粘贴内容自动判断）、编辑居中弹框、导出 PDF（实际照片 A4 画布预览）与图片水印（仅限有存图卡片）、顶区紧凑；与 App 共用 ENC2 备份格式。
- **蓝白玻璃皮肤**：`tokens.css` 层换成晴空蓝白（浅色 `--sky-bg #f2f5fa` / 主色 `--sky-accent #2563eb` / 文字 `#101828·#475467·#667085` / 线 `#e4e7ec`；深色 `--night-bg #0f1115` / `#171a21` / 主色 `#6e97ff`），玻璃填充 `rgba(255,255,255,.74)`、蓝灰描边投影与蓝色光斑；暖纸 / 深夜两套主题保留；`index.html` 首帧主题引导读 `cardwallet.appearance.v1`，`applyTheme()` 回写 `ThemePlugin` 与 `theme-color`。
- **安全加固**：删除内置百度 OCR 密钥（未自备密钥一律走 CloudBase 中转 `cw-ocr-proxy`，`X-CW-Device` 匿名限流）、移除硬编码激活 / 开发者密码、本地加密改 fail-closed（加密不可用不再落明文）、设置新增「防截屏」开关并调用 `SecurityPlugin`、剪贴板复制优先走原生 `Clipboard.writeText`（敏感标记 + 60 秒自动清空）、ENC2 迭代 210000（解密兼容 100000）与新建备份口令至少 10 位。
- **法律文档**：隐私政策 / 用户协议 / SDK 清单改为随包 `legal/*.html` 的 iframe 覆盖层，`?theme=` 跟随深浅主题。
- **检查更新**：`UPDATE_APIS`（Gitee 主源 + GitHub 备源）+ 原生 `AppInfo.openUrl` 外部浏览器打开 + 「打不开？去下载页」回退（替换 v2.6 的 CHANGELOG 四源抓取）。
- **PDF 零依赖**：`exportCardPdf` 改手写单页 A4 PDF（JPEG `DCTDecode`，与 v3.36 同一套），不再联网加载 jsPDF；预览弹窗与 300dpi A4 排版保持 v2.6 形态。
- **加密备份携带坚果云配置**：`buildBackupForEncryption`（ENCW 加密导出与云端 ENC2 备份共用）保留 `settings.cloud`，导入 / 云端恢复写回本地并提示「将恢复坚果云配置」；明文普通导出仍剔除 cloud 与密钥；替换导入时若备份不含云配置则保留本机现有配置。
- **清空本机数据**：保留 v2.6 原有「清空所有数据」。

### 3. 验证与发布

- 回归：`tests/run_all.py` **87**（恢复 v2.6 的 81 条并补 v5 13 条）/ `now-rules` 192 / 六项样式门禁 / Web 自检 18/18 + 10/10。
- 浏览器冒烟：`.scratch/pwa-v5-smoke.cjs` **19/19** 零异常（首页信息列表渲染 / 蓝白皮肤与背景色 / 防截屏下发 / 组件快照 / 路由 card: / 组件抄写回传 / 设置页全量 + 防截屏开关 + 组件样式与明暗切换 / 法律 iframe / 检查更新 GitHub 回退 + 原生外链 / 详情 PDF 预览与导出校验 `%PDF-1.4` / 新增卡片流程）；`.scratch/web-v338-smoke.cjs` **21/21**。
- APK：**138 / 5.0.0 / sw v3.68.0**；11,977,004 字节，MD5 `0a3ccdfb8558dc734e0c158b6de06eaf`，SHA-256 `24c0951d65000158c38e6f77c6149cdedd240b3165ac41826e463c705893de88`，签名证书不变 `25191dce…8ab313`（可直接覆盖 v3.36/v3.37/v4.0.0）；权限与 v4.0.0 一致；APK 内 `assets/public` 与源码 MD5 一致。
- **未做 / 待真机**：真机小组件渲染与点击、快捷方式落点、提醒闹钟与通知点击、坚果云实网、OCR 中转；旧版 4 位应用锁保留；旧版内联隐私 / 帮助 HTML 保留作兜底（入口已改走 `legal/*.html`）。

---

## v4.0.0 — 2026-12-26

> **回到大改版之前的功能页面（v2.9.0 · 9d72a9d）**，在旧版基础上保留：**长按 App 快捷方式**、**桌面小组件**、**Web 端（含 v3.38 的自动识别 / 弹框编辑 / 导出 PDF / 图片水印 / 顶区紧凑）**，并把当前 **蓝白玻璃皮肤** 套到旧页面；安全加固、法律文档、检查更新、清空本机数据等 v3.x 能力继续保留。versionCode 137 / sw v3.67.0。

### 1. 为什么回退

v3.0.0（B1 交互重写）移除了大量既有功能，之后 v3.36 / v3.37 分批回补（提醒 / PDF / 水印 / 照片 / 标签 / 自定义类型 / 导入替换 / OCR 配置 / 裁剪），仍然是逐项修补、来回调整。本次直接以 v2.9.0 的全部功能页面为基线，一次性恢复完整能力，避免继续「打补丁」。

### 2. 恢复的 v2.9 功能页面（全部旧功能）

- **此刻首屏**（一屏一个黑 → 现为蓝白皮肤）：主角卡 + 备选行 + 「看全部 N 张」+ 此刻推荐设置（开关 / 剪贴板同意 / 首屏模式 / 眼睛时长 / 背景光 / 本地统计）。
- **全帖 / 详情 / 添加 / 编辑**：13 类内置类型 + 自定义类型管理（拖拽排序、图标、到期字段、自定义字段）、标签、卡片级附加字段、正反面照片与旋转裁剪、复制全部、置顶、批量管理。
- **提醒**：到期提醒页、提前天数 / 每日时间、系统通知、开机自愈、通知点击直达。
- **工具**：PDF 导出（A4 排版 + 水印预览）、图片加水印、OCR 识别设置（自有密钥 / 清空）。
- **数据**：导出备份（内置加密 / 明文）、导入（合并 / 替换全部）、坚果云备份 / 恢复与配置、清空所有数据。
- **我的 / 设置**：多主题（浅色 / 深色 / 暖纸 / 深夜 / 跟随系统）、字体三档、排序、隐私与安全、类型管理、法律与关于、帮助 / 反馈。

### 3. 保留与整合的 v3.x 能力

- **桌面小组件（v3.6 / v3.12 / v3.19 / v3.24）**：原生 `WidgetPlugin / WidgetStore / WidgetRenderer`（Glance 三款组件 + 玻璃 / 墨条 / 纸白 / 夜墨四样式）全部保留；旧 app.js 新增 `syncWidgetSnapshot / consumeWidgetCopies / pullPendingRoute`，`save()` 与启动时推送快照（钉住优先 → 最近使用，最多 12 条）、组件抄写次数回传计入 `copyCount`。
- **长按快捷方式（v3.6 / v3.8）**：`shortcuts.xml` 四项与 `MainActivity` 路由保留；旧 app.js 新增 `runRoute`（scan → 添加页并拉起相机 / paste → 此刻粘贴面板 / compose → 添加页 / library → 首页全帖 / card:<id> → 详情）与 `window.__cwOnRouteAvailable`、`__cwOnAppBackground / __cwOnAppForeground`（回前台补锁屏、同步组件与通知）。
- **Web 端（v3.28 ~ v3.38）**：本分支已提交的 v3.38 改动原样保留——只保留本地服务入口、账号显示所属平台、新建不预置类型按内容自动判断、编辑居中弹框、导出 PDF（实际照片 A4 画布）与图片水印（仅限有存图卡片）、顶区紧凑；与 App 共用 ENC2 备份格式。
- **安全加固（继续保留）**：移除内置百度 OCR 密钥与硬编码激活 / 开发者密钥，OCR 未自备密钥时走 CloudBase 中转（`cw-ocr-proxy`）；本地加密改 fail-closed（加密不可用绝不落明文）；设置新增「防截屏」开关并调用 `SecurityPlugin`；剪贴板原生写入自带 `EXTRA_IS_SENSITIVE` 与 60 秒自动清空；HttpNative 域名白名单沿用；加密备份改用 PBKDF2 210000（解密兼容旧 100000），新建备份口令至少 10 位。
- **法律文档（继续保留）**：设置 / 我的 → 隐私与协议改为随包 `legal/*.html` 的 iframe 覆盖层（跟随深浅主题，`?theme=`）；隐私政策 / 用户协议 / SDK 清单与 06 文档同步（2026-12-26 版）。
- **检查更新（继续保留并改进）**：`UPDATE_APIS` Gitee 主源 + GitHub 备源（`api.github.com` 已在原生白名单）+ 下载页回退；下载走原生 `AppInfo.openUrl` 打开系统浏览器；替换旧版 CHANGELOG 四源抓取。
- **PDF 零依赖**：旧版导出通过联网加载 jsPDF；现改为手写单页 A4 PDF（JPEG `DCTDecode`，与 v3.36 同一套），离线可用、不再访问 jsdelivr。
- **备份携带坚果云配置**：ENC2 加密备份（云端 / 内置密钥导出）保留坚果云账号与应用密码，导入 / 云端恢复时写回本地（提示「将恢复坚果云配置」）；明文普通导出仍剔除 cloud 与所有密钥。
- **清空本机数据**：旧版「清空所有数据」保留。

### 4. 蓝白玻璃皮肤

- `styles-src/tokens.css` 浅色改为晴空蓝白（`--bg #f2f5fa` / 主色 `--action #2563eb` / 文字 `#101828·#475467·#667085` / 线 `#e4e7ec`），深色改为 `#0f1115 / #171a21 / #6e97ff`；玻璃填充、描边、模糊、蓝色光斑沿用旧版玻璃态结构；暖纸 / 深夜两套主题保留。
- `index.html` 新增首帧主题引导（读 `cardwallet.appearance.v1`，同步 `data-theme` / 根背景色）；`applyTheme()` 回写原生 `ThemePlugin` 并同步 `theme-color`。
- 法律覆盖层与检查更新说明新增样式全部走令牌，六项样式门禁通过。

### 5. 验证与发布

- 回归：`tests/run_all.py` **166**（恢复 v2.9 的 153 条并补 v4 十三条：版本四件套 / 旧功能页在位 / 小组件桥接 / 快捷方式路由 / 设置项 / 安全 / 法律 / 检查更新 / 零依赖 PDF / 备份 / 皮肤 / Web 保留）/ `now-rules` 192 / 六项样式门禁 / Web 自检 18/18 + 10/10。
- 浏览器冒烟：`.scratch/pwa-v4-smoke.cjs` **19/19** 零异常（首页此刻渲染 / 蓝白主色 / 防截屏下发 / 组件快照 / 路由 card: / 组件抄写回传 / 设置页全量 + 防截屏开关 + 组件样式与明暗切换 / 法律 iframe / 检查更新 GitHub 回退 + 原生外链 / 详情 PDF 预览与导出（校验 `%PDF-1.4`）/ 新增卡片流程）；`.scratch/web-v338-smoke.cjs` **21/21**。
- APK：**137 / 4.0.0 / sw v3.67.0**；12,002,823 字节，MD5 `72d12f2d00442f95d9940f3a0f71a2f1`，SHA-256 `c03f144c9792315ea211b2c3ffd2e0177d910bb5565f73ccabfe0e1699634466`，签名证书不变 `25191dce…8ab313`（可直接覆盖 v3.36/v3.37 安装）；APK 内 `assets/public` 与源码 MD5 一致。
- **未做 / 待真机**：真机小组件渲染与点击、快捷方式落点、提醒闹钟与通知点击、坚果云实网同步、OCR 中转、SmartCropper 真机；**旧版 4 位应用锁保留**（未改为 6 位键盘，但有 5 次错锁 5 分钟与 PBKDF2 哈希）；旧版内联帮助 / 隐私 HTML 函数保留作兜底（入口已改走 legal/*.html）。

---

## v3.37.0 — 2026-12-26

> 第 2 批功能恢复 + 11 项用户反馈修复：卡片照片附件（B-12）、PDF / 图片水印改为「实际照片版」且仅限已存照片、标签与按标签筛选（B-11）、自定义类型与附加字段（B-10）、导入「替换全部」（B-08）、OCR 配置入口（B-05）、智能裁剪（B-04）；删除字体大小设置、坚果云配置页重排、加密备份携带坚果云配置（重装恢复后可继续同步）、检查更新双源 + 原生外部打开、法律文档深色主题、Web 端收敛为单入口并显示账号所属平台。断言 250 / 259；PWA 冒烟 43/43、Web 冒烟 8/8。

### 1. 卡片照片附件（B-12）

- 编辑页新增「卡片照片」区：正面 / 背面两格，可添加、换一张、删掉；选图后本机压缩（最长边 1200 / JPEG 0.8）写入编辑草稿，点「存好」才落盘，随卡片一起 AES-256-GCM 加密存储（单张 ≤3MB 上限）。
- 阅读页照片卡改为**任意类型只要存了照片就显示**（正 / 背面缩略图，点开大图）；「··· 更多」新增「加照片」入口。
- **PDF 导出改为实际照片版**：`buildCardCanvas` 异步加载卡片照片，A4 200dpi（1654×2339）白底排版（页眉 / 类型行 / 正面大图 / 有背面则上下排 / 斜向水印 / 页脚）；导出弹层预览直接显示这张画布缩略图（`#pdfPrevImg`），改水印即时重绘；PDF 仍为零依赖手写单页 JPEG PDF（DCTDecode）。
- **PDF 与图片水印只对存了照片的卡片开放**：没有照片时「··· 更多」不出现这两项；`openPdfDialog / exportCardPdf / openWatermarkDialog` 内部再做一次无图拦截。
- **图片水印改为用卡片存的照片**：不再临时选图；两张照片时可切换正面 / 背面，实时预览后存相册（Gallery，PNG）。

### 2. 标签（B-11）

- 编辑页新增「标签」输入（逗号 / 空格分隔，最多 8 个、每个 ≤12 字）；阅读页显示标签 chips。
- 全帖筛选条追加 `#标签` chips（最多 12 个，实时从卡片推导）；`cardHay` 纳入标签，搜索可命中标签。

### 3. 自定义类型与附加字段（B-10）

- 设置新增「卡片与识别 → 自定义类型」：弹层列表 + 编辑（名称、图标、字段增删、≤20 个类型 / 每类 ≤24 字段、删类型二次确认，旧卡片保留不丢）；建好后出现在「改类型」与写一条类型条。
- 编辑页新增「附加字段」（`xfields`，最多 12 个，键 `xf_*`）：可加字段名 + 内容、可删；阅读页字段卡、抄全部、搜索、PDF/筛选字段定义均包含附加字段。
- `applyEditDraft` 同步落回 tags / photo / photoBack / xfields；改类型时保留这些元数据。

### 4. 导入「替换全部」（B-08）

- 导入（文件 / 坚果云云端恢复）解密后先选模式：**合并导入**（保留现有 + 4 秒撤销）/ **替换全部**（二次确认：显示现有张数、可 4 秒撤销、提示先导出备份）；替换会关闭已不存在的阅读页并整体可撤销。

### 5. OCR 配置入口（B-05）+ 智能裁剪（B-04）

- 设置「卡片与识别 → 文字识别（OCR）」：显示当前方式（免费中转 / 自备密钥直连），可填 / 清空百度 OCR API Key + Secret Key（只存本机加密设置，不随备份导出，清空后回到中转）。
- 扫一扫选图后先在本地尝试 `SmartCropper.autoCrop`（HED 自动识边 + 透视矫正），成功用裁剪图送 OCR，未装 / 失败 / 无边框自动降级原图。

### 6. 11 项反馈修复

1. PDF 导出仅限已存照片、预览为实际图片（见 §1）。
2. 图片水印仅限已存照片（见 §1）。
3. 存了照片的卡片在「改」里可编辑图片（见 §1）。
4. **删除字体大小设置**：设置不再提供标准 / 大 / 特大分段，`normalizeSettings` 与 `applyDisplayPrefs` 固定 `standard`（旧三档 CSS 令牌保留但不再启用）。
5. **坚果云配置页重排**：账号（邮箱 / 应用密码）与备份位置（目录 / 文件名）两组卡片 + 字段标签与间距（`.cf-form / .cfg-group / .cfg-field`），不再四个输入框挤在一起。
6. **重装后恢复可继续同步**：加密备份（ENC2，含云端与本地加密导出）保留 `settings.cloud`（坚果云账号与应用密码，位于口令密文内）；导入时写回本地并提示「并恢复坚果云配置」。明文「普通导出」仍剔除 cloud 与所有密钥。
7. 第 2 批功能（见 §1~§5）。
8. **检查更新修复**：Gitee 主源 + GitHub 备源（`api.github.com` 加入原生 HTTP 白名单），识别新版本后提供「去下载新版本 / 打不开？去下载页」；新增原生 `AppInfo.openUrl`（ACTION_VIEW，仅 http/https）用系统浏览器打开——旧版 `<a target=_blank>` 在 Capacitor WebView 中点击无反应。
9. **法律与隐私适配主题**：`openLegalDoc` 传递 `&theme=`；四份法律 HTML 增加 `data-theme` 引导脚本与深色变量（`06-在线法律文档/` 与 `01-PWA应用源码/legal/` 同步）。
10. **Web 端移除无用入口**：只保留「本地服务」一个入口，删除目录授权（File System Access / IndexedDB）、手动选文件、坚果云代理三套界面与代码。
11. **Web 端账号显示所属平台**：账号卡主行显示「平台 · 打码账号」，会员卡显示「品牌 · 打码卡号」，银行卡 / 信用卡 / 驾驶证 / 护照 / 车辆主行带发卡行或姓名（`rowMain`，列表与详情标题共用）。

### 7. 文档与验证

- 隐私政策 / 用户协议 / SDK 清单同步：卡片照片本地存储、智能裁剪本地处理、加密备份包含坚果云配置、检查更新 Gitee / GitHub 双源、白名单域名、OCR 配置入口位置。
- 回归断言 **250**（新增 v3.37 组 10 条；旧断言按新行为更新）；`now-rules` 259；`local-server/selftest.js` 18/18；`viewer.selftest.js` 10/10。
- 浏览器冒烟：`.scratch/pwa-v337-smoke.cjs` **43/43** 零异常（设置六组 / 无字体大小 / 自定义类型新建 / xfields 与标签 / 标签筛选与搜索 / 无图卡隐藏 PDF 与水印 / 有图卡 PDF 预览为实际画布并导出合法 PDF / 水印用卡片照片并切换正背面 / 编辑态换图·删图·标签·附加字段落盘 / 坚果云配置页排版 / 云端恢复解密→替换全部→恢复云配置→撤销 / OCR 配置 / 检查更新回退与原生外链 / 法律深色主题 / 智能裁剪 + OCR 确认）；`.scratch/web-v337-smoke.cjs` **8/8**（单入口、账号与会员卡显示平台、详情与编辑表单、无异常）。
- APK：**136 / 3.37.0 / sw v3.66.0**；11,812,628 字节，MD5 `3167dd2523b9eeecb6149672991262c8`，SHA-256 `c7dc6bedcf7b4b0f3cdcb89bb0755bb9e47fd748cd297ba5f0bc54ea23c80a9b`，签名证书 `25191dcecd1427068520179af5ca201486f747fbc9f5d8c2a7962ab9798ab313`（不变）；权限与 v3.36 一致；APK 内 `assets/public`（含 legal / vendor）与源码 MD5 一致。
- **未做 / 待真机**：真机提醒 / 闹钟 / 通知点击、PDF 真机打印、坚果云实网恢复（本次以 mock 验证）、SmartCropper 真机裁剪效果、AI 照片压缩后体积对 localStorage 的影响（大量照片卡建议先导出备份）。

---

## v3.36.0 — 2026-12-26

> 按 2026-12-26 拍板与方案 A 优化版 v2 设计稿实施第 1 批：更换 release keystore、恢复到期提醒、PDF 导出/打印、图片水印存相册、清空本机数据；重做信息页（档案主卡）与设置页（5 组 + 备份合一弹层）。断言 241 / 259。
>
> ⚠️ **换签名**：旧版（≤ v3.35.0）无法覆盖安装。请先在旧版「设置 → 备份与恢复」导出备份 → 卸载旧版 → 安装新版 → 导入备份。

### 0. 重要：release keystore 已更换

- 新 keystore（RSA 2048 / 10000 天 / alias `cardwallet`）本地生成、不入库；新证书 SHA-256 `25191dcecd1427068520179af5ca201486f747fbc9f5d8c2a7962ab9798ab313`（下载页已更新）。旧 keystore 失效。
- 旧版与新包签名不同**不能覆盖安装**，需先导出备份再卸载重装；`keystore.properties` 与构建工作区 `android/cardwallet-release.keystore` 已同步。

### 1. 恢复到期提醒（B-01）

- 原生恢复：`LocalNotificationsPlugin / ReminderReceiver / BootReceiver` 三件套回归（自定义插件 12 个）；Manifest 恢复 `POST_NOTIFICATIONS / SCHEDULE_EXACT_ALARM / RECEIVE_BOOT_COMPLETED` 与两个 receiver（CAMERA / READ_EXTERNAL_STORAGE 的 remove 保留）；MainActivity 恢复注册与 `handleNotificationIntent`。
- **原生桥**：项目未装 Capacitor Preferences 插件，JS 此前写不了 `CapacitorStorage`（后台闹钟读不到队列）；`LocalNotificationsPlugin` 新增 `setReminderPending / getReminderSent / consumeNotifTarget` 读写 `CapacitorStorage`。
- JS：`expiryFieldOf / getExpiryDate / getDaysToExpiry / getExpiringCards / dueBadgeHTML / reminderNodes / checkReminders / setNotificationEnabled`；固定提前 30 天、每日 09:00（设置页不再暴露这两个参数）；节奏沿用旧策略（提前 30 天起每 7 天、到期当天、过期第 3 天）；锁屏 PRIVATE 不显示卡名；通知点击直达卡片（冷启动 `consumeNotifTarget` / 热启动 `__cwOnNotificationClick`）；`save()` 与回前台调度提醒。
- **修复**：MM/YY 有效期按「当月最后一天」到期（旧代码取月初，会把当月卡误判成已过期）。
- 设置「提醒」组：仅到期提醒开关（首次开启申请通知权限；关闭时 `cancelDaily` 并清队列）。

### 2. 信息页重设计（方案 A v2）

- 阅读页改为「档案主卡 + 字段卡 + 照片卡」：主卡眉批「招商银行 · 借记卡」+ 到期徽标；主值等宽大字轻点抄下；底部双栏「持卡人 / 有效期」；**主卡已展示的字段不在字段卡重复**。
- 字段卡行式（`.rv-row`）：CVV 与密码默认打码（`•••`）+ 小眼睛查看（v3.20 的 CVV 明文改为打码）。
- 照片卡：卡片有 `photo / photoBack` 数据时才出现，点开大图（照片上传属第 2 批 B-12）。
- 底部固定单行操作条 `#rvBar`：抄下（主色）/ 抄全部（描边）/ ··· 更多（导出 PDF · 打印 / 图片水印 / 删掉这一条）；编辑态隐藏。
- 首页顺手卡与全帖条目加到期徽标（`.due-badge`，≤30 天或已过期才显示）；全帖筛选条新增「即将到期」chip（`__due`）。

### 3. 设置页精简 + 备份合一 + 清空数据（B-20）

- 设置 5 组：安全（应用锁 / 防截屏）/ 外观与组件（App 主题、字体大小、桌面卡片样式）/ 提醒（到期提醒开关）/ 数据（备份与恢复、清空本机数据）/ 关于（版本 · 检查更新 · 法律与隐私）。
- 收纳为固定默认（UI 不再暴露、底层字段保留）：离开后自动上锁（固定立即）、墨条明暗（跟随系统）、组件透明度（100%）、提醒提前天数（30 天）与时间（09:00）、PDF 水印（导出时临时输入）。
- 桌面卡片样式改为 2×2 带预览选择弹层（`openStyleSheet`，选完即生效并刷新小组件）。
- **备份合并**：本地导出与坚果云不再分两个入口 → 一个「备份与恢复」弹层（`openBackupSheet`）：上半「坚果云 · 云端」（备份到云端 / 从云端恢复 / 账号与应用密码设置二级页）；下半「本机文件 · 离线」（加密导出 / 普通导出 / 从备份文件恢复）。
- **清空本机数据**：`openClearSheet` 二次确认（数量 + 无法恢复 + 先去备份）→ `clearAllLocalData()` 清卡片 / 设置 / 应用锁 / 锁失败记录 / 通知队列与目标并重渲染。
- 隐私政策同步：恢复通知 / 精确闹钟 / 开机广播三项权限说明；应用锁文案改「离开应用回到前台时立即要求重新验证」；日期 2026-12-26（`06-在线法律文档` 与 `legal/` 同步）。

### 4. PDF 导出（B-02）+ 图片水印（B-03）

- PDF：`buildCardCanvas`（A4 200dpi 1654×2339：页眉 + 日期、类型、主值自适应字号、字段行、斜向平铺水印、页脚）→ `jpegBytesToPdf`（手写最小单页 PDF 1.4：JPEG `DCTDecode` 作 XObject 铺满 A4，零依赖不引 jsPDF）→ `Downloads.saveToDownloads`（application/pdf）；「分享 / 打印」走 `Share.shareFile`；浏览器回退 `<a download>`。
- 导出弹层 `openPdfDialog`：A4 DOM 预览 + 水印临时输入实时预览（默认「仅供本人使用」，不落设置）。
- 图片水印：`openWatermarkDialog` → 选图（`#wmInput`）→ `drawWatermarkOnImage`（最长边 2000 + 斜向平铺半透明白字 + 描边）→ 实时预览 → `Gallery.saveToGallery`（image/png）；仅本机处理。

### 5. 样式与验证

- `tokens.css` 新增浅/深两套变量（`--hero-bg / --hero-line / --due-* / --ws-* / --pdf-*`）；`components.css` 新增阅读页 `.rv-*`、操作条 `.rv-bar / .rv-main / .rv-sub / .rv-more`、`.due-badge`、设置行 `.set-row-btn / .set-val / .set-go / .style-dots`、样式预览 `.style-grid / .style-opt / .style-prev`、备份 `.bk-group / .bk-sub`、`.ghost-btn`、`.pdf-prev*`、`.wm-stage`、`.photo-big`；内联 style 0、裸色值 0，样式门禁全过。
- 回归断言 **241**（+7 条 v3.36 断言；旧权限裁剪 / 设置五组 / segStyle / segOpacity / 双格页脚 / CVV 明文等断言按新行为更新）；`now-rules` 259；`local-server/selftest.js` 18/18；`viewer.selftest.js` 8/8。
- 浏览器冒烟（`.scratch/pwa-v336-smoke.cjs`，**35/35**，零异常）：首页到期徽标、阅读页主卡/字段卡/操作条、CVV 打码显示、主值轻点复制、更多菜单、PDF 导出（校验 `%PDF-1.4` / `/DCTDecode` / `/MediaBox A4` / `%%EOF`）与分享、图片水印选图-预览-存相册、全帖即将到期筛选、设置五组与精简、样式预览弹层、到期提醒开关（权限 → 队列 → 每日 9 点 → 取消）、备份合一弹层与账号二级页、通知点击直达、清空数据全流程。
- APK：**135 / 3.36.0 / sw v3.65.0**；11,802,411 字节，MD5 `3f76b12dfd2893ea346ba8dd2c685c58`，SHA-256 `0272efa5c822a363ad379f8f54d644d527fdfc186f825a5768995a51f2d66561`，签名证书 `25191dcecd1427068520179af5ca201486f747fbc9f5d8c2a7962ab9798ab313`（新）；权限：INTERNET / VIBRATE / WRITE_EXTERNAL_STORAGE(maxSdk 28) / POST_NOTIFICATIONS / SCHEDULE_EXACT_ALARM / RECEIVE_BOOT_COMPLETED + WorkManager 三项（WAKE_LOCK / ACCESS_NETWORK_STATE / FOREGROUND_SERVICE）。
- **未做**：照片附件上传（B-12，第 2 批；阅读页已能显示旧数据里的 photo）、标签 / 自定义类型管理（第 2 批）、智能裁剪（B-04）、真机提醒与闹钟、坚果云实网；换签名需用户卸载重装。

---

## v3.35.0 — 2026-12-25

> 按《推广可行性与安全评估》**P0 八项**完成安全合规加固：密钥与 token 治理、法律文档对齐现状 + App 内入口、权限裁剪、Web 服务加固、6 位应用锁与自动锁、检查更新与自校验。断言 234 / 259。

### 1. 密钥与 token 治理（P0-1 / P0-2）

- `03-Android原生工程/cardwallet-release.keystore`、`keystore.properties`、`web/local-server/.token` **移出 Git 跟踪**并写入 `.gitignore`（本地文件保留）；`app/build.gradle` 签名凭据改为「环境变量 `CW_KEYSTORE_FILE / CW_STORE_PASSWORD / CW_KEY_ALIAS / CW_KEY_PASSWORD` 优先，其次本地 `keystore.properties`」。
- `README.md` 删除开发者面板密码与激活码算法，改为「全功能免费 / 旧激活码脚本仅作历史保留」。
- `web/local-server/server.js` 启动日志不再打印完整 token（token 见 `local-server/.token`，`start-web.bat` 自动拼 `?token=`）；部署目录旧 token 已轮换（旧 token 返回 401，新 token 生效）。
- **历史泄露处置决定**：主仓私有且不对外分发源码包，不重写 Git 历史（重写会改所有 commit hash，破坏双仓 / Release / 发布仓关联）；开源前必须 `git filter-repo` 清理历史或更换 keystore（详见 `docs/经验与坑.md` §7.45）。

### 2. 法律文档与 App 内入口（P0-3）

- `06-在线法律文档/` 隐私政策 / 用户协议 / SDK 清单 / 索引全部重写对齐现状：坚果云端到端加密备份（ENC2 210000、口令只在内存、只传密文）、CloudBase 中转百度 OCR（不保存图片与结果、匿名限流 30/设备/天 + 800/天）、全功能免费无激活码、权限清单（INTERNET / VIBRATE / WRITE_EXTERNAL_STORAGE 仅 Android 9 及以下）、日期 2026-12-25；删除已不存在的 jsPDF / Scanic / 试用激活 / 付款邮箱等描述。
- 三份文档复制到 `01-PWA应用源码/legal/`（随 APK 打包，离线可用）。
- 设置页新增「关于」组：版本号、检查更新、法律与隐私（chooser → `#legalMask` iframe 加载 `legal/*.html`），返回键可关。

### 3. 权限裁剪（P0-4）

- Manifest 删除提醒功能残留的 `RECEIVE_BOOT_COMPLETED` / `POST_NOTIFICATIONS` / `SCHEDULE_EXACT_ALARM` 与 `ReminderReceiver` / `BootReceiver`；保留 `INTERNET`、`VIBRATE`、`WRITE_EXTERNAL_STORAGE(maxSdkVersion=28)`（Android 9 及以下导出备份 / 保存图片确实需要）。
- 用 `tools:node="remove"` 移除依赖库合并带入的 `CAMERA` / `READ_EXTERNAL_STORAGE`（SmartCropper）与 `RECEIVE_BOOT_COMPLETED`（WorkManager）；最终 APK 仅剩上述 3 项 + WorkManager 运行所需的 `WAKE_LOCK / ACCESS_NETWORK_STATE / FOREGROUND_SERVICE`（隐私政策已写明）。
- 删除 `LocalNotificationsPlugin.java` / `ReminderReceiver.java` / `BootReceiver.java` 及 MainActivity 注册与通知 intent 处理（自定义插件 12 → 11）。

### 4. Web 本地服务加固（P0-5）

- Host / Origin 仅放行 loopback（伪造 Host / 跨站 Origin → 403，防 DNS rebinding）；CORS 只回显本机 Origin（不再 `*`），`Access-Control-Allow-Headers` 加 `If-Match`。
- `PUT /store` 写入前滚动备份 `cardwallet-backup.enc.bak.1..5`（保留最近 5 份）；错误响应泛化为 `write failed` 不泄露本机路径；`/backup` 读流补 error 处理。
- `web/README.md` 安全边界同步；`local-server/selftest.js` 18 项（伪造 Host/Origin、CORS 回显、.bak 轮转、仅留 5 份）；Web e2e 120/120 回归通过。

### 5. 应用锁与口令强度（P0-6）

- 新设应用锁密码改为 **6 位**（`PIN_LEN_DEFAULT = 6`）；旧 4 位用户保持 4 位可解锁（`lockPinLen / currentPinLen / ensurePinDots` 动态圆点），设置页提示旧 4 位建议关闭后重设。
- 新增「离开后自动上锁」：立即 / 1 分钟 / 5 分钟（`lockAutoTimeout`，默认立即保持原行为）；`visibilitychange` + 原生 `onPause / onResume` 钩子（`__cwOnAppBackground / __cwOnAppForeground`）保证后台也可靠触发。
- 新建备份口令（加密导出 / 坚果云备份）至少 10 位并提示用短语；解密 / 恢复旧备份仍兼容 6 位。**生物识别未做**（待补）。

### 6. 检查更新与自校验（P0-7）

- `HttpNativePlugin` 白名单加 `gitee.com`；设置「关于 → 检查更新」读 Gitee 公开 Release API（`releases/latest`）比较版本 → 有新版本弹「发现新版本 vX」+「去下载新版本」（外部浏览器打开 APK 直链 / Release 页）；无原生环境走 `fetch`。
- 下载页增加完整 **SHA-256** 与**签名证书 SHA-256 指纹**，安装提示补充 `apksigner verify --print-certs` 自验方法。

### 7. 验证

- 浏览器冒烟（Edge headless + CDP，`.scratch/pwa-v335-smoke.cjs`，**26/26**）：设置关于组 / 法律 iframe / 6 位 PIN 设置 + 冷启动解锁 / 自动锁超时 / 口令 ≥10 位 / 检查更新（mock 新版本与已是最新）/ 零异常。
- Web 端 e2e **120/120**；`local-server/selftest.js` **18/18**；`viewer.selftest.js` **8/8**；`tests/run_all.py` **234** / `now-rules` **259** / 六项样式门禁。
- APK：**134 / 3.35.0 / sw v3.64.0**；11,774,515 字节，MD5 `86d787ffcaa7014cdd41e48938bf94b8`，SHA-256 `55677aca3d14d4de5a2cce19fd7266c54cd7bb6b78e543d69c0feb3aa394633e`，签名 `00a57aa0…79e508e`（`assets/public` 含 `legal/` 与源码 MD5 一致）。
- **未做 / 未测**：生物识别解锁；P0-8 真实数据回归演练（真实备份口令、坚果云实网、真机）需人工；Web 二期（OCR / 照片 / 批量 / PIN / 离线）；Git 历史重写（见 §1 决定）。

---

## v3.34.0 — 2026-12-25

> 对 Web 端做一轮真实浏览器 UI 自动化测试（Edge headless + CDP，120 项检查全过），修复测出的 20 个问题（含 1 个数据丢失级）。

### 1. 数据完整性与连接可靠性（`web/viewer.js`）

- **写回 / 导出保留备份其余顶层字段**：旧版 `saveStore` / `exportBackup` 只写 `{version, exportedAt, app, cards}`，一次编辑就把 App 的 `settings`（外观 / 组件样式等）、`customKinds`、`kindConfig` 整块抹掉；改为 `openText` 记录 `st.extra`、`buildPayload()` 原样带出。
- **连接失败在连接页可见**：旧版首连失败只写主视图状态栏（此时隐藏），token 错 / 口令错 / 服务未启动都没有任何提示，且每 2.5s 反复跑 PBKDF2。现首连失败 `setErr(入口：原因)`、停止重试并恢复按钮，连接中按钮显示「连接中…」禁用。
- **继续自动刷新复用同一 tick**：旧版暂停后的「继续」另写一份轮询（拉到新数据不 `render()`、不处理 waiting、状态栏丢入口名）；改为共享 `st.tick`，恢复后正常重绘并保留「本地服务 · 监听中」。
- **改类型清理旧字段**：编辑时把类型从借记卡改为便签，旧 `number / bankName / ...` 仍留在卡片里（搜索命中、导出带着）；切换类型时删掉新类型之外的字段。

### 2. 交互与可达性

- 粘贴识别只就地刷新预览 / 类型下拉 / 字段区（`updateDraftUI`），不再重建 `#edPaste` textarea；补 `compositionstart / compositionend`，中文输入法组合期间不触发识别。
- 粘贴框改成未识别文本时，若字段仍是上次自动识别的快照（`st.autoFilled`）则清空残留字段；手改过则保留。
- 列表行 `tabindex=0` 但无键盘处理 → `Enter / 空格` 打开详情；`Esc` 关闭长按菜单与图片灯箱。
- 「退出并清除」同时清空 `#svcPass / #svcToken / #dirPass / #filePass / #clPass / #clPwd` 与文件选择。
- 密码：详情页密码默认 `••••••` + 「显示 / 隐藏」；编辑表单密码框 `type=password` + 「显示 / 隐藏」。
- 自定义类型（App `settings.customKinds`）：侧栏 / 徽标 / 下拉显示类型名（不再显示 `custom_1`），详情按自定义字段 + `xfields` 展示（`kindName / fieldDefs`）；账号卡标签改取 `brand`（旧代码用不存在的 `card.platform`，永远显示「账号」）。

### 3. 样式与布局（`web/styles.css`）

- 三栏工作台 `body` 在打开时定成视口高（`:has(#mainView)`）并将 `.work` 行约束为 `minmax(0, 1fr)`：整页不再出现外层纵向滚动条，滚动只发生在各栏内部。
- `.fld select` 套用输入框同款圆角描边高度（此前 `#edKind` 是浏览器默认控件）；补 `.pwrow / .pw-eye`、`button:disabled`。
- 顶栏响应式：`≤640px` 隐藏副标题、按钮不换行；`≤1080px` 工具栏可折行、搜索框可收缩，390px 无横向溢出。
- 文案：标题 / 副标题 / 引导语由「只读查看器」改为 Web 端可写说明；`web/README.md` 同步。

### 4. 服务端（`web/local-server/server.js`）

- CORS `Access-Control-Allow-Methods` 补 `PUT`；`fs.watch` 改为 `armWatch()`，目录自动探测切换后重挂。

### 5. 验证

- **UI 自动化**：Edge headless + CDP 全流程 **120 / 120** 通过（`.scratch/e2e-full.cjs`，未入库）：首屏 / 四入口 tab / 连接失败反馈 / 连接 / 分类与搜索 / 详情与复制 / 钉住 / 编辑 / 新建 + 粘贴识别（卡号、地址、开票、身份证、未识别）/ 长按与右键菜单 / 删除确认 / 导出 / 主题持久化 / 自动刷新 / 409 冲突重试 / 暂停继续 / 等待文件 / 退出清除 / 手动文件只读 / 1000px 与 390px 布局 / 键盘 Enter；控制台零报错（预期 401 / 409 除外）。
- `tests/run_all.py` **227 断言** / `now-rules` 259 / 六项样式门禁；`local-server/selftest.js` 12/12；`viewer.selftest.js` 8/8。
- APK：133 / 3.34.0 / sw v3.63.0；11,775,292 字节，MD5 `f19c38f02e6e083219d23af5c55c2874`，签名 `00a57aa0…79e508e`（`assets/public` 与源码 MD5 一致）。
- **未做**：Web 二期（扫一扫 OCR、照片上传、批量理帖、PIN / WebAuthn、PWA 离线）；目录授权入口真实系统选择器未自动化（只验证按钮与降级）；坚果云代理真实网络未测。

---

## v3.33.0 — 2026-12-25

> 按选定的 **甲方案（三栏工作台）+ A（内嵌识别条）** 重做 PC 端布局与编辑交互：侧栏分类 + 卡片列表 + 右栏详情/就地编辑，去掉居中编辑弹层；新建表单顶部粘贴即识别。

### 1. 三栏工作台（`web/index.html` + `styles.css` + `viewer.js`）

- **左栏分类**：全部 / 钉住 / 各类型（带数量），点击切换；`__pin` 过滤。
- **中栏列表**：每行 = 类型徽标 + 主值 + 副行（关键字段 · 时间）+ 钉住标记；选中高亮；点行即选中（编辑中点击提示先保存/取消）。
- **右栏详情**：徽标 + 编辑按钮 + 主值 + 类型·时间 + 字段表（`FIELD_DEFS` 按类型）+ 照片（点开灯箱）+ 底部「抄下来 / 抄全部 / 钉住·取消 / 删掉」。
- **就地编辑**：点「编辑」→ 右栏变表单（字段输入 + 取消 + 保存）；「＋ 新建」→ 右栏变新建表单。编辑/新建期间自动刷新暂停。
- 移除编辑弹层（`#editMask`）；长按 500ms / 右键菜单保留；窄屏（≤1080px）隐藏侧栏改用 chips、详情移到列表下方。
- 列表排序：钉住优先 + 最近更新在前；时间显示「刚刚 / N 分钟前 / 今天 / 昨天 / MM-DD」。

### 2. 粘贴识别条 A（新建表单顶部）

- 虚线粘贴框：输入/粘贴 220ms 防抖 → `CWNow.extractClipboard(text)`（与 App 同一份规则）→ 预览条显示「类型徽标 + 已识别 N 个字段已填入下方」+ 自动填入字段（可继续改）；认不出时给提示、仍可手选类型。
- 类型下拉可切换（保留同名字段）；保存写回同一份 `ENC2`（`PUT /store` + `If-Match`，冲突 409 自动拉最新）。

### 3. 验证

- `tests/run_all.py` **226 断言**（新增 v3.33 一条；v3.32 两条断言改为 `startEdit` / `id="detail"`）/ `tests/now-rules.test.cjs` 259 / 六项样式门禁全过。
- **端到端冒烟**（Edge headless + CDP，脚本在 `.scratch/e2e-web.mjs`，未入库）：连接 → 3 行 5 分类 → 点行出详情（信用卡 · 招商银行 …）→ ＋新建 → 粘贴合法卡号 `6225 8801 3726 8844` → 识别为「借记卡」并填入卡号/发卡银行 → 保存 → 行数 3→4、toast「已写入同步文件」。
- APK：132 / 3.33.0 / sw v3.62.0；11,775,299 字节，MD5 `cad454abbd24c649a8007aea1485c8e6`，签名 `00a57aa0…79e508e`（`assets/public` 与源码 MD5 一致）。
- **未做（二期）**：扫一扫 OCR、照片上传、批量理帖、PIN/WebAuthn、PWA 离线。


---

## v3.32.0 — 2026-12-25

> 按调研的 **B 方案**落地：本地服务直接读写坚果云同步目录里同一份 `cardwallet-backup.enc`（与 App 完全同格式的 `ENC2`），Web 端从「只读查看器」升级为**可写**（一期核心：增 / 改 / 删 / 钉住 / 抄全部 / 导出）。单一真源，不做双库。

### 1. 服务端（`web/local-server/server.js`）

- `PUT /store`：要 `X-CW-Token`；只收 `ENC2:` 文本（≤64MB）；`If-Match` 与当前 etag 不符返回 **409**（防覆盖 App 刚写的内容）；写入走「临时文件 + `renameSync`」原子替换；返回新 etag。方法白名单放开 `PUT`。
- 静态白名单加 `/now-rules.js`（与 App 同一份识别规则，`05-开发者工具/sync-web.sh` 先复制再同步）。

### 2. 前端（`web/viewer.js` + `index.html` + `styles.css`）

- **写回**：`encryptENC2`（PBKDF2 210000 + 盐 16 + IV 12 + AES-GCM，与 App `encryptBackupWithPassphrase` 同格式）→ `saveStore`（`PUT /store` + `If-Match`）→ `commit`（复制 cards、写盘成功才替换内存并重绘）。**只有「本地服务」入口可写**；目录授权 / 手动文件 / 坚果云代理仍只读。409 时自动拉最新并提示重试。
- **写一条 / 改这条**：底部弹层表单，13 类字段（`FIELD_DEFS` 与 `app.js` 同一份）；新建可粘贴文本 → `CWNow.extractClipboard` 识别并预填（复用 App 规则）；类型下拉可切换（保留同名字段）；保存即写回。
- **单条操作**：卡片右下「改」+「抄下」；长按 500ms / 右键弹菜单（抄下 / 抄全部 / 钉住·取消 / 改这条 / 删掉）。排序改为钉住优先 + 最近更新在前。
- **导出**：工具栏「导出」用内存口令重新加密，下载 `cardwallet-backup.enc`。
- **自动刷新**：编辑弹层打开时不重载；其余同前（轮询 `/meta`，etag 变了才拉）。
- **锁**：打开必须输备份口令（内存保存、不落盘），口令即锁；不做额外 PIN。

### 3. 本版未做（二期）

扫一扫 OCR、照片上传、批量理帖、PIN 锁 / WebAuthn、PWA 离线安装；见 `docs/research/web端完整版可行性调研-2026-12-25.md` §5。

### 验证与发布

- `tests/run_all.py` **225 断言**（新增 v3.32 一条）/ `tests/now-rules.test.cjs` 259 / 六项样式门禁全过。
- 自检：`web/local-server/selftest.js` **11/11**（新增 PUT /store 200 + 新 etag、写入后内容、旧 If-Match 409、非 ENC2 400、无 token 401、静态 now-rules 200）；`web/viewer.selftest.js` **6/6**（新增 encryptENC2 往返、cardAllText 全字段）。
- APK：131 / 3.32.0 / sw v3.61.0；11,775,305 字节，MD5 `ac7e19d14213bf20a4338d6808b920f1`，签名 `00a57aa0…79e508e`（`assets/public` 与源码 MD5 一致）。
- **未测**：真实浏览器里点测写一条 / 改 / 删 / 长按菜单 / 409 冲突（B-09）。


---

## v3.31.0 — 2026-12-25

> 修 Web 端「连接后控制台报 `/backup` 404、`/favicon.ico` 401」：根因是本地服务默认去找老版坚果云目录 `C://Users//<你>//Nutstore//我的坚果云//CardWallet`，而这台机器的坚果云是新版同步盘（`~\Nutstore\.nutstore_*\CardWallet.lnk` → `D://files//NutCloud//CardWallet`），文件根本不在默认路径。

### 1. 目录自动探测（`web/local-server/server.js`）

- **lnk 解析**：`lnkTargets()` 读 `~/Nutstore/.nutstore_*/*.lnk`（UTF-16LE + ASCII 两种编码都试）拿到真实同步目录；`candidateDirs()` 汇总「老版默认路径 + lnk 目标 + 目标下的 `CardWallet` 子目录」并去重。
- **选最新**：`autoDetect()` 在候选目录里找 `<dir>/<file>`，取 `mtime` 最新的那个切过去；当前目录找不到文件时自动重扫（5 秒节流），所以服务先起、坚果云后同步也能自己找到；`--dir` / `CW_DIR` 显式指定时不探测。
- 实测本机：`/meta` 返回 `{"found":true,"dir":"D:////files////NutCloud////CardWallet","file":"cardwallet-backup.enc","size":1879661,...}`，`/backup` 200。
- 启动日志把「目录 + 自动探测/--dir 指定 + 是否已找到」写清楚，日志在 `local-server/server.log`。

### 2. 页面不再刷 404 红字

- `/meta` 增 `found / dir / file`；找不到时返回 `found:false` 与当前在找的路径。
- `web/viewer.js` `svcFetcher`：`meta.found === false` 直接返回 `{waiting:true, path}`，`tick` 里状态条显示「等待备份文件出现：<dir>\<file>」，**不再每 2.5 秒去拉 `/backup` 报 404**。
- `/favicon.ico` 返回 204（以前掉进 token 校验返回 401，控制台一条红字）。

### 3. 调研文档（未改代码）

- 新增 `docs/research/web端完整版可行性调研-2026-12-25.md`：Web 端做成与 App 功能对等的「完整随身帖」的可行性、三方案对比（完整 PWA / 本地服务后端 / 渐进增强）、逐项能力矩阵（CRUD、加密存储、应用锁、OCR 扫一扫、照片、规则复用、坚果云、离线）、工作量与风险、分期建议与待确认项。

### 验证与发布

- `tests/run_all.py` **224 断言**（新增 v3.31 一条）/ `tests/now-rules.test.cjs` 259 / 六项样式门禁全过；`node web/local-server/selftest.js` 5/5（meta 断言加 `found === true`）。
- APK：130 / 3.31.0 / sw v3.60.0；11,775,296 字节，MD5 `cd3d2c58a08915dfff40f6f9dc08c3c8`，签名 `00a57aa0…79e508e`（`assets/public` 与源码 MD5 一致）。
- **待你确认**：刷新页面后输入备份口令，应能正常载入 26 张卡片（B-09）。


---

## v3.30.0 — 2026-12-25

> 三件事：① 修 Web 查看器「分类有数量、卡片网格空白」；② Web 端一键启停脚本（起停本地服务 + 自动填 token）；③ Web 端每次更新后同步一份到 `D://Environment//cardwallet-web`。

### 1. 修复：有数量、看不到卡片

- **根因**：`web/viewer.js` 的 `render()` 里把卡片对象又当成了 `{card: ...}` 容器，写 `v.card.photo` —— `v` 本身就是卡片，`v.card` 为 `undefined`，`v.card.photo` 抛 `TypeError`，`#grid.innerHTML = ...` 中断。chips 在它之前渲染，所以数量正常、网格空白、空态也没出现（`hidden` 还没被改）。
- **修复**：`render()` 里统一改用 `card` 本体（`card.photo / card.copyCount / card.pinned / st.cards.indexOf(card)`）；grid 渲染包 `try/catch`，出错时把「渲染出错：xxx」显示在空态位，不再静默空白。

### 2. 一键启停 + 自动填 token

- `web/local-server/server.js`：
  - **静态托管**：`GET /`、`/index.html`、`/styles.css`、`/viewer.js` 直接从 `web/` 读（白名单，无需 token），浏览器打开 `http://127.0.0.1:8787/` 就是查看器，不再要求 `file://`；`/meta` `/backup` 仍需 `X-CW-Token`。
  - **token 持久化**：优先级 `--token` > `CW_TOKEN` > `local-server/.token` > 首次随机生成并写入（32 位 hex，重启不变）；启动日志打印带 token 的完整地址；`EADDRINUSE` 给出中文提示。
- `web/start-web.bat`（纯 ASCII 输出，避免 cmd 按 GBK 解析 UTF-8 出错）：检测 8787 是否已在监听（复用，不重复启动）→ 用 `Start-Process -WindowStyle Hidden` 后台起服务（日志写 `local-server/server.log`）→ 轮询端口就绪 → 读 `.token` → 打开 `http://127.0.0.1:8787/?token=<token>`；`-nobrowser` 只起服务不弹窗；`CW_PORT` 可改端口。
- `web/stop-web.bat`：按端口 `netstat -ano` 找 PID 并 `taskkill`；`-q` 不等待按键。
- `web/viewer.js`：`prefillFromUrl()` —— 从 `?token=` 自动填 `#svcToken`（并存 `sessionStorage`，刷新后仍在），同源托管时 `#svcUrl` 默认当前源，填完 `history.replaceState` 把 token 从地址栏抹掉；焦点落到口令框。**备份口令仍必须手输**（不落盘）。
- `web/README.md`：启停、手动启动、四入口、安全边界、自检说明。

### 3. 同步到 `D://Environment//cardwallet-web`

- 新增 `05-开发者工具/sync-web.sh`：把 `web/` 整目录覆盖复制到 `D:/Environment/cardwallet-web`（不删除目标目录，保留目标已有的 `local-server/.token` 与日志）；本版已执行，副本含 `index.html / styles.css / viewer.js / start-web.bat / stop-web.bat / README.md / local-server/`。
- 实测：`start-web.bat -nobrowser` 启动 → `GET /` 200、`GET /meta`（带 token）200、`.token` 持久化 → `stop-web.bat -q` 正常停止。

### 验证与发布

- `tests/run_all.py` **223 断言**（新增 v3.30 一条）/ `tests/now-rules.test.cjs` 259 / 六项样式门禁全过；`node web/local-server/selftest.js` 5/5。
- APK：129 / 3.30.0 / sw v3.59.0；11,775,301 字节，MD5 `94444f3bf253d5bb19398fa75e78182a`，签名 `00a57aa0…79e508e`（`assets/public` 与源码 MD5 一致）。
- **待真机 / 真实浏览器**：`start-web.bat` 双击后浏览器自动打开且 token 已填（B-09）。


---

## v3.29.0 — 2026-12-25

> 玻璃样式真机仍是「一块均匀深灰板」：根因不是配色，是**底图从未画上去**。Glance 1.2 的 `background(ImageProvider)` 只处理资源 id，`BitmapImageProvider` 被静默忽略；组件退到 `CwPalette` 玻璃分支的兜底色（62% 墨遮罩）。

### 1. 根因（反编译核实）

- `ApplyModifiersKt.applyBackgroundModifier$applyBackgroundImageModifier` 只有一条分支：`if (imageProvider is AndroidResourceImageProvider) setViewBackgroundResource(...)`，其余类型直接 return —— 传 `BitmapImageProvider` 等于没设背景。
- 真正支持 bitmap 的是 `Image` 组件：`ImageTranslatorKt` 里有 `setImageViewBitmap`。
- 所以 v3.25 的 `background(glass, ContentScale.FillBounds)` 一直是空操作，屏幕上是 `CwPalette` 的兜底 `cw_g_scrim @ 62%` —— 与真机截图完全一致（均匀深灰、隐约透壁纸、无高光无圆角渐变）。

### 2. 修复

- `CwWidgetViews.kt`：`CwCard / CwBarCard` 的 glass 分支改为 `Box { Image(provider = glass, contentScale = FillBounds, fillMaxSize) ; Column/Row(内容) }` —— 底图在下、文字在上；去掉 `background(glass)`。
- `CwWidgetViews.kt`：4×2 的底图尺寸加兜底（`LocalSize` 未就绪时 322×170，与 2×2 / 4×1 一致）。
- `GlassBackdrop.kt`：`bitmap()` 尺寸校验补 `isFinite()`，避免 NaN 被 `coerceIn` 算成 96px 的怪图。
- 底图算法本身（v3.27 的提白 22% + 4 团柔光 + 10% 白纱 + 目标亮度 0.24 + 高光 30%）不动；这一版只修「画不上去」。

### 验证与发布

- `tests/run_all.py` **222 断言**（v3.25 断言改为校验 `Image(provider = glass)` 且不再出现 `background(glass`；新增 v3.29 一条）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- APK：128 / 3.29.0 / sw v3.58.0；11,775,313 字节，MD5 `9f5345b57b08c1b1caa2660c5e87d932`，签名 `00a57aa0…79e508e`（`assets/public` 与源码 MD5 一致）。
- **待真机**：玻璃是否呈现磨砂透色 + 顶部高光（B-23）。若仍偏灰，下一轮再调底图配色（那才是配色问题）。


---

## v3.28.0 — 2026-12-25

> Web 端（PC 只读查看器）按已确认的 v3.27 设计稿实现：四入口（本地伴生服务自动 / 目录授权自动 / 手动选文件 / 坚果云代理）+ 自动刷新 + 两代 ENC2 兼容。只改 `web/`，App 数据格式与 PWA 未动。

### 1. 自动读取（A + B）

- **A 本地伴生服务**（新增 `web/local-server/server.js`，Node 单文件零依赖）：只监听 `127.0.0.1`，启动打印地址与 16 字节随机 token；`GET /meta`（mtime/size/etag）与 `GET /backup`（密文原样，支持 `If-None-Match` → 304）；所有请求校验 `X-CW-Token`；`fs.watch` 目录变化打日志，`/meta` 每次实时 `stat`。用法：`node web/local-server/server.js --dir "…\Nutstore\我的坚果云\CardWallet"`（也支持 `CW_DIR/CW_FILE/CW_PORT/CW_TOKEN`）。
- **B 目录授权**：`showOpenFilePicker` / `showDirectoryPicker` 取 handle 存 IndexedDB（`cwweb`），定时比对 `lastModified:size`，变了才 `file.text()`；重启后 `queryPermission` 非 granted 时提示「恢复权限」；不支持该 API 的浏览器自动禁用并提示改用 A / 手动。
- **轮询**：`POLL_MS = 2500`；页面隐藏暂停；A 先 `/meta` 再条件拉 `/backup`；顶部状态条「监听中 · 上次检查 hh:mm:ss」，文件更新时横幅「备份已更新（时间），已重新载入 N 张卡片」；可暂停 / 继续。

### 2. 解密与安全边界

- `decryptENC2`：`ENC2:` = base64(盐 16 + IV 12 + AES-GCM 密文)，**先 210000 次再 100000 次**（v3.22 之后与 v2.3.x 旧备份都能开）；明文 JSON 备份允许查看。
- **口令只留内存**（不写 localStorage / 不进 URL）；坚果云代理凭证与账号仅 `sessionStorage`；仅代理配置（地址 / 密钥 / 目录 / 文件名）可按勾选写 localStorage；退出按钮清 `sessionStorage` 与内存数据。
- 纯只读：无编辑 / 删除入口；卡片「抄下」只抄主值（`raw`），不提供含密码的「抄全部」；「抄下全部」为当前筛选结果的 `标签：主值` 逐行文本。
- 深色主题：`html[data-theme]` + 手动切换 + `localStorage['cwweb.theme']`，默认跟随 `prefers-color-scheme`；`prefers-reduced-motion` 关过渡。

### 3. UI（档案馆风格重写）

- `web/index.html`：四 tab 连接页（A 服务地址+token+口令 / B 选文件或目录 / C 手动文件 / D 坚果云代理+高级设置）+ 主视图（状态条、更新横幅、搜索、抄下全部、分类 chips、卡片网格、空态）+ 图片灯箱 + toast。
- `web/styles.css`：浅色档案馆（纸底 / 衬线 / 金棕主色）+ 深色（`data-theme="dark"`）；卡片网格 `auto-fill minmax(260px,1fr)`；≤640px 单列。

### 验证与发布

- `tests/run_all.py` **221 断言**（新增：`web/local-server/server.js` 语法、两个自检脚本、v3.28 契约）；`tests/now-rules.test.cjs` 259；六项样式门禁全过（`web/` 不参与样式门禁）。
- 自检：`node web/local-server/selftest.js` 5/5（无 token 401 / meta etag / backup 内容 / ETag 304 / 404）；`node web/viewer.selftest.js` 4/4（ENC2 210000 可解 / 100000 可解 / 错口令抛错 / 卡号分组）。
- APK：127 / 3.28.0 / sw v3.57.0；11,775,293 字节，MD5 `0c64407b27e42b30a85d83ac4b54b037`，签名 `00a57aa0…79e508e`（`assets/public` 与源码 MD5 一致）。
- **未做**：真机 / 真实浏览器点测 A 服务联调与 B 目录授权（依赖 Chrome/Edge 桌面）；坚果云代理入口沿用旧协议（若 `webdav-proxy` 已下线则显示错误提示，不影响 A/B/手动）。


---

## v3.27.0 — 2026-12-25

> 三件事：① 桌面组件玻璃样式「发黑、不像玻璃」的修复；② 设置页从八行乱排改为四组（安全 / 外观 / 桌面组件 / 数据），组件相关三项合并；③ 坚果云备份重新接上（v3.0 重写时移除的能力，先补 App 端，Web 查看器按方案确认后再开发）。

### 1. 玻璃样式修复（`GlassBackdrop.kt`）

- 问题：v3.25 把合成亮度统一压到 `0.16`、底色再压暗 55%，真机看上去是一块发黑的半透明板，壁纸色几乎看不出来，和参考图的「磨砂亮玻璃」差得远。
- 修复：底色取「壁纸主色×次色混合 + 22% 提白」；柔光从 3 团增到 4 团且每团先提亮 26–30%；加深前先叠 10% 白纱（磨砂感）；目标亮度改为 `0.24`（不透明度 100%，白字约 3.6:1，主值 18.5sp 粗体按大字号标准达标），遮罩上限 0.80；顶部高光提到 30%。`widgetOpacity` 仍按「越低越亮越透」映射（目标 0.24→0.40）。
- 代价（已写进 CHANGELOG）：亮壁纸下仍建议换纸白 / 夜墨；小字在玻璃上对比度低于 4.5:1，与参考图同级。

### 2. 设置页重排为四组

- **安全**：应用锁 / 防截屏。
- **外观**：App 主题 / 字体大小。
- **桌面组件**：卡片样式（墨条·玻璃·纸白·夜墨）/ 墨条明暗（**仅墨条样式时出现**，玻璃 / 纸白 / 夜墨自带明暗）/ 透明度（原「组件不透明度」）。
- **数据**：备份与恢复 / 坚果云备份。
- 新增 `.set-sec` 分组标题样式（`styles-src/components.css`，只读令牌）；文案精简（「外观主题」→「App 主题」、「桌面组件」→「墨条明暗」、「组件不透明度」→「透明度」）；隐私脚注重写为「App 本身没有账号、不统计使用；坚果云备份是你主动上传的加密文件，备份口令每次现场输入、不保存。」

### 3. 坚果云备份（App 端）

- **入口**：设置 → 数据 → 坚果云备份（管理）→ 配置坚果云 / 备份到坚果云 / 从坚果云恢复 / 清除配置。
- **配置弹层**（`openCloudConfigDialog`）：账号（邮箱）、应用密码（password）、目录（默认 `CardWallet`）、文件名（默认 `cardwallet-backup.enc`）；存 `state.settings.cloud`（走 `saveSettings` 加密落盘，且 `buildBackupForEncryption` 会剔除 `cloud`，凭证绝不进备份文件）。
- **上传**（`cloudBackupNow`）：`openPassDialog` 现场输入备份口令（≥6 位，不保存）→ `buildBackupForEncryption` → `encryptBackupWithPassphrase`（`ENC2:` PBKDF2 210000）→ `MKCOL` 建目录（201/200/405 视为就绪）→ `PUT` 上传。
- **恢复**（`cloudRestoreNow`）：`GET` 下载 → `decryptBackupCompat`（先 210000，失败再试 100000 兼容 v2.3.x 旧备份）→ `processImportText`（合并 + 可撤销）。
- **传输**：`HttpNative.request`（`WebDavHttp` SSLSocket 直发，支持 MKCOL/PUT/GET；域名白名单 `dav.jianguoyun.com` 已存在）。错误统一 `davHint()`（401/403 账号或应用密码错、409 目录问题、507/413 空间不足、-1 网络）。
- 无原生环境（浏览器 PWA）提示「当前环境不支持原生网络（需在 App 内使用）」。

### 验证与发布

- `tests/run_all.py` **217 断言**（新增 v3.27 一条；改 3 条旧断言：设置四组替代八行、隐私脚注口径、玻璃目标亮度 0.24）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- APK：126 / 3.27.0 / sw v3.56.0；11,775,298 字节，MD5 `41144fc398b195adcc6fa69179c702df`，签名 `00a57aa0…79e508e`（`assets/public` 与源码 MD5 一致）。
- **未做**：Web 端查看器（方案与设计稿见 `docs/design/v3.27-web端方案与设计稿.html`，确认后开发）；真机验证（B-23：玻璃亮调观感、坚果云备份上传/恢复、MKCOL/PUT 行为）。


---

## v3.26.0 — 2026-12-24

> 批量「理帖」没问题，但单条卡片操作要绕进详情页：钉住只有批量能做，改/删要先点开。本版给每张卡片加**长按操作面板**（首页顺手卡片 + 全帖条目通用），并给可发现性提示。

### 1. 长按弹出单条操作面板

- **触发**：在卡片 `.e-open` 上长按 460ms（位移 > 8px 取消，轻震 12ms）；桌面鼠标右键 / 长按同样触发（`contextmenu` 白名单里放行卡片区域）。
- **面板**：直接复用现有 `openChooser`（`.chooser-mask + .ch-item` 底部面板），标题取卡片主值（超 16 字截断），与「备份与恢复」「扫一扫」同一套 UI，不新增组件样式。
- **操作**（全部复用既有能力与文案）：
  - 抄下（`doHomeCopy(card, false)`，只抄主值）
  - 抄全部（仅当与主值不同才出现，`doHomeCopy(card, true)`）
  - 钉到顺手位 / 取消钉住（`toggleCardPin`，toast 与批量钉住同一文案）
  - 改这条（`openReader` + 直接进编辑态）
  - 删掉（`deleteCardWithUndo`，危险色 `.danger`，删后可撤销；详情页开着时同步关闭）
- **互斥**：理帖勾选模式下长按不抢交互（点条目就是勾选）；点「抄下 / 抄全部」快捷格不触发长按；长按松手后吞掉那一次 `click`，不会顺手进详情页。

### 2. 可发现性与触感

- 首页脚注追加「长按一条能钉住、改或删。」；全帖标题行（非理帖模式）追加「长按可操作」。
- `.e-open` 加 `user-select: none / -webkit-touch-callout: none`，长按不再选中文字或弹系统选择菜单。
- 长按触发轻震 12ms；面板沿用 `openChooser` 的 40ms 延迟执行，避免关闭动画与跳转撞车。

### 验证与发布

- `tests/run_all.py` **216 断言**（新增 v3.26 长按断言一条）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- APK：125 / 3.26.0 / sw v3.55.0；11,772,892 字节，MD5 `b05789da6362f60d4a74486c1f471c26`，签名 `00a57aa0…79e508e`（`assets/public` 与源码 MD5 一致）。
- **待办**：真机确认长按手感（460ms 阈值、滚动时不误触）、面板在深色/浅色下的观感（B-23）。


---

## v3.25.0 — 2026-12-22

> 真机上玻璃样式与参考图差距明显（壁纸清晰透出、一圈硬白描边、白字压在花纹上）：v3.24 只是「半透明 + 描边」的平面玻璃。本版改为**自绘毛玻璃底图**——用壁纸主色在应用进程合成一张模糊雾面背景，去掉描边，亮度按白字对比度自适应。

### 1. 毛玻璃底图（`GlassBackdrop.kt`，新增）

- 取色：`WallpaperManager.getWallpaperColors(FLAG_SYSTEM)`（API 26+，免权限）拿壁纸主色 / 次色 / 第三色；取不到时退回 `sys_accent / cw_g_scrim / cw_blue`。
- 合成：小画布铺底 + 三团径向柔光（颜色即壁纸配色，天然模糊观感）→ 采样平均亮度 → 反推墨色遮罩把合成亮度压到目标（不透明度 100% → `0.16`，白字约 5:1；亮壁纸也成立）→ 叠顶部白色高光（上亮下淡）→ `DST_IN` 按圆角裁四角（位图自带圆角，Android 11 及以下同样圆角）。
- 体积与缓存：上限 `384×224` ARGB_8888（约 344KB，避开 RemoteViews 传输上限）；按「壁纸配色 + 尺寸 + 圆角 + 不透明度」做 key 写 `cacheDir/cw_glass_bg.png`，壁纸换了 key 变即重绘。
- **仍是自绘，不是真模糊**：第三方 AppWidget 拿不到壁纸位图、也不能对壁纸 blur；但效果从「清晰透出」变成「磨砂透色」，观感与参考图一致方向。

### 2. 视图与色板

- `CwWidgetViews.kt`：`CwCard / CwBarCard` 增加 `glass: ImageProvider?` 参数，玻璃用 `background(glass, ContentScale.FillBounds)` 铺满底图；新增 `glassFor(ctx, snap, wDp, hDp, palette)`；2×2 与 4×1 各按自身尺寸出图。
- `WidgetSnapshot.kt` `CwPalette`：玻璃 `border = null`（去描边）、`radiusDp = 24`、白字层级 `#FFFFFF / 80% / 72%`→`#FFFFFF / 90% / 80%`；底色 `cw_g_scrim 62%` 仅作底图生成失败时的兜底。

### 验证与发布

- `tests/run_all.py` **215 断言**（新增 v3.25 一条；v3.24 断言里玻璃圆角 22→24）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- APK：124 / 3.25.0 / sw v3.54.0；11,771,615 字节，MD5 `77ed6bd402a943cd33d890ae1c2acabb`，签名 `00a57aa0…79e508e`（`assets/public` 与源码 MD5 一致）。
- **待办**：真机确认玻璃在彩色壁纸 / 亮壁纸上的观感与可读性（B-23）；壁纸更换后需等下次 App 打开或组件配置变化才重绘底图（无系统级壁纸变更广播可用）。


---

## v3.24.0 — 2026-12-22

> 桌面小组件新增多主题：设置页「卡片样式」可选 **墨条 / 玻璃 / 纸白 / 夜墨**，默认仍是墨条（老桌面不变样）；墨条标签/脚注顺带加深到 4.5:1。设计稿与对比度实测见 `docs/design/v3.24-小组件多主题四案.html`（按 ui-ux-pro-max 复核：Glassmorphism / 对比度 / 48dp 触控 / 8dp 节奏）。

### 1. 四套组件样式

- **甲 · 墨条（默认，不变）**：骨架不动（无描边、2×16 主色竖条、宋体主值、13dp 圆角）；只把标签与脚注加深——浅色 `cw_ink2 #8A867E→#6E6A63`（5.15:1）、`cw_ink3 #A6A49E→#6B6862`（5.32:1）；深色 `cw_d_ink2 #7E7C76→#B0ADA5`（7.92:1）、`cw_d_ink3 #5E5D59→#A19E97`（6.64:1）。
- **乙 · 玻璃**：22dp 圆角 + 1dp 白 22% 描边 + 42% 墨遮罩（`cw_g_scrim #12141A`）+ 白字。遮罩强度随 `widgetOpacity` 缩放。**真背景模糊做不到**（第三方 AppWidget 拿不到壁纸、RemoteViews 不支持 backdrop blur），玻璃是叠层模拟；亮壁纸下白字对比不足，设置页文案与 toast 已提示改选纸白/夜墨。
- **丙 · 纸白**：20dp 圆角 + 白底 `#FFFFFF` + 1dp 墨 7% 描边 + `#16181D` 主值 / `#5F6672` 标签 / `#6E7480` 脚注（5.78:1 / 4.69:1）。
- **丁 · 夜墨**：20dp 圆角 + 86% `#111318` 底 + 1dp 白 10% 描边 + `#F5F2EA` 主值 / `#B7B2A6` 标签 / `#9A958A` 脚注 / `#6E97FF` 竖条（8.79:1 / 6.23:1）。
- **明暗维度**：`widgetTheme`（跟随系统 / 浅色 / 深色）只影响墨条；玻璃 / 纸白 / 夜墨自带明暗。

### 2. 实现

- `app.js`：`DEFAULT_SETTINGS.widgetStyle='ink'`、`normalizeSettings` 白名单、设置页新增「卡片样式」行 `#segStyle`（墨条/玻璃/纸白/夜墨，点选即 `syncWidgetSnapshot()`）、快照 JSON 加 `style`。
- `WidgetStore.java`：新增 `KEY_STYLE="widget_style"` + `setStyle / getStyle`（白名单，默认 ink）。
- `WidgetPlugin.java`：`updateSnapshot` 读 `style` 并落库 + 写进快照。
- `WidgetSnapshot.kt`：`WidgetSnapshot.style` 字段；`CwPalette` 新增 `border / radiusDp`，`of(context, theme, opacity, style)` 返回四套色板（运行时按 `widgetOpacity` 叠加 alpha）。
- `CwWidgetViews.kt`：新增 `cwFill(fill, radiusDp)`、`CwCard`（Column 外壳）、`CwBarCard`（Row 外壳）——墨条无描边走原路径；其余样式「外层填描边色 + 1dp padding + 内层填底色」实现 1dp 描边（Glance 1.2 无边框修饰符、`background` 无 Brush，已用 javap 核实）；`cornerRadius(Dp)` 仅 Android 12+，低版本仍用 `cw_shape_round` 13dp 兜底。
- `res/values/colors.xml`：新增 `cw_p_* / cw_n_* / cw_g_scrim` 令牌；墨条 4 个 ink2/ink3 加深。

### 验证与发布

- `tests/run_all.py` **214 断言**（新增 v3.24 一条；更新 2 条旧断言：设置行 七→八行、`CwPalette.of` 多 `snap.style` 参数）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- APK：123 / 3.24.0 / sw v3.53.0；11,771,615 字节，MD5 `5e88f54ba7b4516eb5cbf73d6fb4fd8a`，签名 `00a57aa0…79e508e`（`assets/public` 五个文件与源码 MD5 一致）。
- **待办**：真机确认四套样式在 4×2 / 2×2 / 4×1 与拉伸后渲染正常，玻璃在深色与亮色壁纸上的实际观感（B-23）。


---

## v3.23.0 — 2026-12-22

> 修复「App 设为深色后每次打开都先闪一下浅色」。根因是主题要等 JS 异步链路（读卡片 → 读设置 → 解密 → applyDisplayPrefs）跑完才写 html[data-theme]，首帧仍是浅色 CSS；原生的启动页与 WebView 底色也都不跟主题。

### 修复

- **首帧同步应用主题**：`index.html` `<head>` 新增同步引导脚本（早于 CSS 与 `app.js`），读取明文外观缓存 `cardwallet.appearance.v1`（仅 `{t:'light'|'dark'}`，不含任何卡片或设置信息）立即写 `html[data-theme]`、根背景色、`color-scheme` 与 `meta theme-color`；缓存缺失时退回 `prefers-color-scheme`。
- **写入缓存**：`app.js` 新增 `persistAppearance(theme)`，在 `applyDisplayPrefs()` 每次解析出主题后落盘（值未变不写），并调用原生 `Theme.setResolvedTheme`；`applyDisplayPrefs` 同时把根背景色 / `color-scheme` 同步到 `<html>`，运行中切换不留旧底色。
- **原生首帧底色**：新增 `ThemePlugin`（`setResolvedTheme / getResolvedTheme`，存 `cw_theme` prefs，只有 light/dark 一个字符串）；`MainActivity.onCreate` 在 `super.onCreate` 之后立刻 `applyThemeBackground(ThemePlugin.resolvedDark(this))`——窗口背景、WebView 背景与最近任务标题栏统一取上次解析出的深浅，未记录时跟随系统 `uiMode`；运行中切换由插件回调同步。
- **启动页底色**：`colors.xml` 新增 `splash_bg`（浅 `#F2F5FA` / `values-night` 深 `#0F1115`）；新增 `values-v31/styles.xml` 给 Android 12+ 系统 SplashScreen 设 `android:windowSplashScreenBackground`；`capacitor.config.json` 遗留的 `#4f46e5` 启动底改为 `#f2f5fa`（三份副本同改）。
- **遗留色修正**：最近任务标题栏不再固定品牌紫 `0xFF4F46E5`，跟随主题深浅。

### 已知限制

- 系统浅色 + App 手动强制深色时，Android 12+ 的系统启动页（SplashScreen）由系统在 Activity 创建前绘制，无法运行时改色，仍会显示系统浅色底一瞬；WebView 内已无白闪。系统深色、或「外观主题=跟随系统」时全程无浅色帧。

### 验证与发布

- `tests/run_all.py` **213 断言**（新增 v3.23 两条：插件注册 ThemePlugin、闪屏修复契约；插件数 11 → 12）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- APK：122 / 3.23.0 / sw v3.52.0；11,754,289 字节，MD5 `992cf4450b584f1633b699678f4c42ae`，签名 `00a57aa0…79e508e`（`assets/public` 五个文件与源码 MD5 一致）。
- **待办**：真机验证深色冷启动无浅色帧（系统深色 / 强制深色 / 跟随系统三种组合）。


---

## v3.22.0 — 2026-12-19

> 安全加固一整轮（方案 B：百度 OCR 走 CloudBase 中转，客户端不再带密钥）+ 8 项加固 + 一轮代码评审与修复。
> 云函数 `cw-ocr-proxy` 已部署到 `cardwallet-trial-d9eee4772e4a829`（Nodejs20.19 / 20s / 256MB），环境变量 `BAIDU_OCR_AK / BAIDU_OCR_SK / OCR_DEVICE_DAILY=30 / OCR_GLOBAL_DAILY=800` 已配置，HTTP 路由 `/cw-ocr-proxy` 已创建；冒烟测试返回百度原始 JSON（`words_result`）。

### 1. OCR 改走 CloudBase 中转（客户端不再内置任何密钥）

- **删**：`DEFAULT_BAIDU_OCR` 内置 `apiKey/secretKey`、`DEFAULT_OCR_MONTHLY_LIMIT` 与本地计数。
- **加**：`cloudfunctions/cw-ocr-proxy/`（`index.js` + `package.json` + `cloudbaserc.json` + `README.md`）——POST `{path, image, params}`，密钥只读 `BAIDU_OCR_AK / BAIDU_OCR_SK` 环境变量；路径白名单（`accurate_basic / general_basic / idcard / bankcard / license / passport / webimage`）+ 参数白名单；按 `X-CW-Device`（随机设备号）与全局双限额（默认 30/设备/天、800/天）；token 进程内缓存；错误不回显内部细节。
- **客户端**：`OCR_PROXY_URL` 指向 `https://cardwallet-trial-d9eee4772e4a829-1252866541.ap-shanghai.app.tcloudbase.com/cw-ocr-proxy`；`getActiveOcrCreds()` 有用户自备密钥走 `direct`，否则走 `proxy`；`baiduOCRRequest` 按模式分流（proxied 走 `HttpNative.post` 带 `X-CW-Device`，直连保留旧流程）。429/404 给明确文案。

### 2. 其它安全加固（P0-2 / P1 / P2）

- **加密导出改用户口令**：`encryptBackupWithPassphrase`（PBKDF2-SHA256 210000 次 + 16B 盐 + AES-GCM，产物 `ENC2:`），导出时弹口令框 `openPassDialog`；导入 `ENC2:` 时输入同一口令；旧 `ENCW:`（内置密钥）只保留解密路径兼容旧文件并提示。`buildBackupForEncryption` 同时剔除 `lockPassword / baiduApiKey / baiduSecretKey`；删除不再使用的 `encryptBackupWithBuiltinKey`。
- **加密 fail-closed**：`encryptData` 不可用或失败返回 `null`（不再回退明文）；`save()/saveSettings()` 见 null 放弃写入并 toast；`decryptData` 加密不可用返回 `null`（不再把密文切前缀当明文）。
- **防截屏**：新增 `SecurityPlugin`（`setScreenSecurityCheck / getScreenSecurityCheck`，存 `cw_security` prefs，默认开），`MainActivity` 启动即 `FLAG_SECURE` + Android 13+ `setRecentsScreenshotEnabled(!block)`；设置页新行「防截屏」开关（`#swScreen`）。
- **剪贴板**：`ClipboardPlugin.writeText` / `WidgetCopyReceiver` 写入带 `EXTRA_IS_SENSITIVE`（API 33+ 系统预览隐藏；ClipDescription.setExtras 加 API 24 判断），并按 60s 自动清空（只清仍是本次写入的内容，SHA-256/摘要比对）；`ClipboardPlugin.clearIfOwn` 供外部调用。
- **Keystore**：`CryptoPlugin` 新生成密钥加 `setUnlockedDeviceRequired(true)`（API 28+；仅影响新密钥，不动老密钥以免数据无法解密）。
- **HttpNative 域名白名单**：只允许 `aip.baidubce.com`、`dav.jianguoyun.com` 与 `*.app.tcloudbase.com`，且强制 https；其余 `reject`。
- **FileProvider 收窄**：`file_paths.xml` 只留 `cache-path`（删 `external-path path="."`）。
- **其它**：删掉启动时 `console.error` 细节输出；缓存 token 不再带 `isDefault`。

### 3. 代码评审与修复

- 评审发现并修复：`ClipboardPlugin` 摘要 `String.format("%02x", b)` 字节符号扩展（改 `b & 0xFF`）；`clearIfStillOurs` 用 `getApplicationContext` 避免 handler 持 Activity 引用；`WidgetCopyReceiver` Kotlin `cm.hasPrimaryClip` 缺括号（编译失败已修）；`ClipDescription.setExtras` 在 API < 24 不存在（加版本判断）；`openPassDialog` 去掉内联 style（样式门禁回 0）；`encryptBackupWithBuiltinKey` 死代码清理。

### 验证与发布

- `tests/run_all.py` **211 断言**（更新 4 条旧断言：插件 11 个 / 设置七行 / 备份口径 / OCR 凭据；新增 v3.22 安全契约一条）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- 无头 Edge 实测：设置页七行与「防截屏」开关正常；备份加密导出弹口令框。
- APK：121 / 3.22.0 / sw v3.51.0；11,747,418 字节，MD5 `4be1b97b376ebd0bd2cc7cc6521c2257`，签名 `00a57aa0…79e508e`。
- **部署验证**：`tcb fn deploy cw-ocr-proxy --dir . --force` 成功；`tcb config update fn cw-ocr-proxy` 推送 4 个环境变量（timeout 20s / 256MB / Nodejs20.19 / handler index.main）；`tcb gateway route add --path /cw-ocr-proxy` 创建路由；`curl` 冒烟：非法路径 → `path_not_allowed`、过短图片 → `bad_image`、真实图片 → 百度 `words_result`。
- **待办**：真机验证 `FLAG_SECURE`、`EXTRA_IS_SENSITIVE`、剪贴板定时清空、Keystore `setUnlockedDeviceRequired`、扫一扫端到端（B-23）。

---

## v3.21.0 — 2026-12-19

> 应用名从「信息卡包」改为「随身帖」——与 App 内书眉、锁屏标题、小组件落款统一；另调研了各厂商负一屏添加小组件的路径（见 `docs/research/负一屏小组件接入调研-2026-12-19.md`）。

### 应用改名「随身帖」

- **Android 名**：`strings.xml` `app_name` / `title_activity_main` 改「随身帖」；`capacitor.config.json`（02 配置源 + 03 工程资产）`appName` 同步改。
- **PWA**：`index.html` `<title>随身帖</title>`、`apple-mobile-web-app-title` 改「随身帖」；`manifest.json` `name` / `short_name` 改「随身帖」。
- **文档 / 下载页**：`README.md`、`docs/需求整理.md`、`docs/README.md` 标题改「随身帖」；`04-APK产物/download.html` `<title>` 与 `<h2>` 改「随身帖」；`app.js` 头注释同步。
- 小组件名称仍为「随身帖 · 顺手三张 / 顺手一张 / 快捷条」（符合 Xiaomi 规范「应用名称·小部件名称」且与 App 名不同）。
- **负一屏调研**：`docs/research/负一屏小组件接入调研-2026-12-19.md`——荣耀负一屏只收上架荣耀快服务的卡片（仅加 meta-data 进不了）；小米 / OPPO / vivo 负一屏可加原生 AppWidget；华为 HarmonyOS 5+ 不支持安卓 AppWidget。四家用户添加入口与门槛见报告。

### 验证与发布

- `tests/run_all.py` **209 断言**、`tests/now-rules.test.cjs` 259、六项样式门禁全过。
- APK：120 / 3.21.0 / sw v3.50.0；11,745,097 字节，MD5 `0334ea0fe421c4e827e7f7f9c19a9ff7`，签名 `00a57aa0…79e508e`；`aapt2 dump badging` 确认 `application-label:'随身帖'`；APK 内 `<title>随身帖</title>`、`app.js` MD5 与源码一致。
- **未做**：荣耀 / vivo 的 widget meta-data 尚未写入 Manifest（报告 P0/P1 建议，待确认后做）。

---

## v3.20.0 — 2026-12-19

> 两条反馈：① 账号类卡片的密码一直看不到/抄不出，这不是密码管理器，只是图方便；② 点进详情、点修改应看到全部信息，抄全部也应抄出全部信息。

### 1. 详情页 = 全部信息（不再打码、不再按住细看）

- **主值完整显示**：`readHTML` 主值改为 `fullValue(card, pk, raw)`（银行卡 / 信用卡 / 会员卡 / 交通卡号四位分组；其余原样），`data-secret="0"`、提示改「轻点抄下」——详情页不再显示 `6217 •••• 1100` 这类脱敏值，也不再需要「按住 300ms 看全号」。首页列表 `digest()` 仍保持脱敏摘要（防旁人一眼看到）。
- **密码行**：`readHTML` 字段行不再过滤 `password`；密码行渲染为 `••••••` + 右侧小眼睛按钮（`data-pw-toggle`，`aria-pressed` / `aria-label` 同步「查看密码 / 隐藏密码」），点一下切明文、再点回到掩码。`togglePwEye()` 统一处理详情行（`.rf-pw` 的 `data-pw`）与编辑框（`.ef-pw` 的 `type=password/text`）。
- **CVV 等全部字段**：`readHTML` 行过滤只剩 `f.k !== pk`（不再排除 `HIDDEN_EDIT_KEYS`），信用卡 CVV 在详情页直接显示。

### 2. 修改 / 写一条 = 全部字段可看可改

- `fieldFormHTML` 不再过滤 CVV（`fieldDefs(kind)` 全量输出）；密码输入框用 `.ef-pw` 包裹（`type="password"` 默认掩码 + 右侧小眼睛 `data-pw-toggle`）；字段外壳 `<label>` 改 `<div class="ef">` 避免按钮嵌套在 label 里误触发。
- 新增 `.rf-eye / .rf-pw` 与 `.ef-pw / .ef-eye` 样式（全部走令牌，无裸色；图标 `stroke: currentColor`）；`bindStaticEvents` 用 document 事件委托绑定 `[data-pw-toggle]`，详情 / 修改 / 写一条确认表单三处动态生成的组件共用。

### 3. 抄全部 = 全部信息

- `copyAllText` 删除 `if (HIDDEN_EDIT_KEYS.has(f.k) || f.k === 'password') return;`，按字段定义逐行输出「标签：值」，含密码与 CVV；账号类首页摘要副行 `密码已存` 改为 `含密码`（详情内可看）。

### 验证与发布

- `tests/run_all.py` **209 断言**（v3.5 账号、B1 阅读、抄全部三条旧断言更新为 v3.20 契约；新增「修改表单全部字段 + 小眼睛样式」断言）；`tests/now-rules.test.cjs` 259；六项样式门禁全过（`.rf-eye / .ef-eye` 无裸色）。
- 无头 Edge 实测：账号卡片详情显示平台 / 账号 / 密码（`••••••` + 眼睛）/ 绑定手机 / 绑定邮箱 / 备注；点眼睛变 `Abc123456!`；修改表单密码输入框带小眼睛且可切明文。
- APK：119 / 3.20.0 / sw v3.49.0；11,745,133 字节，MD5 `90eee23abb8197a0c582525a13eac3ad`，签名 `00a57aa0…79e508e`；APK 内 `assets/public/app.js` 与源码 MD5 一致。
- **未做**：真机 WebView 中密码行眼睛的触控范围、输入框小眼睛在软键盘弹出时的位置需真机确认（B-23）。

---

## v3.19.0 — 2026-12-19

> 三条真机反馈：① 改组件主题桌面仍不刷新（v3.18 加的 `syncWidgetSnapshot()` 没根治）；② 组件要支持设置透明度；③ App 本身要支持主题设置。

### 1. 主题不刷新的真正根因：Glance 运行中的 session 不会重读快照

- **根因**：`updateAll()` 对仍在运行的 Glance session 只发 `UpdateGlanceState` 事件 → 触发重组合；旧实现把 `WidgetSnapshot.load()` 放在 `provideGlance` 里、被 `provideContent { CwWideContent(snap) }` 闭包捕获，重组合时不会重新执行 `provideGlance`（`runGlance` 在 `remember` 里不会重跑）。session 存活期间（最近一次交互后约 45s，或进程内 session 未关）`currentState` 不变 → 画面保持旧主题；只有 session 关闭后 WorkManager 重启才读到新快照。
- **修法**：`WidgetSnapshot.kt` 新增 `CW_REV_KEY = longPreferencesKey("cw_rev")`；`WidgetRenderer.updateAll` 先用 `updateAppWidgetState(app, gid) { prefs -> prefs[CW_REV_KEY] = rev }` 把新版本号写进每个组件自己的 Glance Preferences 状态，再 `updateAll`；`CwWidgetProviders.kt` 三款 `provideGlance` 改 `provideContent { CwSnapshotContent { snap -> CwXxxContent(snap) } }`——`CwSnapshotContent` 在组合内 `currentState<Preferences>()[CW_REV_KEY]` + `remember(rev) { WidgetSnapshot.load(appContext) }`。运行中 session 收到状态变更立即重组合、重新读快照。

### 2. 组件透明度（30~100%，默认 100）

- **设置**：设置页新增「组件不透明度」`#segOpacity`（100% / 85% / 70% / 50%），`DEFAULT_SETTINGS.widgetOpacity = 100`，`normalizeSettings` 钳制 30~100；`syncWidgetSnapshot` 带 `opacity`。
- **原生**：`WidgetPlugin.updateSnapshot` 读 `opacity`（钳制 30~100）写 `snap.put("opacity", opacity)` + `WidgetStore.setOpacity`；`WidgetStore` 新增 `KEY_OPACITY = "widget_opacity"`、`setOpacity/getOpacity`；`WidgetSnapshot` 新增 `opacity` 字段；`CwPalette.of(context, theme, opacityPercent)`——100% 档仍用资源 ID（保留 Android 12+ 动态取色）；<100% 时背景 `context.getColor(bgRes)` 解析后按 `(pct*255+50)/100` 叠 alpha，构造 `ColorProvider(Color(argb))`（资源引用无法叠透明度），文字 / 竖条仍走资源引用；三款内容改 `CwPalette.of(LocalContext.current, snap.theme, snap.opacity)`。

### 3. App 外观主题（跟随系统 / 浅色 / 深色）

- **令牌**：`styles-src/tokens.css` 追加 `html[data-theme="dark"]` 全量覆盖（`color-scheme: dark`；页底 `#0f1115` / 卡片 `#171a21` / 主色 `#6e97ff` / 字 `#f2f4f7` / 线 `#262c38` / 阴影与遮罩改黑底系；`btn`/`seg`/`toast`/锁屏键盘/危险色同步），零组件规则改动；`styles.css` 已 `merge-styles.sh` 合成。
- **逻辑**：`DEFAULT_SETTINGS.appTheme = 'system'`；`applyDisplayPrefs` 按 `resolveAppTheme()` 写 `document.documentElement.dataset.theme` + 更新 `<meta name="theme-color">`；`matchMedia('(prefers-color-scheme: dark)')` 监听系统切换（system 档自动跟随）。设置页在应用锁与字体大小之间新增「外观主题」`#segAppTheme`（跟随系统 / 浅色 / 深色）。

### 验证与发布

- `tests/run_all.py` **208 断言**（新增 v3.19 三条契约：主题即时刷新 / 组件透明度 / App 主题；旧断言更新：`provideContent { CwSnapshotContent {`、`ColorProvider(bgRes)`、`listOf(WidgetWide(), WidgetSmall(), WidgetBar())`、设置六行）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- 无头 Edge 实测：`appTheme=dark` 时首页与设置面板为深色（深底、浅字、蓝色主按钮、新设置行正常）。
- APK：118 / 3.19.0 / sw v3.48.0；11,743,920 字节，MD5 `6588c89a212b100ef0716226feff73f0`，签名 `00a57aa0…79e508e`；APK 内 `assets/public/app.js` 与源码 MD5 一致、`styles.css` 含深色令牌。
- **未做**：本机无 Android 设备，主题切换后运行中 session 立即刷新、透明度在桌面的实际观感、App 深色在真机 WebView 的最终效果需真机确认（B-23）。

---

## v3.18.0 — 2026-12-19

> 两条真机反馈：① 4×2 组件两行下面留了一块明显空白，且只能 4×2 / 4×4，要支持 4×3；② 在 App 设置里切换小组件主题后，桌面组件不立即跟着换。

### 1. 行均分剩余高度 + 支持 4×3（及 4×5）

- **底部空白根因**：桌面把实际高度拉到比响应式断点高（实际 ~190dp，命中 158 档），内容按 48dp 固定行高画完只有 142dp，剩下的空间没人占。
- **修法**：`CwWideContent` 每行包一层 `Box(GlanceModifier.fillMaxWidth().defaultWeight().clickable(action), contentAlignment = Alignment.CenterStart)`——`defaultWeight` 让行**均分 Column 的剩余高度**（RemoteViews 按真实高度测量，不管实际比断点多高都占满），行内内容垂直居中；整行 Box 仍是唯一热区（`InkRow` 改为纯展示）。脚注仍只在断点余量 ≥ 18dp 时出现。
- **4×3 / 4×5**：`widget_wide_info.xml` `maxResizeWidth 360→460dp`、`maxResizeHeight 260→460dp`（此前高度上限卡住 4×3 及以上）；`WIDE_BUCKETS` 由 11 档扩到 14 档（110 → 422dp，步进 24dp）：110→1 / 134→1+脚注 / 158→2 / **182→2+脚注** / 206→3 / **230→3+脚注（4×3）** / 254→4 / 278→4+脚注 / 302→5 / 326→5+脚注 / 350→6 / 374→6+脚注 / 398→7 / 422→7+脚注；描述文案改「4×2 起 · 随手帖：可拉高到 4×3 / 4×4 / 4×5，条数随高度增加」。

### 2. 切换组件主题立即刷新桌面

- **根因**：设置里 `#segWidget` 点击只做 `state.settings.widgetTheme = …; saveSettings(); renderSettingsBody(); toast(…)`，**没有调用 `syncWidgetSnapshot()`**——原生 `WidgetStore.setTheme` 与 `WidgetRenderer.updateAll` 根本没被触发；要等切后台触发 `visibilitychange` 才碰巧同步。
- **修法**：点击后立即 `syncWidgetSnapshot()` → `WidgetPlugin.updateSnapshot` 写 `widget_theme` + 快照 → `WidgetRenderer.updateAll` 重绘三款组件；设置页提示「组件外观：…」与桌面同步变化。

### 验证与发布

- `tests/run_all.py` **205 断言**（v3.17 热区断言改为 `defaultWeight().clickable(action)`，新增 v3.18 契约：行均分盒、14 档断点、`maxResize 460dp`、`4×3` 文案、切主题调 `syncWidgetSnapshot`）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- APK：117 / 3.18.0 / sw v3.47.0；11,742,315 字节，MD5 `b236ae14a2f16ac9742378ac4d309d01`，签名 `00a57aa0…79e508e`；`aapt2 dump xmltree` 确认 `maxResizeWidth/Height=460dp`、`targetCellWidth=4 / targetCellHeight=2`；APK 内 `assets/public/app.js` 与源码 MD5 一致。
- **未做**：本机无 Android 设备，4×3 拉伸档位、实际高度下是否无底部空白、切主题后桌面刷新延迟需真机确认（B-23）。

---

## v3.17.0 — 2026-12-19

> 用户选定设计稿 v3.18 **乙案「墨条」**，同时修掉截图里的两个功能问题：① 整行点击与右侧「抄」方框绑同一个动作（重复）；② 点「抄」后 Toast 慢、连点越来越慢。

### 组件视觉 · 乙案「墨条」（三款同一语言）

- **删掉每行右侧的「抄」方框**（`CopyBox`、`cwTile`、`Hairline` 全部移除）：四行四枚重复小方框是上一版被批「丑」的结构性原因；改为**行首一根 2×15 主色竖条**（`InkBar`，只是「可抄」标记、不可点、不占热区），**整行是唯一热区**。头部 `InkHeader` 左「随身帖」落款 + 右「共 N 张 ›」（点击仍走 `library` 翻全帖）。
- **三款统一**：4×2 `InkRow`（无衬线标签 9.5sp + 宋体主值 18.5sp 加粗，行高 48dp，无分隔线，靠行距与竖条对齐成节奏）；2×2 同款头部 + 竖条 + 20sp 宋体主值（最多两行）+ 底注「点一下抄」；4×1 快捷条改为**无框、无底色、无分隔**，图标 17dp 在上、10.5sp 无衬线标签在下，四等分居中（每键约 80×76dp，全高 `fillMaxHeight()` 热区，无描边方框的笨重感，也不误触）。
- **色板精简为 5 个语义色**（`CwPalette` 只留 `bg / ink / ink2 / ink3 / accent`）：浅色 `#FBFAF7 / #1A1A19 / #8A867E / #A6A49E / #2563EB`，深色 `#17181A / #F5F2EA / #7E7C76 / #5E5D59 / #4F7CF7`；`sys_*` 四套限定符同步精简（values / values-night / values-v31 / values-night-v31，仍走壁纸动态取色）；删除 `cw_soft / cw_line_soft / cw_outline / cw_d_*` 对应项与 `drawable/cw_shape_tile.xml`。
- **动态条数重算**：乙案每行 48dp（无分隔线），`wideRowsForHeight` 扣 24（上下 padding）+ 16（头部）+ 6（间距）；`WIDE_BUCKETS` 改为 11 档步进 24dp（110/134/158/182/206/230/254/278/302/326/350）→ 110→1 条 / 134→1+脚注 / 158→2 / **182（4×2）→2 条+脚注** / 206→3 / 230→3+脚注 / 254→4 / 278→4+脚注 / 302→5 / 326→5+脚注 / 350→6。
- **预览图重绘**：`widget_preview_{wide,small,bar}.png` 按乙案重画（wide 320×160：2 条 + 脚注；small 160×160；bar 320×80 图标上字下）。

### 交互与性能修正（用户截图两条）

- **去重**：`InkRow` 只绑一个热区（整行 `clickable(action).padding(vertical = 4.5.dp)`），不再有第二处可点；锁屏时整行 = `openAction("card:<id>")` 解锁直达。`copyAction(id)` 也去掉了无用的 label 参数。
- **提速**（`WidgetStore.java` + `WidgetCopyReceiver.kt`）：① `ensureKey()` 加 `SecretKey` 进程内缓存（`KeyStore.load(null)` 只付一次）；② 解密结果按 id 缓存 60s（`COPY_CACHE` / `COPY_CACHE_TTL = 60000L`），`putCopyValue` 时用推送过来的明文预热；③ 应用锁开关单独存布尔键 `pin_enabled`（`setPinEnabled / isPinEnabled`），抄写热路径不再解析整段快照 JSON；④ Toast 改单例 `lastToast?.cancel()` 再 show，避免系统 Toast 队列串行排队导致「连点越来越慢」；⑤ 写入剪贴板后立即 12ms 轻震（`VibrationEffect.createOneShot(12L, 96)`，Manifest 增 `android.permission.VIBRATE`），反馈不依赖后台 Toast 是否被限流。

### 验证与发布

- `tests/run_all.py` **204 断言**（v3.12/v3.13 断言同步 5 色色板与 48dp 行高，新增 v3.17 乙案视觉 / 快捷条 / 去重提速三条契约）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- APK：116 / 3.17.0 / sw v3.46.0；11,742,207 字节，MD5 `cadfcd8123127f815630103774388ab9`，签名 `00a57aa0…79e508e`；清单含 `VIBRATE` 与 `.WidgetCopyReceiver`，DEX 含 `CwWidgetViewsKt / WidgetCopyReceiver / WidgetStore`；APK 内 `assets/public/app.js` 与源码 MD5 一致。
- **未做**：本机无 Android 设备，乙案真机观感、整行点击抄写与 Toast 速度、快捷条触控热点、各档条数需真机确认（B-23）。

---

## v3.16.0 — 2026-12-19

> 两条真机反馈：① 点小组件里的「抄」没有复制，直接跳进 App；② 4×1 快捷条按钮太小、容易误触。

### 1. 「抄」改回同步广播，修复点了进 App

- **根因**：Glance 的 `actionRunCallback` / `ActionCallback` 在 `ActionCallbackBroadcastReceiver.onReceive` 里用 `goAsync(Dispatchers.Default)` **异步**执行回调，`onReceive` 先返回——Android 10+ 此时应用已失去焦点，`ClipboardManager.setPrimaryClip` 被系统拒绝（SecurityException）；`WidgetCopyAction` 的 catch 兜底又 `launchApp("card:<id>")`，用户看到的就是「点了抄直接进 App」。v3.6~v3.12 的 `PendingIntent` 广播是同步 `onReceive`，所以当年能复制成功。
- **修法**：新增 `WidgetCopyReceiver : BroadcastReceiver`（Manifest 注册 `exported=false`）：`onReceive` 内同步完成「应用锁检查 → `WidgetStore.getCopyValue` 解密 → `setPrimaryClip` → `addPendingCopy` → Toast『已抄下』」，失败/无密文才回退 `card:<id>`；`CwWidgetViews.kt` 的 `copyAction` 改为 `actionSendBroadcast(WidgetCopyReceiver.intentFor(ctx, id, label))`，删除 `WidgetCopyAction : ActionCallback` 与 `KEY_CARD_ID / KEY_CARD_LABEL`。
- 行为与 v3.12 一致：锁屏态在渲染阶段就走 `openAction("card:<id>")`，不经过复制接收器。

### 2. 4×1 快捷条防误触（精致但不小）

- **改版**：四键从「图标 + 文字 + 发丝竖线」改为与「抄」方框同源的**细线方框 + 内衬底色**（外框 `cwTile(outline, 7dp)`、1dp 描边、内层 `cwTile(bg, 6dp)`），键间留 **6dp 空隙**、边界清楚；键高 `.fillMaxHeight()` 撑满组件（4×1 约 60~75dp 高、每键约 70dp 宽，触控面积远大于 48dp 下限）；图标 15dp、宋体标签 12sp、内边距 5dp；根容器 padding 水平 10dp / 垂直 7dp。
- **预览**：`widget_preview_bar.png` 同步重绘为四枚细线方框键；另外清理了仓库 `drawable-nodpi` 里误生成的 `widget_preview_wide.miora`（非图片扩展名，会阻断资源合并）。

### 验证与发布

- `tests/run_all.py` **203 断言**（新增 v3.16 同步广播复制契约与快捷条防误触契约，v3.12/v3.14 对应断言更新）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- APK：115 / 3.16.0 / sw v3.45.0；11,745,659 字节，MD5 `7c6ed9252387e5e0f48c54919c0456c5`，签名 `00a57aa0…79e508e`；Manifest 含 `.WidgetCopyReceiver`、DEX 含 `WidgetCopyReceiver`；APK 内 `assets/public/app.js` 与源码 MD5 一致。
- **未做**：真机确认点「抄」复制成功且不跳 App、快捷条触控手感（B-23）。

---

## v3.15.0 — 2026-12-19

> 修复用户真机反馈：4×2 组件只显示 1 条、下方大片留白。根因：v3.13 用的 `SizeMode.Exact` 依赖桌面把真实尺寸写进 `OPTION_APPWIDGET_SIZES`（或 min/max 宽高），HyperOS 上拿到的是 provider 的 `minHeight` 110dp——按 110dp 算只够 1 条（外加脚注），组件被拉高后内容不跟着长。

### 组件尺寸响应：Exact → Responsive 显式断点

- **`WidgetWide` 改 `SizeMode.Responsive(WIDE_BUCKETS)`**：显式声明 9 档高度断点（宽统一 180dp，适配最小可缩宽度；高度 110 → 350dp、步进 30dp）。Android 12+ 由 Glance 直接按本表逐档组合成多尺寸 RemoteViews，桌面按实际高度挑「能装下的最大档」，不再依赖桌面回传的尺寸选项；Android 12 以下走 `extractOrientationSizes + findBestSize`。
- **每档条数**（`wideRowsForHeight` 不变：扣 26+16+4，首行 45dp、之后每行 +46dp）：110→1 条（+脚注）；140/170→2 条；200→3 条；230/260→4 条；290/320→5 条；350→6 条。4×2（约 170~185dp）至少 2 条，4×3 约 4 条，4×4 约 5 条，空间基本占满。
- 2×2（单条固定）与 4×1（四键固定）维持默认 `SizeMode.Single`，不受影响。

### 验证与发布

- `tests/run_all.py` **202 断言**（v3.12 组件断言与 v3.13 动态条数断言改 `SizeMode.Responsive(WIDE_BUCKETS)` 并断言 9 档断点）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- APK：114 / 3.15.0 / sw v3.44.0；11,745,029 字节，MD5 `132c3dcc2160f8ae324e4ee83631c03a`，签名 `00a57aa0…79e508e`；DEX 含 `WIDE_BUCKETS`；APK 内 `assets/public/app.js` 与源码 MD5 一致。
- **未做**：本机无 Android 设备，拉伸后各档实际条数需真机确认（B-23）。

---

## v3.14.0 — 2026-12-19

> 用户选定设计稿 v3.17 **丁案「留白」**，三款桌面小组件（4×2 随手帖 / 2×2 顺手一张 / 4×1 快捷条）统一换成留白语言：无头部底色、无胶囊、无实心蓝块；宋体只负责主值与品牌落款，说明小字一律无衬线；发丝线分隔；抄写钮是一枚 26dp 细线方框里的「抄」。

### 组件视觉 · 丁案「留白」（三款同一语言）

- **色板**：浅色 `cw_bg` 暖纸白 #FAF8F3 / `cw_ink` #1B1B1D / `cw_ink2` #8F8D88 / `cw_ink3` #A6A49E / `cw_line_soft` #E9E7E1 / 新增描边色 `cw_outline` #C2C1BD；深色 `cw_d_bg_start` #0F1012 / `cw_d_ink` #F4F1EA / `cw_d_ink2` #7D7B76 / `cw_d_ink3` #5E5D59 / `cw_d_line_soft` #222326 / `cw_d_outline` #4F4F50；跟随系统四套限定符同步（`sys_outline` 加入 values / values-night / values-v31 / values-night-v31，v31 以系统中性色为主，壁纸 Accent 只留给空态文字）。
- **布局（`CwWidgetViews.kt` 重写）**：头部改为 `QuietHeader`（左「随身帖」宋体小字 + 右「翻全帖 ›」淡字，去掉圆形「存」印记与胶囊底）；`WideRow` kicker 10sp 无衬线 → 主值 18.5sp 宋体加粗 → 右侧 `CopyBox`；`CopyBox` 为 26dp 细线方框（外描边 1dp `palette.outline` + 内衬底色 + 居中宋体「抄」，应用锁时显示「›」）；行间与脚注上方用 1dp 发丝线；4×2 有余量时显示脚注「共 N 张 · 点一下抄下」（快照新增 `total`）；2×2 同款头部 + kicker + 20sp 宋体主值（最多两行）+ why 脚注 + 细线「抄」框；4×1 快捷条去掉实心胶囊，四键等宽「图标 + 宋体小字」并用 1dp 发丝竖线隔开，不再有主次填色。
- **低版本兜底**：新增 `drawable/cw_shape_tile.xml`（3dp 圆角方块）+ `GlanceModifier.cwTile`，Android 12 以下细线框 / 快捷条键用着色形状兜底；删除不再使用的 `cw_shape_oval.xml`。
- **动态条数适配新行高**：`wideRowsForHeight` 改按丁案估算（扣 26 上下 padding + 16 头部 + 4 间距；首行 45dp、之后每行 +1dp 发丝线），4×2 约 3 条 / 4×3 约 4 条 / 4×4 约 5 条；脚注仅在余量 ≥ 18dp 时显示。
- **预览图**：三张 `widget_preview_{wide,small,bar}.png` 按丁案重绘（640×320 / 320×320 / 640×160，resvg 生成，三张 MD5 各异）。

### 验证与发布

- `tests/run_all.py` **202 断言**（v3.12 视觉断言改 `cw_shape_tile`、删 `cw_shape_oval` 要求；v3.13 行高公式断言更新；新增 v3.14 丁案视觉契约）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- APK：113 / 3.14.0 / sw v3.43.0；11,745,033 字节，MD5 `0baf2bfe8785ff3334dc868ba3ee597b`，签名 `00a57aa0…79e508e`；`aapt2 dump resources` 见 `drawable/cw_shape_tile`、`color/cw_outline`、新 `widget_preview_wide`；APK 内 `assets/public/app.js` 与源码 MD5 一致。
- **未做**：本机无 Android 设备，丁案在桌面上的宋体渲染、三款观感与拉伸后条数需真机确认（B-23）。

---

## v3.13.0 — 2026-12-19

> 修复用户真机反馈：桌面 4×2 组件拉大后仍固定显示 2 条。根因：① 快照只推顺手 top3；② Glance 默认 `SizeMode.Single` 按最小尺寸组合一次，resize 不重绘；③ 渲染写死 `forEach` 全部条目、不看高度。现改为按当前高度动态算条数。

### 动态条数（拉伸自适应）

- **快照扩到 12 条**：`app.js` `syncWidgetSnapshot` `recs.slice(0, 3)` → `slice(0, 12)`；`WidgetPlugin.updateSnapshot` 循环 `i < 12`；`WidgetSnapshot.load` `minOf(arr.length(), 12)`（最多存 12 条展示值 + 加密副本，顺手位顺序不变）。
- **Wide 启用精确尺寸**：`WidgetWide` `override val sizeMode: SizeMode = SizeMode.Exact`——桌面拉伸哨兵时 Glance 按新尺寸重新组合。
- **按高度算条数**：`CwWidgetViews.kt` 新增 `wideRowsForHeight(height, total)`：扣除上下 padding 24 + 头部 20 + 头部到首行 9；首行 40dp、之后每行 +12dp（6 + 1dp 发丝线 + 6）→ 4×2 约 150–180dp 显示 2 条，4×3 约 3–4 条，4×4（260dp+）约 5 条；至少 1 条，不超过快照条数；`snap.items.take(rows)` 渲染。
- **设计稿（待选定）**：`docs/design/v3.17-小组件质感四案.html`——参考微信读书小卡片质感（墨底 / 暖纸、衬线大字、描边方框单字、大留白）出甲「夜读」/ 乙「书页」/ 丙「索引」/ 丁「留白」四案，各展示 4×2 与 4×4 条数变化，尚未改生产视觉。

### 验证与发布

- `tests/run_all.py` **201 断言**（v3.6 JS 快照断言补 `recs.slice(0, 12)`、v3.12 组件断言补 `SizeMode.Exact`、新增 v3.13 动态条数契约）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- APK：112 / 3.13.0 / sw v3.42.0；11,792,928 字节，MD5 `1677f3c36febe6fea68d3fd248ca743d`，签名 `00a57aa0…79e508e`；`dexdump` 见 `WidgetWide / CwGlanceReceiver / WidgetCopyAction`；APK 内 `assets/public/app.js` 与源码 MD5 一致。
- **未做**：本机无 Android 设备，拉伸后条数变化、四案观感均需真机 / 浏览器确认。

---

## v3.12.0 — 2026-12-19

> 桌面小组件按 **方案 B** 迁到 **Jetpack Glance 1.2**（Kotlin 2.1.20 + Compose 编译器插件）：三款组件的 RemoteViews 手绘布局与逐控件 `setInt / setTextColor` 着色全部删除，改为 Composable 声明式渲染；外观默认改为「跟随系统」——Android 12+ 走 `@android:color/system_accent1_*` / `system_neutral*` 壁纸动态取色与深浅色，Android 12 以下走 `values-night` 品牌色兜底；纯色平铺 + 系统卡片圆角，去掉渐变 / 描边。

### 桌面小组件迁 Jetpack Glance（方案 B）

- **依赖与工具链**：根 `build.gradle` 增 `org.jetbrains.kotlin:kotlin-gradle-plugin:2.1.20` 与 `compose-compiler-gradle-plugin:2.1.20`；`app/build.gradle` 应用 `org.jetbrains.kotlin.android` / `org.jetbrains.kotlin.plugin.compose`，`kotlinOptions.jvmTarget = '21'`（对齐 `capacitor.build.gradle` 末尾写入的 Java 21），新增 `androidx.glance:glance-appwidget:1.2.0`（不引 glance-material3）。
- **Kotlin 新文件**：`CwWidgetViews.kt`（`CwWideContent / CwSmallContent / CwBarContent` 三款 Composable + `cwRoot / cwRound / cwOval` 修饰符 + `routeIntent` 路由 Intent + `copyAction` 回调参数）；`CwWidgetProviders.kt`（`WidgetWide / WidgetSmall / WidgetBar : GlanceAppWidget` + `provideGlance`、`CwGlanceReceiver`、三个 Provider、`WidgetCopyAction : ActionCallback`）；`WidgetSnapshot.kt`（快照模型 + `CwPalette`）；`WidgetRenderer.kt`（`object WidgetRenderer`，`@JvmStatic updateAll` 后台 Scope 依次 `updateAll` 三款）。删除 `WidgetRenderer.java / CwWidgetBase.java / WidgetActionReceiver.java`。
- **行为保持**：Provider 类名（`WidgetWideProvider / WidgetSmallProvider / WidgetBarProvider`）不变，桌面上已添加的旧组件升级后继续绑定；未开应用锁点卡片 / 抄写钮走 `actionRunCallback<WidgetCopyAction>`（解密主值 → 剪贴板 → `addPendingCopy` → Toast「已抄下」，失败回退 `card:<id>`）；应用锁开启只显示 `••••••••`，点击改 `actionStartActivity` 直达 `card:<id>` 解锁；「翻全帖 / 翻 ›」与快捷条四键（扫一扫 / 粘贴板 / 写一条 / 翻全帖）仍走 `cardwallet://action?route=…` data URI + extra；空态文案与 2×2 脚注（`为何 · 点一下抄`）不变。

### 适配系统主题

- **三档色板**：设置仍为「跟随系统 / 浅色 / 深色」，**默认改为跟随系统**（`DEFAULT_SETTINGS.widgetTheme='system'`、`WidgetStore.getTheme` / `WidgetPlugin` 缺省同为 `system`）；`CwPalette.of(theme)` → light 用 `cw_*`、dark 用 `cw_d_*`、system 用 `sys_*`，全部以资源 ID 构造 `ColorProvider`。
- **system 令牌四套限定符**：`values/colors_sys.xml`（品牌浅色兜底）、`values-night/colors.xml`（品牌深色兜底，仅 `sys_*`）、`values-v31/colors.xml`（`system_neutral1_10 / neutral1_900 / accent1_600 / accent1_100 / neutral2_100 …`）、`values-night-v31/colors.xml`（`system_neutral1_900 / neutral1_100 / accent1_200 / accent1_700 …`）。Android 12+ Glance 把资源引用写进 RemoteViews（`setViewBackgroundColorResource` / `setTextViewTextColorResource` / `setImageViewColorFilterResource`），桌面进程按系统主题与壁纸解析；12 以下 `CwGlanceReceiver.onReceive` 监听 `CONFIGURATION_CHANGED` → `goAsync()` + 三款 `updateAll` 重绘，三个 receiver 的 intent-filter 保留。
- **视觉对齐系统卡片**：纯色平铺（无渐变 / 描边 / 投影）；根容器 `cornerRadius(R.dimen.cw_widget_radius)` + `appWidgetBackground()`，圆角 `values/dimens.xml` 12.67dp、`values-sw411dp/dimens.xml` 14.48dp；Android 12 以下无原生 `cornerRadius`，`cw_shape_round / cw_shape_oval` 白色形状 + `ColorFilter.tint` 兜底（`Image` 着色走 `TintColorFilterParams`，≤30 与 S+ 均支持；`background(Image)+ColorFilter` 仅 ≤30，S+ 走原生 `background(color).cornerRadius`）。
- **预览与配置**：三份 `widget_*_info.xml` 的 `initialLayout` 改 `@layout/glance_default_loading_layout`、移除 `previewLayout`（保留各自 `previewImage` PNG 与 `description`）；删除 `res/layout/widget_{wide,small,bar}.xml` 与 11 份旧组件 drawable（`widget_bg* / widget_link_pill* / widget_copy_circle* / widget_pill_* / widget_dot_blue / widget_seal`）；`colors.xml` 精简为仍用到的 `cw_* / cw_d_*` 令牌。

### 验证与发布

- `tests/run_all.py` **200 断言**（重写 12 条小组件断言为 17 条 v3.12 Glance / 系统主题 / 外观设置契约，+5）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- APK：111 / 3.12.0 / sw v3.41.0；11,792,954 字节（较 v3.11.0 +1,985,405 字节，Compose Runtime + Glance 经 R8 后），MD5 `d63e989e72946111152458e1744b3361`，签名 `00a57aa0…79e508e`；`dexdump` 确认 `WidgetWide / WidgetSmall / WidgetBar / CwGlanceReceiver / WidgetCopyAction / CwPalette / CwWidgetViewsKt` 与三个 Provider 均在 DEX；`aapt2 dump xmltree` 确认 `initialLayout=@0x7f0b0175`（`glance_default_loading_layout`）、`previewImage` 在位、`previewLayout` 已去；APK 内 `assets/public/app.js` 与源码 MD5 一致。
- **未做**：本机无 Android 设备，Glance 实际渲染、点击回调（剪贴板 / Toast / 解锁直达）、系统深色与壁纸换色实时刷新、Android 12 以下圆角兜底均未真机冒烟（B-23）。

---

## v3.11.0 — 2026-12-19

> 用户从 v3.16 四案选定 **甲「探出」**：应用图标不再是「蓝底正中放一张白卡」——白卡从一条横槽里探出上半截、一枚主色蓝圆点、深天青到群青渐变底。Android 全密度图标与 PWA `icon.svg` 同步替换。

### 新图标「探出」（甲案）

- **构图**：108×108 自适应画布；深天青到群青对角渐变底（#3B7CFF → #1F52D9 → #0E2E96）+ 左上 26% 柔光；横槽在 y=62，白卡（x 32..76、y 18..62、顶部圆角 11）从槽里探出，槽下 9 单位渐变阴影、槽沿 1.1 高光、卡顶 0.8 受光线、卡面 #2563EB 圆点（r 2.8）。
- **Android**：`mipmap-{ldpi,mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}` 六个密度全部重生成——`ic_launcher.png`（圆角 21 旧版位图）、`ic_launcher_round.png`（圆形裁切）、`ic_launcher_foreground.png`（内容按 0.84 缩放居中在 66dp 安全区）、`ic_launcher_background.png`（108dp 渐变）；`mipmap-anydpi-v26` 自适应 XML 沿用；`values/ic_launcher_background` 改 #1F52D9；`drawable/ic_launcher_background.xml`、`drawable-v24/ic_launcher_foreground.xml` 同步为同源矢量。
- **PWA**：`01-PWA应用源码/icon.svg` 换成 108 视口同源矢量（圆角 21），并同步 `assets/public/icon.svg`。

### 验证与发布

- `tests/run_all.py` **195 断言**（+2 条 v3.11 图标契约：PWA 矢量与 Android 同源、全密度 mipmap 齐备）；`tests/now-rules.test.cjs` 259；六项样式门禁全过。
- APK：110 / 3.11.0 / sw v3.40.0；9,807,549 字节，MD5 `edb34f9699a8688ada70ccd7b53d7b2a`，签名 `00a57aa0…79e508e`；`aapt2 dump xmltree` 确认自适应指向新 mipmap；从 APK 抽出 192 PNG 目检为「探出」；APK 内 7 个前端资源含 `icon.svg` 与源码 MD5 一致。
- **未做**：本机无 Android 设备，桌面实际显示、主题图标、旧图标缓存刷新需真机确认（覆盖安装后若桌面缓存旧图标，重启桌面或卸载重装即可）。

---

## v3.10.0 — 2026-12-19

> 按选定实现设计稿 v3.11 **方案乙「双格页脚」**：把首页的胶囊按钮与详情的脚注文字链，换成首页与详情共用的整行双格页脚——一根发丝线分出上下，左右各占一半、44px 高：左「抄下」主色蓝，右「抄全部」墨色，整格可点、按下铺柔蓝；两值相同（便签 / 开票）只留一格「抄下」。

### 首页卡片：卡片底部双格页脚

- `entryHTML`：`opts.quick` 时为条目加 `has-acts`，输出 `.e-split`（`抄下` `data-act="copy"` / `抄全部` `data-act="copyall"`，`hasAll = copyAllText !== copyText`）；图标用内联 SVG（`CW_ICON_COPY / CW_ICON_ALL`，`stroke: currentColor`）。
- 卡片 `.entry.has-acts` 用 `--card-pad: .8125rem var(--card-pad-x) 0` + `overflow: hidden`，页脚 `margin: .5625rem calc(-1 * var(--card-pad-x)) 0` 通栏贴底并继承 16px 圆角；点击委托从 `.e-act` 改为 `.e-split-btn`。
- 两值相同的条目（便签 / 开票）只显示一整行一格的「抄下」，不再出现第二个同义的按钮。

### 详情页：同一组件收尾

- 删除 `COPY_ALL_BTN`、`.r-hint-row`、`.r-copyall`（原「右侧墨字下划线」文字链）；新增 `readerActsHTML(card)`：字段 / 提示 / 次数之后输出同一 `.e-split.r-split`（普通卡「抄下 / 抄全部」，便签与开票只留「抄下」）。
- `#rCopyOne` → `doReaderCopy(card, false)`，`#rCopyAll` → `doReaderCopy(card, true)`；轻点大字抄主值、按住 300ms 看全号、已抄印与次数即时刷新均保持不变。
- `#rBody.has-split` 清掉底部 padding，页脚用 `--r-pad-x` 负边距通栏并自带底部圆角；编辑态移除 `has-split` 恢复表单留白。

### 样式与令牌

- `tokens.css`：新增 `--card-pad-x: .9375rem`、`--r-pad-x: 1rem`；`--card-pad` 改为 `var(--card-pad-x)`。
- `base.css`：删除 `.e-acts / .e-act / .e-act-main`；新增 `.e-split / .e-split-btn / .e-split-btn + .e-split-btn / svg / :active`、`.entry.has-acts`、`.entry .e-split`（44px 触区；左格 `--red`，右格 `--ink-2` + 顶部/中间 `--rule-soft` 发丝线；图标 `.all` 用 `--ink-3`；`prefers-reduced-motion` 关闭过渡）。
- `components.css`：`.r-body` padding 改用 `--r-pad-x`；新增 `.r-body.has-split`、`.r-split`。

### 验证与发布

- `tests/run_all.py` **193 断言**（更新 v3.9 文案统一、v3.2 阅读、v3.7 首页三条断言，新增 v3.10 双格页脚契约）；`tests/now-rules.test.cjs` 259；六项样式门禁全过（裸色 0 / 内联 style 0）。
- 无头 Edge 390×844 实测：首页 44px 双格（左 `rgb(37, 99, 235)`、右 `rgb(71, 84, 103)` + 1px 分隔线）、抄全部 payload 与 toast、便签单格、详情通栏页脚（宽 352/354、底部 16px 圆角）、编辑态 `has-split` 移除且 padding-bottom 恢复 20px；APK 109/3.10.0 9,806,707 字节，MD5 `9ee82ed50c4758e6fc2ef42335c3c366`，签名 `00a57aa0…79e508e`；APK 内 6 个前端资源与源码 MD5 一致。
- **未做**：本机无 Android 设备，WebView 内双格页脚的实际触感与系统返回手势需真机确认（逻辑与资源已编译进 APK）。

---

## v3.9.0 — 2026-12-19

> 两条反馈：**① 小组件只剩深色** → 去掉 `values-night` 单一深色，改为设置里可选 **浅色（默认）/ 深色 / 跟随系统**，原生按主题显式给背景、文字、图标着色；**② 首页「复制 / 复制全部」与详情「抄 / 抄全部」措辞不一致** → 全部统一为「抄」：首页 `抄下 / 抄全部`，详情 `轻点抄下 / 抄全部`，成功与失败提示也同名。
>
> 版本四件套：versionCode **108** / versionName **3.9.0** / sw **v3.38.0**；APK 9,806,067 字节，MD5 `2458af4c1050e0c715d779c8c9c15b98`，签名 `00a57aa0…79e508e`；APK 已上传 GitHub / Gitee Release（附件 `cardwallet-latest.apk` / `cardwallet-v3.9.0.apk`），`cardwallet-release` 发布仓（`index.html` / `download.html` / `CHANGELOG.md` / `apk/`）已同步。

### 小组件外观：浅色（默认）/ 深色 / 跟随系统

- 去掉 `res/values-night/colors.xml`（此前系统深色模式会把三款组件一律染成深色，且没有入口切回浅色）。
- `DEFAULT_SETTINGS.widgetTheme = 'light'`；`normalizeSettings` 只接受 `system / dark`，其余归一为 `light`；`renderSettingsBody` 新增「桌面组件」一行三段：跟随系统 / 浅色 / 深色（默认浅色，与 App 晴空蓝白一致），点击即 `saveSettings()` + toast + `syncWidgetSnapshot` 刷新组件。
- `syncWidgetSnapshot` 传 `theme`；`WidgetPlugin.updateSnapshot` 存 `WidgetStore.setTheme` 并写进快照；`WidgetRenderer.resolveDark` 按 `theme`（system 时看 `Configuration.UI_MODE_NIGHT_MASK`）选择浅 / 深色板：
  - 背景：`widget_bg.xml` / `widget_bg_dark.xml`、`widget_link_pill` / `_dark`、`widget_pill_soft` / `_dark`、`widget_copy_circle` / `_dark`，用 `RemoteViews.setInt(viewId, "setBackgroundResource", res)` 切换；
  - 文字：`setTextColor` 逐控件设 `cw_ink / cw_ink2 / cw_ink3 / cw_blue` 或 `cw_d_*`；
  - 图标：`setColorFilter` 统一着色（深色强调蓝 `#8AB8FF`）；主按钮保持品牌蓝 `#2563EB` + 白字；
  - 分隔线：`setBackgroundColor(cw_line_soft / cw_d_line_soft)`；`values/colors.xml` 新增 `cw_d_*` 深色令牌，布局补 `w_title`（2×2）/ `w_c`（2×2 抄写钮）/ `w_ic_*` + `w_t_*`（4×1 四键图标与文字）供着色。
- `CwWidgetBase` 仍监听 `CONFIGURATION_CHANGED / LOCALE_CHANGED`，跟随系统档切换深浅色后即时重绘；`values-night` 移除后 `colorPrimary/colorPrimaryDark/colorAccent` 回到 `values/colors.xml`。

### 抄写文案统一（首页与详情同名）

- 首页卡片动作：`复制` → **`抄下`**，`复制全部` → **`抄全部`**（`aria-label` 同步「抄下 / 抄下全部内容」）；两值相同时仍只显示「抄下」。
- 阅读页「抄下全部内容」→ **`抄全部`**（与首页同名）；提示仍为「轻点抄下 / 轻点抄下 · 按住细看」。
- 结果与错误提示统一：成功 `已抄下` / `全部内容已抄下`；失败 `抄写失败`；空内容 `这条还没有可抄的内容` / `这条还没有内容`；首页与阅读页共用同一套。
- 设置由三行变四行：应用锁 / 字体大小 / 桌面组件 / 备份与恢复；`tests/run_all.py` 设置断言同步为四行（`set-row-col` 2 个）。

### 验证

- `tests/run_all.py` **192 断言**（v3.9 组件外观 + 抄写文案统一两条契约，更新设置四行/阅读「抄全部」断言；v3.8 的 `values-night` 断言替换为显式色板断言）；`tests/now-rules.test.cjs` 259；六项样式门禁全过；无头 Edge 实测：首页动作 `抄下|抄全部`、设置 4 行（桌面组件三段「跟随系统|浅色*|深色」）、点深色后保存 `widgetTheme=dark`、详情按钮 `抄全部`、提示 `轻点抄下`。
- APK：9,806,067 字节，MD5 `2458af4c1050e0c715d779c8c9c15b98`；签名 `00a57aa0…79e508e`；`aapt2 dump badging` 为 `com.cardwallet.app / 108 / 3.9.0 / minSdk 23`；`aapt2 dump resources` 含 `widget_bg_dark`、`widget_copy_circle_dark`、`cw_d_bg_start`；APK 内 6 个前端资源与源码 MD5 一致。
- **未做**：本机无 Android 设备，组件浅 / 深 / 跟随系统在桌面上的实际渲染与切换后立即刷新需真机确认（逻辑与资源已编译进 APK）。

---

## v3.8.0 — 2026-12-18

> 按真机四条反馈修复 + 改版：**① 长按快捷方式**图标重画为品牌蓝圆角磁贴 + 白色 glyph，点击直达对应页（不再只打开 App）；**② 小组件选择器**三款各自独立预览图 + 真实布局预览（不再三张一模一样的缩略图）；**③ 快捷条 / 卡片动作**扫一扫 / 粘贴板 / 写一条 / 翻全帖全部可用（4×1 补第 4 键「翻全帖」）；**④ 小组件视觉改版**（渐变圆角卡 / 链接胶囊 / 圆形抄写钮）+ 跟随系统深浅色主题 + 标准 AppWidget 负一屏兼容（`home_screen` + `minResize` + 预览）。
>
> 版本四件套：versionCode **107** / versionName **3.8.0** / sw **v3.37.0**；APK 9,802,989 字节，MD5 `50dcf04999b1d9871f017a816ddedd85`，签名 `00a57aa0…79e508e`；APK 已上传 GitHub / Gitee Release（附件 `cardwallet-latest.apk` / `cardwallet-v3.8.0.apk`），`cardwallet-release` 发布仓（`index.html` / `download.html` / `CHANGELOG.md` / `apk/`）已同步。

### 根因与路由修复（快捷方式 / 组件动作点击无效）

- **根因 1**：静态 `res/xml/shortcuts.xml` 里的 `<extra android:name="cw_route">` 不被系统 ShortcutParser 解析，四个快捷方式启动 `MainActivity` 时没有携带路由。
- **根因 2**：本项目**未安装 `@capacitor/preferences`**（`capacitor.plugins.json` 为空、`capacitor.build.gradle` 无依赖），`window.Capacitor.Plugins.Preferences` 恒为 `undefined`；旧版 `MainActivity` 写入 `CapacitorStorage` 的 `cardwallet.pending_route`，JS `pullPendingRoute()` 用 `getPrefs()` 恒为 null 永远读不到——所以快捷方式、组件「扫一扫/粘贴板/写一条/翻全帖」全部只打开 App、不执行动作。组件复制不依赖 JS prefs，故只有复制能用。
- **修复**：
  - `shortcuts.xml`：4 项路由改编码在 `android:data="cardwallet://action?route=scan|paste|compose|library"`（不再依赖 `<extra>`）。
  - `WidgetRenderer.openPI` / `WidgetActionReceiver.launchApp`：Intent 同时带 `data` URI（`cardwallet://action?route=…`）与 `cw_route` extra，并加 `FLAG_ACTIVITY_CLEAR_TOP`。
  - `MainActivity.handleRouteIntent`：先读 `cw_route` extra，为空再解析 `intent.getData()` 的 `route` 查询参数；写入 `WidgetStore.setPendingRoute()`（`cw_widget` 私有 prefs 的 `pending_route`），消费后清掉 extra 与 data 防止重建重复触发；保留 `__cwOnRouteAvailable` 热启动回调。
  - `WidgetStore`：新增 `setPendingRoute / consumePendingRoute`（取走即删，一次消费）；`WidgetPlugin`：新增 `@PluginMethod consumeRoute()`。
  - `app.js pullPendingRoute()`：优先调用 `window.Capacitor?.Plugins?.Widget.consumeRoute()`；Preferences 分支仅作历史兜底。冷启动由 JS 启动后消费、热启动由 `__cwOnRouteAvailable` 立即消费；`flushPendingRoute` 仍要求 `ready + 未锁屏 + 已过隐私`，解锁 / 隐私同意后自动补执行。
  - `WidgetRenderer.buildBar`：4×1 快捷条补第 4 键「翻全帖」（`w_btn_library` → `library` 路由），与 wide/small 右上「翻全帖 ›」一致。

### 快捷方式图标重设计

- `res/drawable/ic_sc_{scan,paste,compose,library}.xml` 由 24dp 透明底细线蓝描边改为 **48dp 品牌蓝圆角磁贴**（`@color/cw_blue_fill` 36dp 圆角方块 + `@color/cw_on_fill` 2.3–2.8 描边白色 glyph），深色 / 浅色壁纸下都清晰、四个动作形态差异明显；`colors.xml` 新增 `cw_blue_fill / cw_on_fill` 语义色。

### 小组件：预览、样式、深色主题、负一屏

- **独立缩略图**：三款 `widget_{wide,small,bar}_info.xml` 各自 `android:previewImage="@drawable/widget_preview_*"`（`drawable-nodpi/` 下三张独立 PNG，MD5 互不相同：4×2 三行卡 / 2×2 单张卡 / 4×1 四键条）+ `android:previewLayout="@layout/widget_*"`（Android 12+ 真实布局预览）+ 独立 `description` 文案（`widget_wide_desc / widget_small_desc / widget_bar_desc`），不再统一回退成 App 图标。
- **视觉改版**：`widget_bg.xml` 改渐变 + 24dp 圆角 + 1dp 描边；`widget_link_pill.xml`（翻全帖/翻 › 胶囊）、`widget_copy_circle.xml`（圆形抄写钮）、`ic_w_library.xml`（翻全帖图标）新增；三套布局去掉旧的粗糙间距，统一「存」印 20dp / 标题 11sp / 眉批 10sp / 主值 15.5sp（2×2 为 19sp 两行）/ 分隔线发丝级；2×2 用权重把脚注 + 抄写钮压到底部，修复旧版大片空白；4×1 四键等高 44dp + 等宽权重。
- **深色主题**：新增 `res/values-night/colors.xml` 覆盖全部 `cw_*`（底 `#1D283C→#141C2B`、墨 `#F2F5FA / #C7D2E1 / #8E9DB2`、强调 `#8AB8FF`、填充按钮仍 `#2563EB` 配白字）；所有组件 drawable / vector 改引 `@color/cw_*`，随系统深浅色自动切换；`CwWidgetBase.onReceive` 监听 `ACTION_CONFIGURATION_CHANGED / ACTION_LOCALE_CHANGED` 即时 `WidgetRenderer.updateAll`，三个 receiver 的 intent-filter 同步声明 `CONFIGURATION_CHANGED`。
- **负一屏 / 主流桌面**：三款保持标准 `AppWidgetProvider` + `widgetCategory="home_screen"`，补 `minResizeWidth/Height`、`maxResizeWidth/Height`、`targetCellWidth/Height`、`previewLayout / previewImage`、`description`；不引入私有 API，vivo / OPPO / 小米 / 华为 / 荣耀等负一屏在允许添加第三方桌面组件的机型上可直接选用（个别系统限定官方组件的机型不可绕过）。

### 验证

- `tests/run_all.py` **191 断言**（v3.6 快捷方式/路由两条旧断言更新为 data URI + WidgetStore/consumeRoute 链路，新增 4 条 v3.8 契约：路由修复、48dp 图标、独立预览 PNG/描述、values-night 主题 + `CONFIGURATION_CHANGED`、四键快捷条/样式令牌/负一屏属性）；`tests/now-rules.test.cjs` 259 断言；六项样式门禁全过。
- APK：9,802,989 字节，MD5 `50dcf04999b1d9871f017a816ddedd85`；签名 `00a57aa0…79e508e`；`aapt2 dump badging` 为 `com.cardwallet.app / 107 / 3.8.0 / minSdk 23`；`aapt2 dump resources` 含 `widget_preview_wide/small/bar`、`ic_sc_scan`、`cw_bg_start` 等新增资源；APK 内 6 个前端资源与源码 MD5 一致。
- **jsDelivr 备用链**：发布仓历史体积已超过 jsDelivr 的 50MB 包限制（`@v3.8.0` 新路径返回 403，`@main/apk/cardwallet-latest.apk` 无法刷新、仍是旧版）；`download.html` / `index.html` / `README.md` 的备用下载改走 **GitHub Pages 直链** `https://tony-zd.github.io/cardwallet-release/apk/cardwallet-latest.apk`，`index.html` / `download.html` / `CHANGELOG.md` 三文件仍已 purge。
- **未做**：本机无 Android 设备，长按快捷方式 / 负一屏添加 / 组件点击往目标页跳转需真机复测（路由链路已按静态契约 + Compile 校验，无真机日志）。

---

## v3.7.0 — 2026-12-18

> 按用户 3 条反馈落地：**① 首页卡片就地「复制 / 复制全部」**（点卡体仍进阅读页）；**② 顺手「换一批」**（每批 3 条轮换全量排序，显示第 x / y 批，切批入场动效）；**③ 锁屏整页不透明遮盖**（锁定时 #app 整体隐藏 + inert，背后内容不可见）**与自绘四位圆点数字键盘**（锁屏 / 设置应用锁 / 关闭应用锁共用，错码抖动 + 震动）。
>
> 版本四件套：versionCode **106** / versionName **3.7.0** / sw **v3.36.0**；APK 9,729,823 字节，MD5 `30f45326ca388c630ad9f19919250b27`，签名 `00a57aa0…79e508e`；APK 已上传 GitHub / Gitee Release（附件 `cardwallet-latest.apk` / `cardwallet-v3.7.0.apk`），`cardwallet-release` 发布仓（`index.html` / `download.html` / `CHANGELOG.md` / `apk/`）已同步。

### 首页卡片：就地复制 / 复制全部

- `entryHTML(card, opts)` 由整卡 `<button>` 拆为 `.entry > .e-open`（点卡体进阅读页）+ `.e-acts`（`opts.quick` 时输出动作），避免按钮嵌套；理帖模式 `.entry.with-check` 网格挂到 `.e-open`，勾选 / 整卡点击不变。
- 首页渲染传入 `{ reason: true, pin: true, quick: true }`：每张卡右下角两枚胶囊按钮「复制」（浅蓝主色）与「复制全部」（白底描边）；`copyAllText(card) !== copyText(card)` 才显示「复制全部」——便签 / 开票两份内容相同只留「复制」。
- `doHomeCopy(card, all)`：取 `copyText` / `copyAllText` → `writeClipboard` → `copyCount+1`、`lastCopiedAt=Date.now()` → `save()`（同步刷新桌面小组件）→ toast「已抄下」/「全部内容已抄下」→ `render()` 按新次数重排顺手位。复制全部仍跳过密码与 CVV。
- 点击委托：`.entry` 上先判 `e.target.closest('.e-act')` 并 `stopPropagation`，其余点击 / 键盘 Enter / 空格走 `.e-open` 进阅读页。

### 顺手「换一批」

- `state.recPage` 记录当前批次；`renderHome` 用 `recommend(state.cards.length)` 取方案 A 全量排序（`NowRules.rankCards`），按每批 3 条切片，不做随机洗牌、保证不重不漏；删卡后页码自动夹紧，新收一条（`saveDraft`）与回前页（`goHome`）归零。
- 章节眉右侧：「第 x / y 批」+ `#recShuffle`「换一批 ↻」白底胶囊按钮（`min-height: 2rem`、主色字）；`≤3` 条时不显示按钮，仍显示「按抄写次数与新近排」。
- 切批对 `.rec-list` 加 `.swap-in`（`recSwap` 240ms 淡入上移，减动效偏好下自动关闭）；小注追加「没想用的，点右上『换一批』看看。」

### 锁屏：整页遮蔽 + 自绘数字键盘

- **整页不透明**：`#lockMask` 移出 `#app`（置于 body 级）；`showLockScreen` 给 `body` 加 `cw-locked`（CSS `body.cw-locked #app { visibility: hidden }`），并给 `#app` 设 `aria-hidden="true"` + `inert`；锁屏层用不透明 `--paper` + `--lock-glow` 柔光底整页覆盖，背后卡片完全不可见。`hideLockScreen` 反向恢复；隐藏层同时 `hideToast()`。
- **冷启动不闪**：启动时先判 `appLock && lockPassword` 并 `showLockScreen()`，再 `render()`；第二段 Preferences 恢复后再次幂等调用（已锁且可见直接返回，不重置输入）；回前台 `visibilitychange` 立即重新上锁；返回键仍被锁屏拦截。
- **自绘键盘**：`buildKeypad(hostId, kind)` 生成 3×4 键盘（1–9 / 0 / ⌫ 图标 SVG），`#lockKeypad` 与 `#pinKeypad` 复用；`pressPinKey` 写值 + 更新四位圆点（`.pin-dots i.on` 主色实心），第 4 位后留 110ms 再校验（展示第四点）；`submitLock` / `submitPin` 校验成功清空失败计数并解锁 / 保存，失败 `lockFail` / `pinFail` 清空 + 红点 + `.shake` 抖动 + 50ms 震动（可用时）。
- `index.html` 移除 `.pin-input`（不再 focus 系统输入框、不弹系统输入法），仅保留 `input.pin-hidden#lockInput / #pinInput` 作契约与值同步（`tabindex="-1"`）；`document keydown` 在锁屏 / PIN 打开时接管数字键与 Backspace（桌面 / OTG 键盘可用），Escape 仅关闭 PIN 弹层不关闭锁屏。
- 设置里的「设置应用锁（两次输入一致）」「关闭应用锁（校验当前密码）」与原 5 次锁定 / PBKDF2 12 万次逻辑全部保留，仅改用同一套键盘与圆点 UI。

### 样式与测试

- `tokens.css` 新增 `--lock-glow / --key-shadow / --key-shadow-press`；`base.css` `.entry` 改 flex 外壳 + `.e-open` 内层网格，新增 `.e-acts / .e-act / .e-act-main`、`.sec-tools / .rec-shuffle / .rs-ico / @keyframes recSwap`；`components.css` 重写锁屏 / PIN 区（`.pin-hidden / .pin-dots / .keypad / .kp-key / .lock-panel / .lock-brand / .lock-badge` 等），锁屏底色改不透明 `var(--paper)`；`merge-styles.sh` 重建 `styles.css`（1577 行）；六项样式门禁全过（裸色值 0 / 内联 style 0）。
- `tests/run_all.py` **187 断言**（+4 条 v3.7 契约：首页复制/复制全部、换一批切页、锁屏移出 #app + 隐藏 + inert、自绘键盘 + 圆点）；`tests/now-rules.test.cjs` 259 断言；无头 Edge 390×844 实测首页复制全部 toast、换批 1/3→2/3→3/3→1/3、点卡体进阅读页、设置应用锁 1234×2、重载后锁屏不透明且 `#app` visibility hidden、错码提示重试、1234 解锁全过；设计稿 `docs/design/v3.7-首页复制换批与锁屏键盘.html`。
- APK：9,729,823 字节，MD5 `30f45326ca388c630ad9f19919250b27`；签名 `00a57aa0…79e508e`；`aapt2 dump badging` 为 `com.cardwallet.app / 106 / 3.7.0 / minSdk 23`；APK 内 6 个前端资源（app.js / index.html / sw.js / now-rules.js / styles.css / vendor/cw-parse.min.js）与源码 MD5 一致。

---

## v3.6.0 — 2026-12-18

> 按用户「按照默认实现」把 v3.6 设计稿落成原生代码：**长按桌面图标 4 个快捷方式**（扫一扫 / 读粘贴板 / 写一条 / 翻全帖）+ **3 款桌面小组件**（4×2 顺手三张 / 2×2 顺手一张 / 4×1 快捷条）。默认项：快捷顺序扫一扫→读粘贴板→写一条→翻全帖；4×2 为主组件、2×2 / 4×1 同发；点组件直接复制主值；开启应用锁时组件只显示「••••」并点击拉起 App 解锁。未新增权限、未改数据模型、未联网。
>
> 版本四件套：versionCode **105** / versionName **3.6.0** / sw **v3.35.0**；APK 已上传 GitHub / Gitee Release（附件 `cardwallet-latest.apk` / `cardwallet-v3.6.0.apk`），`cardwallet-release` 发布仓（`index.html` / `download.html` / `CHANGELOG.md` / `apk/`）已同步。

### 长按图标快捷方式（Android App Shortcuts）

- `res/xml/shortcuts.xml` 静态注册 4 项：扫一扫（`scan`）、读粘贴板（`paste`）、写一条（`compose`）、翻全帖（`library`），`Intent` 带 `cw_route` extra 指向 `MainActivity`；`AndroidManifest.xml` 在 activity 内声明 `android.app.shortcuts`。
- `MainActivity.handleRouteIntent`：冷启动（`onCreate`）与热启动（`onNewIntent`）都把 `cw_route` 写入 `CapacitorStorage` 的 `cardwallet.pending_route`，热启动再调用 JS `window.__cwOnRouteAvailable()`。
- `app.js`：`pullPendingRoute` 读并清空 `pending_route`；`runRoute` 分发——`scan` → `openComposer()` + `onScanClick()`（直接落在类型条）、`paste` → `openComposer()` + `onPasteClick()`、`compose` → `openComposer()`、`library` → `openLibrary()`、`card:<id>` → `openLibrary()` + `openReader(id)`；`flushPendingRoute` 在 **ready 且未锁屏且已过隐私页** 才执行（应用锁不可绕过）。

### 桌面小组件（App Widget）

- 3 款 Provider：`WidgetWideProvider`（4×2 三行）/ `WidgetSmallProvider`（2×2 一张）/ `WidgetBarProvider`（4×1 三个胶囊按钮：扫一扫 / 粘贴板 / 写一条）；`CwWidgetBase` 统一走 `WidgetRenderer.updateAll`；Manifest 注册 3 个 receiver 与 `WidgetActionReceiver`。
- **数据**：JS `syncWidgetSnapshot()` 在 `save()` / `saveSettings()` 成功后、启动完成、退后台时推送顺手 top3（`NowRules.rankCards`）：`{ id, kicker, val, why, pinned, copyValue }` + `pinEnabled` + `total`。`WidgetPlugin.updateSnapshot` 拆分存储：`snapshot` 只留展示字段（`val` 与列表同款脱敏，不含密码/CVV）；完整主值用 **AndroidKeyStore AES/GCM** 加密后按 `copy_<id>` 存放；清理不再在顺手位的旧密文。
- **点击复制**：`WidgetActionReceiver`（`com.cardwallet.app.WIDGET_COPY`）解密主值 → `ClipboardManager` 写入剪贴板 → Toast「已抄下」→ `pending_copies` 记一笔；App 启动 / 回前台时 `consumeWidgetCopies()` 取走并 `copyCount+1`、`lastCopiedAt=ts`，再 `save()` 刷新排序与组件。
- **应用锁**：`pinEnabled=true` 时组件只显示「已开启应用锁 / ••••••••」，点击改为拉起 App 走 `card:<id>` 路由（解锁后直达该卡），不直接复制。
- **空态**：没有顺手卡时显示「还没有卡片 · 点这里写一条」，点击走 `compose` 路由。
- **刷新**：JS 每次保存/复制/删除后即时刷新；系统 `updatePeriodMillis=1800000`（30 分钟）兜底；组件默认不滚动（RemoteViews 限制）。

### 隐私与安全

- 不新增权限、不联网、不改存储 Key 与数据模型；组件快照仅写本机 `cw_widget` 私有目录。
- 列表与组件均不出现密码与 CVV；开启应用锁后组件内容全部打码，点击不绕过锁屏。
- 完整主值不写明文到桌面缓存（AES/GCM，密钥在 AndroidKeyStore，不在应用包内）。

### 验证

- `tests/run_all.py` **183 断言**（新增 12 条 v3.6 契约：shortcuts.xml 4 项与 Manifest 元数据、3 个 Provider 与 3 套布局、Keystore 加密、锁屏打码、复制动作、WidgetPlugin 方法、MainActivity 路由、JS 路由与组件桥接）；`tests/now-rules.test.cjs` **259 断言**；六项样式门禁全过。
- APK：9,726,292 字节，MD5 `4f3c62c5d3b506a67eaae1d2183e748b`；签名 `00a57aa0…79e508e`；`aapt2 dump badging` 为 `com.cardwallet.app / 105 / 3.6.0 / minSdk 23`；`aapt2 dump resources` 含 `xml/shortcuts`、3 套 `xml/widget_*_info`、3 套 `layout/widget_*`、快捷方式图标；Manifest xmltree 含 `android.app.shortcuts`、3 个 Provider、`WidgetActionReceiver`；APK 内 7 个前端资源与源码 MD5 一致。
- **未做**：本机无连接 Android 设备/模拟器，长按菜单弹出与组件桌面点击为静态 + 构建校验，未真机实测（待真机冒烟）。

---

## v3.5.0 — 2026-12-18

> 视觉改版：按选定 **方案 B「晴空 · 蓝白」** 重做 UI 视觉与配色（保留 v3.3.0 全部交互流程与操作方式不变）；同时修掉「账号类型列表把账号脱敏」的问题（账号不再隐藏，密码才是敏感字段）；并新增 **长按图标快捷操作 + 桌面小组件** 设计稿（`docs/design/v3.6-快捷操作与桌面小组件.html`，仅设计、未实现原生）。
>
> 版本四件套：versionCode **104** / versionName **3.5.0** / sw **v3.34.0**；APK 已上传 GitHub / Gitee Release（附件 `cardwallet-latest.apk` / `cardwallet-v3.5.0.apk`），`cardwallet-release` 发布仓（`index.html` / `download.html` / `CHANGELOG.md` / `apk/`）已同步。

### 视觉改版：晴空 · 蓝白（方案 B）

- **令牌层整体换肤**（`styles-src/tokens.css`）：浅蓝灰底 `#f2f5fa`、纯白内容卡 `#ffffff`、主色 `#2563eb`、墨色 `#101828 / #475467 / #667085`；全站无衬线（`--serif` 统一映射到 `--font-sans`）；页面柔光替代纸张噪点纹理；新增卡片语义令牌 `--card-bg / --card-radius / --card-gap / --card-pad / --card-shadow / --input-radius / --btn-radius` 与 `--danger` 危险色（删除类动作与主色区分）。
- **条目 → 白色圆角卡片**：`base.css` `.entry` 去掉通栏下划线，改 16px 圆角白卡 + 轻阴影 + 10px 间距；眉批 12.5px/600 `--ink-2` 加主色圆点；主值 25px/700 无衬线、负字距、行高 1.24（长值 19px）；脚注副值 500 字重、理由 `--ink-3`；钉印改浅蓝描边圆角小签；选中卡用浅蓝底 + 主色描边。
- **章节眉与翻全帖**：`sec-head` 加底部分隔线与主色圆点；「翻全帖」变为白卡条目（主色箭头）；右下「写一条」浮钮改为 46px 主色胶囊 + 蓝色投影；书眉「存」印改 11px 圆角蓝底、标题字距收紧。
- **全帖**：类型筛选从文字下划线改为**白色胶囊 chip**（选中主色实底白字）；搜索框改 44px 白底圆角输入框 + 轻阴影；理帖条按钮改浅蓝胶囊、删除按钮独立为危险红；设置/选择/锁屏/Toast/加载遮罩全部对齐新主题。
- **阅读页**：整页内容收进**白色圆角卡片**（`r-body` 自适应高度），眉批带圆点、主值 32px/700 无衬线；字段行标签 12.5px 灰、值 14.5px 墨色 500 字重；「抄下全部内容」改为主色文字 + `›`（无边框无底色）；「已抄」印改主色蓝印。
- **写一条**：类型条 chip 白底圆角胶囊（选中主色）；输入框改白底圆角 + 轻阴影、聚焦主色描边；「识别为 X」条改浅蓝底圆角信息条；字段标签 11.5px、输入框 42px 白底圆角、聚焦主色外发光；「收进帖里」全宽主按钮。`index.html` `theme-color` 与 `manifest.json` `background_color / theme_color` 同步。
- **交互不变**：两阶段写一条、输入态 14 个类型 chip、找/理帖/搜索、阅读页轻点抄下 / 按住看全号 / 改写、钉住与 4.2s 撤销、设置三项、应用锁、识别规则与排序算法均未改动。

### 账号类型：账号不脱敏，密码才敏感

- `SECRET_KEYS` 移除 `account`（保留 `number / phone / phone2 / password`）：账号（用户名）在列表、阅读页与复制时**直接显示完整内容**；`digest` 账号类型改输出 `账号（未填）` 兼容空值，脚注改「绑定手机 · 密码已存」提示。
- 密码继续保护：列表与阅读页不显示密码；「抄下全部内容」仍排除密码（`f.k === 'password'` 跳过）；改写/新增表单里的密码输入框改为 `type="password"` 遮蔽显示。
- 样例：`zhangsan_corp`（账号）直接显示；`Passw0rd!…` 不出现；列表脚注显示「13800138000 · 密码已存」。

### 设计稿：长按图标快捷操作 + 桌面小组件（未实现）

- 新增 `docs/design/v3.6-快捷操作与桌面小组件.html`：长按图标 4 个快捷方式（扫一扫 / 读粘贴板 / 写一条 / 翻全帖）及其进入后的落点；3 款桌面小组件（4×2 顺手三张 / 2×2 顺手一张 / 4×1 快捷条）；隐私脱敏、应用锁、刷新时机、实现方式与分期（Android App Shortcuts + AppWidgetProvider + RemoteViews）与待确认问题。

### 验证

- `tests/run_all.py` **171 断言**（更新视觉令牌/条目/眉批断言，新增「账号不脱敏、密码继续保护」契约）；`tests/now-rules.test.cjs` **259 断言**；六项样式门禁全过（裸色值 0、内联 style 0、var fallback 0）。
- 无头 Edge 390×844 实拍 5 屏（前页 / 全帖 / 账号阅读页 / 写一条 / 确认态）：无横向溢出、无 JS 异常；账号卡片与阅读页显示完整账号、脚注「密码已存」。

---

## v3.3.0 — 2026-12-18

> 按调研报告 `docs/research/开源推荐算法调研-2026-12-18.md` 选定并落地 **方案 A（最稳妥常规方案）**：不引第三方库，把「顺手」排序从「抄写次数×2 + 1/2/7/30 天阶梯加成」升级为「半衰期指数衰减 + 对数频率压缩 + 同会话加权 + 新卡露脸」，钉住仍硬优先，理由文案同步，全部本地计算。
>
> 版本四件套：versionCode **103** / versionName **3.3.0** / sw **v3.33.0**；APK 已上传 GitHub / Gitee Release（附件 `cardwallet-latest.apk` / `cardwallet-v3.3.0.apk`），`cardwallet-release` 发布仓（`index.html` / `download.html` / `CHANGELOG.md` / `apk/`）已同步。

### 顺手排序：方案 A（规则模块纯函数，零依赖零包体增量）

- **公式**（`now-rules.js` `REC_PARAMS` 集中常量，`now` 由调用方传入）：
  `score = 钉住 ? 1e9 : 2.0·ln(1+copyCount) + 4.0·2^(−ageDays/7) + 1.0·[30 分钟内抄过] + 0.8·[72 小时内新收且未抄过]`
- **对数频率**：解决 `copyCount×2` 无界（抄过 100 次 = 200 分永久霸榜）；100 次老卡总分 9.24，边际增量递减。
- **连续半衰期**：`2^(−Δ天/7)` 替代 1/2/7/30 天阶梯跳变，7 天正好半衰（4.0→2.0），14 天 1.0，30 天 ≈0.205，曲线连续单调。
- **同会话**：30 分钟内刚抄过 +1.0（`whenText` 显示「刚抄过」）。
- **新卡露脸**：72 小时内新收且未抄过 +0.8；只压过「旧且从未抄过」的 0 分卡，不越级压真实高频卡；超过 72h 或抄过一次后不再加权。
- **钉住**：仍 1e9 硬优先；同分回落 最近抄写 → 更新 → 创建 时间，排序确定性可复现。
- **理由文案**：`usageReason` / `whenText` 同步（`钉在顺手位` / `抄过 N 次 · 刚抄过` / `抄过 N 次 · 很久没抄了` / `刚收进来 · 还没抄过` / `还没抄过`——旧且未抄过的便签不再谎称「刚收进来」）；前页说明改为「抄得越多、离得越近越靠前，刚收且没抄过的也给一次露脸。只在这台设备上算，不上传。」
- **接口**：`now-rules.js` 导出 `REC_PARAMS / recFreq / recRecent / recSession / recNewCard / recScore / rankCards`；`app.js` `recommend(n)` 直接委托 `NowRules.rankCards`，`recScore` 委托 `NowRules.recScore`（无规则模块时保留同公式兜底，旧 `recencyBonus` 已删除）。

### 验证

- `tests/now-rules.test.cjs` **259 断言**（新增 23 条：权重冻结、对数边际、半衰期 0/7/14/30 天、连续单调、会话 30 分钟边界、新卡 72 小时边界、钉住 1e9、完整排序、同分回落、确定性、缺字段防 NaN、不改原数组）。
- `tests/run_all.py` **170 断言**（更新前页推荐断言为方案 A 契约，新增规则模块导出契约）；六项样式门禁全过。
- 无头 Edge CDP E2E **10 项全过**：五卡场景排序（钉住 → 高频刚抄 → 久远 100 次 → 中频 → 新卡）与三卡新卡场景、各条理由文案、页面内 `CWNow.rankCards` 与渲染一致、旧未抄便签显示「还没抄过」（一次性脚本）。

---

## v3.2.2 — 2026-12-18

> 两条反馈：① 阅读页「复制全部内容」按钮太丑；② 新增时就该能选类型，不能等识别完再改。本轮不新增数据字段，不改识别规则。
>
> 版本四件套：versionCode **102** / versionName **3.2.2** / sw **v3.32.0**；APK 已上传 GitHub / Gitee Release（附件 `cardwallet-latest.apk` / `cardwallet-v3.2.2.apk`），`cardwallet-release` 发布仓（`index.html` / `download.html` / `CHANGELOG.md` / `apk/`）已同步。

### 阅读页：抄下全部内容改为墨字下划线（去掉方框）

- 旧样式（描边 + 浅底 + 独立一块）删除；卡类条目把入口收进提示行右侧：`轻点抄下 · 按住细看` 与 `抄下全部内容 ›` 同一行左右对齐，墨字半粗 + 朱砂细下划线，不加框、不占整块版面。
- 便签与开票信息**不再显示**该按钮：它们轻点主值本来就是抄全段/抄五行，避免重复；卡类才需要「抄主值」与「抄全部」的区分。
- `readHTML` 统一用 `.r-hint-row`；`.r-copyall` 改无边框透明底 + `::after " ›"` 朱砂箭头，可点区域仍保留 2.375rem 高。

### 写一条：输入态直接选类型（14 个 chip）

- 输入态标题下新增横向类型条（`#cKindBar`）：`自动识别`（默认）+ 13 类（借记卡 / 信用卡 / 地址 / 账号 / 身份证 / 联系人 / 开票信息 / 会员卡 / 交通卡 / 驾驶证 / 护照 / 车辆 / 便签），选中为墨底反白 chip。
- 选中具体类型时：有文字 → 主按钮变「按「X」认一下」，识别结果按该类型转换（`draftToKind`）；无文字 → 主按钮变「直接填「X」」，点一下直接进入收起表单（字段全空，可手动建卡）。
- 确认态：`识别为 X` 在已指定类型时显示 `已选类型 X`；空表单时隐藏「会收成这样」预览，填了字段才出现；「回去改原文」保留类型 chip 高亮。
- 结构化扫一扫（身份证正反等）仍按扫描类型落字段；若输入态已先选类型则按所选类型转换；确认态改类型会同步回类型条。

### 验证

- `tests/run_all.py` **169 断言**（新增输入态类型条 / 直接填 / 强制类型契约；更新抄下全部断言含 `.r-hint-row` 与无边框）；`tests/now-rules.test.cjs` **236 断言**；六项样式门禁全过。
- 无头 Edge CDP E2E **18 项全过**：类型条 14 chip、选借记卡直接填并保存、阅读页新入口文案与样式、抄下全部输出逐行、先选信用卡粘贴借记卡号强制归为信用卡、回去改原文保留 chip、自动识别地址、便签无多余按钮（一次性脚本）。
- 截图目检：输入态类型条、借记卡阅读页提示行、信用卡确认态三处版式正常。

---

## v3.2.1 — 2026-12-17

> 条目列表小字（眉批）按选定的 **甲案「加深加粗」** 落地：解决「工商银行、身份证这类小字太小太浅、一眼看不清」。仅样式与文档改动，其余行为不变。
>
> 版本四件套：versionCode **101** / versionName **3.2.1** / sw **v3.31.0**；APK 已上传 GitHub / Gitee Release（附件 `cardwallet-latest.apk` / `cardwallet-v3.2.1.apk`），`cardwallet-release` 发布仓（`index.html` / `download.html` / `CHANGELOG.md` / `apk/`）已同步。

### 条目眉批：甲案「加深加粗」

- `styles-src/base.css` `.e-kicker`：`font-size .6875rem → .75rem`（11 → 12px）、新增 `font-weight: 600`、`letter-spacing .14em → .06em`、`color var(--ink-3) → var(--ink-2)`（`#5c5446`）；纸面对比度由 **3.09 : 1** 提升到 **6.46 : 1**。
- `styles-src/features.css` 特大字号眉批字距 `.16rem → .1rem`，避免 12px 加粗后过于松散。
- 不改结构：钉印仍固定在右上、主值 24px / 19px 与脚注不动；三案对比稿标注「已选定甲」。

### 验证

- `tests/run_all.py` **168 断言**（新增眉批甲案契约：12px / 600 / --ink-2，且不再用 11px ink-3）；`tests/now-rules.test.cjs` **236 断言**；六项样式门禁全过。

---

## v3.2.0 — 2026-12-17

> 针对「新增全是便签、便签改写变卡类表单、小字看不清、不能复制全部」的整轮修复：写一条两阶段重构（输入 → 确认识别结果 + 可编辑字段 + 改类型）、自动分类补齐 8 类、新增与改写共用同一套字段表单、阅读页新增「复制全部内容」。眉批小字另出三案设计稿（`docs/design/v3.2-眉批字重与对比-三案.html`），本次未改生产样式，待选定后落版。
>
> 版本四件套：versionCode **100** / versionName **3.2.0** / sw **v3.30.0**；APK 已上传 GitHub / Gitee Release（附件 `cardwallet-latest.apk` / `cardwallet-v3.2.0.apk`），`cardwallet-release` 发布仓（`index.html` / `download.html` / `CHANGELOG.md` / `apk/`）已同步。

### 写一条：两阶段重构 + 自动分类 + 改类型

- **两阶段流程**：输入态（文本域 + 读粘贴板 / 扫一扫 / 手输后点「认一下，收进来」）→ 确认态（「识别为 X」类型条 + 改类型 + 「会收成这样」预览 + **可编辑字段表单** + 收进帖里 + 回去改原文）；不再只给只读预览、也不能只靠扫一扫才能改字段。
- **自动分类补齐 8 类**（`now-rules.js`；`extractClipboard` 严格 → 宽松 → 专用类型优先序）：
  - 驾驶证（证号 / 准驾车型 / 有效期；18 位证号优先判驾照）、护照（护照号 + 签发地 / 有效期）、车辆（车牌 / 品牌型号 / 颜色 / VIN / 车主）、身份证 OCR（姓名 / 性别 / 民族 / 出生 / 住址 / 公民身份号码 / 签发机关 / 有效期限，支持正反面分次扫描合并）、账号/平台（平台 / 账号 / 密码 / 绑定手机，须两个标签防误判）、会员卡、交通卡、收货地址（收货人 / 电话 / 省市区 / 详细地址；也支持「强地址形态 + 手机号」）。
  - 负例防呆：只有关键词无字段、聊天含「公司/电话」、非法校验位身份证、`车牌号多少` 等不误判；沿用 `scanLabeled` 标签扫描（冒号 / 空格 / 独占一行取值，值截到下一标签）。
- **改类型**：写一条确认态与阅读页改写均提供「改类型」（13 类选择面板 + 字段提示）；`draftToKind` 保留同名字段 → 用原文按目标类型再识别 → 仍为空则原文回落主字段；便签的标题/正文不带入其它类型的备注。
- **新增与改写统一**：抽出 `fieldFormHTML(kind, values)` 供新增确认态与阅读页改写共用；便签字段固定为「标题（可不填）+ 正文」，不再出现卡号 / 持有人等卡类字段；改写使用 `editDraft` 工作副本，取消不落库，存好时清理旧类型字段。

### 阅读页：复制全部内容

- 新增 `copyAllText(card)`：普通类型按字段输出「标签：值」逐行（开票走五行模板，便签整段正文，CVV / 密码不抄出）；阅读页新增「复制全部内容」按钮，同样计入抄写次数、落「已抄」印并冲刷用量行。
- 主值轻点仍只复制主值；按住看全号逻辑不变。

### 其他

- 便签在 `KINDS` 的显示名改为「便签」（原「其他」），全帖筛选项与确认态类型名一致。
- 眉批小字：现状 11px `#93866f` 对比度 3.09 : 1 偏低；设计稿给出甲「加深加粗（6.46:1）」/ 乙「朱砂小签（8.28:1）」/ 丙「墨字眉批（13.03:1）」三案供选，**未改产品样式**。

### 验证

- `tests/run_all.py` **167 断言**（新增复制全部、共享字段表单、便签字段、改类型、两阶段流程、8 类分类静态契约）；`tests/now-rules.test.cjs` **236 断言**（新增分类 21 条）；六项样式门禁全过。
- 无头 Edge CDP E2E **38 项全过**（粘贴地址自动分类 → 改字段 → 保存 → 复制全部；手输便签 → 便签表单 → 改写 → 改联系人；写一条改类型 → 账号；护照识别；回去改原文）——一次性脚本未入库（D-02）。

---

## v3.1.0 — 2026-12-17

> 条目横眉（C 案）+ 识别增强（粘贴宽松解析与开源解析库、百度 OCR 全类型扫描）。条目布局选 C 案「横眉」（原型 `docs/design/v3.1-条目与写一条-优化.html`）。
>
> 版本四件套：versionCode **99** / versionName **3.1.0** / sw **v3.29.0**；APK 已上传 GitHub / Gitee Release（附件 `cardwallet-latest.apk` / `cardwallet-v3.1.0.apk`），`cardwallet-release` 发布仓（`index.html` / `download.html` / `CHANGELOG.md` / `apk/`）已同步。

### 条目：C 案横眉（去竖排书脊）

- `entryHTML` 重构：去掉竖排书脊；每条顶部一行小字眉批（`信用 · 招商银行` / `开票信息` / `证件 · 居民身份证`，meta 已含类型短名时不重复）+ 右端「钉」印；主值 24px（长值 19px）；脚注一行 `副值 · 理由`；全帖 / 理帖同结构并显示「抄过 N 次」短用量。
- 样式：`base.css` `.entry` 改单列 + `.e-head/.e-kicker/.e-body/.e-foot/.e-why`；删 `.e-spine` / `.e-main` / `.e-meta` / `.e-reason`；`features.css` 特大字改调 `.e-kicker`；理帖勾选态 `.entry.with-check` 变两列（勾选框 + 内容）。

### 识别增强

- **粘贴 / 文字宽松提取**（`now-rules.js`）：新增 `parseInvoiceLoose`（OCR 丢冒号 / 标签与值分行；弱别名须冒号避免聊天误判）与 `extractClipboard`（严格 `parseClipboard` 不命中后：开票 → 身份证 → 银行卡 → 手机号，从「卡号：…」「招商银行 6225…」「+86 138…」「张三 138…」「张三 + 身份证」等文本提取；身份证附性别与出生日期）。
- **开源解析组件**（`05-开发者工具/parse-vendor/` → `01-PWA应用源码/vendor/cw-parse.min.js`，esbuild 打包 252KB / 56KB gzip，均为 MIT）：
  - `libphonenumber-js@1.13.18`（/mobile）：手机号提取与校验；
  - `china-id-card@2.3.4`：身份证校验与省份 / 出生 / 性别解析；
  - `bankcard@3.1.9`：银行 BIN 查询（274 家银行 / 1698 条 BIN；其 validate 不做 Luhn，Luhn 仍用自有实现）；
  - 未采用：credit-card-type / card-validator（不含发卡行，card-validator 不校 Luhn）、id-validator（需 140KB 地址库）、idcard（829KB）、bankcardinfo（在线查询）；开票解析无合适开源库。
- **扫一扫接入百度 OCR 全类型**（恢复旧版支持）：扫一扫先选类型（拍文字 / 开票信息、身份证人像面、身份证国徽面、银行卡、驾驶证、护照），再选拍照 / 相册：
  - 通用文字：`accurate_basic` → `general_basic`（开票、便签等文本仍走宽松提取）；
  - 专用：`idcard`（front/back，`id_card_side`）、`bankcard`、`driver_license`、`passport`；结构化字段直接入草稿；
  - 身份证正反面先后扫可合并在同一草稿；预览附带字段核对表（`.cp-detail`，敏感值脱敏、空字段标「未填」）；保存前不写库。
- **自定义字段口径**：不做自定义字段 / 手动选类型录入；靠识别增强 + 保存后阅读页「改」补字段（用户确认方向：通用识别足够强则无需自定义手动录入）。

### 验证

- `tests/run_all.py` **162 断言**、`tests/now-rules.test.cjs` **215 断言**（新增宽松提取 23 条）、六项样式门禁全过。
- 无头 Edge CDP E2E **26 项全过**（条目 C 前页 / 全帖 / 理帖、宽松粘贴五类、OCR mock 全端点：idcard 正反合并 / bankcard / driver_license / passport / 通用开票，保存后落盘校验）——一次性脚本未入库（D-02）。
- 真实百度 OCR 网络请求仍未真机实测（本轮用 fetch mock 验证了请求路径与字段映射）。

---

## v3.0.0 — 2026-12-17

> 交互层整体重写为 B1「前页 ＋ 附册」（选定自 `docs/design/v6-B-三案.html`），已实现并验证。实现映射与偏差见 `docs/design/v3.0-B1-实现说明.md`；**被移除的旧能力与历史规划未落地功能统一登记在 `docs/待补功能清单.md`**（B-01~B-22 移除能力 / C-01~C-10 未落地规划 / D-01~D-06 工程待办），后续按需回补。
>
> 版本四件套：versionCode **98** / versionName **3.0.0** / sw **v3.28.0**；APK 已上传 GitHub / Gitee Release（附件 `cardwallet-latest.apk` / `cardwallet-v3.0.0.apk`），`cardwallet-release` 发布仓（`index.html` / `download.html` / `CHANGELOG.md` / `apk/`）已同步。

### 交互重写：随身帖（B1）

- **前页「顺手」**：只讲最多 3 条「顺手」。排序 = 钉住最前 → 抄写次数 ×2 ＋ 最近加成（1 天内 +3 / 2 天内 +2 / 7 天内 +1 / 30 天内 +0.5）→ 最近抄写；每条下方写明理由（`钉在顺手位` / `抄过 N 次 · 今天抄过` / `刚收进来 · 还没抄过`），只在本机计算。下方「翻全帖 · 共 N 条」一步进全帖。
- **全帖（附册）**：全部卡片都在这册；按类型筛（全部 + 有卡类型与数量）、按关键词找（标题 / 类型 / 全部字段 / 标签）、按最近使用排。
- **理帖**：显式整理模式——勾选后底栏批量「钉住 / 取消钉 / 删掉 / 完成」；平时不露删除键；批量与单条删除 4.2 秒内可撤销。
- **阅读页**：轻点大字抄下（开票输出五行、备注不输出）并盖朱砂「已抄」印；敏感字段（卡号 / 证件号 / 手机号 / 账号 / 密码）默认脱敏，按住 300ms 看全号、松手立刻遮回且不误触复制；抄写次数与最近时间即时更新，右侧「改」进入字段表单（CVV 不显示），可删掉这一条并撤销。
- **写一条**：右下唯一入口。文本域 + 读粘贴板（原生 Clipboard 插件优先）+ 扫一扫（拍照 / 相册 → 压缩 → 百度 OCR → 回填可改）；实时预览「会收成这样」，识别复用规则模块（开票 → 身份证 → 银行卡 → 手机号），认不出收成便签；保存后进全帖。
- **设置只留三项**：应用锁（PBKDF2-SHA256 加盐、4 位、5 次失败锁 5 分钟、冷启动/回前台锁屏、返回键不可绕过）、字体大小（标准 / 大 / 特大，根字号 16 / 18.4 / 20.8px 真实重排）、备份与恢复（内置密钥整文件加密导出 ENCW / 普通导出剔除密钥与密码 / 从文件导入合并可撤销，保持导入清洗）。首次启动保留一屏隐私说明。
- **删除了整套旧交互**：此刻推荐、主角/备选卡、理由胶囊、眼睛与回掩时长、环境光、3 步导览、粘贴同意条与后台读剪贴板、四格底栏与凸起圆钮、粘贴角标、旧设置 24 项（会员/激活/OCR 配置/提醒/自定义类型/主题/统计等）。现有 13 类卡字段、自定义类型、旧存储键与加密/Preferences 双写保持兼容。

### 验证

- 无头 Edge E2E **96 项断言全过**（冷启动/隐私/设置三项、写一条五种识别、阅读复制与已抄印、按住看全号与防误触、改写与删除撤销、筛选搜索、理帖钉住/取消钉/批量删、字号三档、应用锁设/锁/解/关、返回键分层、普通/加密导出与导入撤销、390 与 360 × 三档字号无横向溢出）。
- `tests/run_all.py` 重写为 B1 契约 + 保留基础设施检查：**PASS 158 / FAIL 0**；`tests/now-rules.test.cjs` **PASS 192 / FAIL 0**；六项样式门禁全过（内联 style 归零）。
- 数据仍本地加密存储、无账号、无埋点、不联网同步；网络仅在你点「扫一扫」时调用百度 OCR。

---

## v2.9.0 — 2026-12-16

### UI 重设计：一屏一个黑

依据 5 份**模拟**访谈（`docs/research/模拟访谈-v2.8-UI交互.md`）与 `docs/design/v2.9-UI重设计方案.md`。本轮只做减法与统一，不新增功能。

- **主色统一**：原来「石墨灰 `#4b5563`」与「此刻墨黑 `#14171d`」两套主色并存，现全 App 统一为一个动作色 `--action`；深色 / 纸感 / 午夜三主题各自反转，避免黑底黑钮。
- **一屏一个黑**：此刻首屏实心深色按钮从 5 个（主角复制 + 3 张备选复制 + 同意条开启）降为 **1 个**（主角复制）；底栏中央凸起钮改描边 + 底座圆环，不再与屏内主操作抢主色。
- **首屏做减法**：理由胶囊（可点、展开 3 行统计、带 01/02/03 序号）删除，改为一行 13px 不可点灰字；语境行（`周四 08:10 · 早高峰`）并入标题右侧副标题，不再独占一行；「全部 N 张」→「看全部 N 张」，字号 13→15px 并上移。
- **备选从卡片改列表**：去掉卡片外壳与「复制/查看」两个按钮，改为一行可点条目（类型色点 + 名称 + 脱敏值 + 箭头），主次靠「有没有外壳」区分而非尺寸差。
- **类型色收敛 6 族**：原 13 种（三绿/两蓝/三棕/两深灰肉眼难辨）收敛为绿/蓝/紫/粉/琥珀/石墨 6 族，并回到此刻主角卡（左侧 3px 类型色窄条）与备选行（色点）。
- **字号与圆角收敛**：字号从 10 余档收敛为 6 档（11 仅角标 / 13 / 15 / 17 / 22 / 30），正文最小 13px（原 11.5–12px 在正午阳光下与夜班读不清）；圆角从 8 档收敛为 3 级（容器 20 / 控件 12 / 胶囊 999）。
- **卡号真正可读**：30px 等宽，去掉 `word-break: break-all`（原来会把 16 位卡号从中间劈开），改为按分组换行；特大字号下不再劈开。
- **眼睛加文字**：纯图标（5/5 受访者首次不知其意）→ 图标 + 「看一眼 / 收起」文字，热区 ≥44px。
- **toast 重做**：从屏幕正中深色方块（正好盖住刚复制的卡、被拇指遮挡、1.6 秒）改为底栏上方胶囊、3 秒、120ms 淡入；去掉弹簧放大。
- **开票信息主角显示与复制一致**：原来主角只显示「公司名称」一行却复制五行，现改为显示整段摘要（公司名 / 税号·开户行 / 账号 / 地址电话），与「复制开票信息」输出完全一致。
- **安装横幅**：从内联样式表（硬编码 `#1a1a2e`）搬进 `components.css` 用令牌，改紧凑单行胶囊，且只在列表模式出现（此刻首屏保持一屏一个黑）。

### 验证

- `tests/run_all.py` **161 断言**、`tests/now-rules.test.cjs` **192 断言**、六项样式门禁全过。
- 无头 Edge 实测：此刻首屏实心深色按钮 **1 个**；字号集合 `{13,15,16,20,30}`（+11 仅角标）；圆角集合 `{12,20,999}`；四主题 × 三档 × 360/390 **零横向溢出**；底栏高度 68/78/88px 随档递增；卡号 30 / 34.5 / 39px 随档放大且不在数字中间换行。
- versionCode 97 / sw v3.27.0。

---

## v2.8.1 — 2026-12-16

### 修复粘贴读不到系统剪贴板

- 新增原生 `ClipboardPlugin`（`readText` / `writeText`，基于 `ClipboardManager`）并注册到 `MainActivity`；App 内读取剪贴板改为**优先原生插件**、Web Clipboard API 仅作浏览器回退。修复 Android WebView 中 `navigator.clipboard.readText()` 不可用导致底栏「粘贴」始终提示没认出、回前台角标不亮的问题。
- 复制侧同步补原生写入回退（WebView 拒绝写剪贴板时仍可成功）。
- 插件总数 8 → 9；`tests/run_all.py` 161 断言全过（含原生剪贴板插件注册与前端优先调用断言）。
- versionCode 96 / sw v3.26.1。

---

## v2.8.0 — 2026-12-16

### 「此刻」体验修复（工单 01–06）

- **冷启动首屏可读**：候选面板每张卡新增「复制」「查看」两个显性按钮（复制不跳页、写完整值），面板上方新增「全部 N 张」「管理」两个入口；新增 3 步新手导览（点卡片看详情/复制 → 眼睛显示后自动遮 → 底栏「粘贴」记一张），可跳过，任何结束方式都只出现一次。
- **「最近复制的号码」先问再读**：新增三态同意（未选择 / 开启 / 否），**未选择前回前台不读取任何内容**；此刻首屏底部非模态同意条提供「开启」「先不了」，设置「此刻推荐」分组顶部同步一个开关；手动点「粘贴」在任何状态下都可用且不改变同意值。用户可见文案统一改称「最近复制的号码」，不出现「剪贴板」。
- **主角纠错更清楚**：按钮改「今天先不用」，点击 toast 说明「只降低这张卡 24 小时的推荐，不会删除或修改卡片」，首次出现一行小字「只降低推荐，不删卡」。
- **显示偏好三组**：眼睛显示时长 10 / 20 / 30 秒（无关闭项，主角与粘贴面板共用）；环境光 标准 / 柔和 / 关闭；字体大小 标准 / 大 / 特大（根字号 16 / 18.4 / 20.8px，全站真实重排）。
- **底栏防误触**：四格各 25%、可点区 ≥48px、格间 ≥8px，中央「＋新增」为凸起圆钮（直径 ≥48px，不覆盖相邻热区），粘贴角标绝对定位且不拦截点击；底栏高度改为 `4.25rem`，随字号档位真实加高（68 / 78 / 88px）。
- **保存即见结果**：手动新建、OCR、粘贴确认面板保存后统一进入该卡详情并保留「已保存」；详情页顶部新增显性「编辑」入口（图标 + 文字，热区 ≥44px），编辑保存回详情并即时更新，不改变复制次数 / 置顶 / 创建时间。

### 开票信息类型（工单 07–08）

- **第 13 个内置类型「开票信息」🧾**：排在「联系人」之后、「会员卡」之前；固定五字段（公司名称必填、税号、开户行、账号、地址电话）+ 可选备注，全部不脱敏、无到期字段、不参与到期提醒。
- **两种一键复制**：详情页提供「复制开票信息」（多行）与「复制一行式」；列表与「此刻」的复制按钮对开票卡默认输出多行，toast 为「已复制开票信息」，不露全文；空字段省略、备注不进入输出；复制计入「此刻」推荐统计（按整卡信息类），保存新卡不计入。
- **粘贴开票信息**：底栏「粘贴」的识别优先序改为 **开票信息 → 身份证 → 银行卡 → 手机号**；带标签的开票文本（多行财务回执或一行式）会弹出开票确认面板，五字段可编辑、缺失留空不臆造，公司名称为空时阻止保存；未命中回落原三类，提示改为「没认出卡号 / 身份证号 / 手机号 / 开票信息」。
- **兼容**：搜索覆盖公司名称 / 税号 / 开户行 / 账号 / 地址电话；排序、置顶、标签、编辑、删除与其他内置类型一致；备份 / 导出 / 导入后开票字段完整可恢复，旧备份缺该类型时导入不报错。

### 工程与验证

- `now-rules.js` 新增 `INVOICE_FIELDS` / `parseInvoice` / `formatInvoice` 与 `heroFieldOf` 开票分支；规则单测 **192 断言**、仓库回归 **159 断言**、六项样式门禁全部通过。
- 无头 Edge 实测：全新安装导览 / 同意条 / 拒绝不读取（19 项）、同意开启角标与首次提示（10 项）、主角与降权（18 项）、回落面板与环境光与眼睛时长（14 项）、三档 × 四主题 × 360/390（5 项）、编辑与开票复制粘贴搜索统计（17 项）、`NOW_HOME_ENABLED=false` 回退（17 项）全部通过；备份构造器实测不含同意 / 提示 / 推荐统计，字体 / 眼睛 / 环境光偏好保留。
- 数据仍本地加密存储、无账号、无埋点、不上传；界面不出现「AI / 智能推荐 / 大模型 / 助手」。
- versionCode 95 / sw v3.26.0。

---

## v2.7.1 — 2026-12-16

### 修复下载链被安全风险拦截

- **App 内下载链接切换**：`DOWNLOAD_URL_APK` 由 `raw.giteeusercontent.com` 直链改为 Gitee Release 附件 `https://gitee.com/zhongda-st/cardwallet-release/releases/download/v2.7.1/cardwallet-latest.apk`（「检查更新 → 下载新版」与「分享 App」同链生效），不再触发安全信誉库对 `raw.giteeusercontent.com` 的风险拦截。
- **更新的 Gitee 发布页常量**：`DOWNLOAD_URL_GITEE` 同步指向 `releases/tag/v2.7.1`。
- 其余功能与 v2.7.0 一致；`tests/run_all.py` 断言同步改为校验新主链且禁止回退旧风险域名。versionCode 94 / sw v3.25.1。数据本地加密存储，不上传服务器。

---

## v2.7.0 — 2026-12-16

### 此刻首屏 + 粘贴即记（全程本机、可解释、可关闭）

- **此刻首屏（默认）**：标题「此刻」+ 语境行（周几 / 时间 / 早高峰 / 午间 / 晚间 / 日常 / 周末）；状态矩阵：0 张空态 / 1 张必然态 / 2–3 张 2×N / ≥4 张 2×2 / 达阈值（5 次且跨 2 个自然日）主角 + 最多 3 备选；长按标题或设置切换此刻 ↔ 列表并持久化；「全部 N 张」临时列表带返回；底栏变为 此刻 / ＋新增 / 粘贴 / 我的。
- **主角卡**：脱敏展示 + 眼睛显示明文（10 秒自动回掩）；理由胶囊仅陈述可核对事实（置顶 / 到期 / 近 7 天 / 近 8 周时段惯性）并原地展开 3 行明细；「今天不用」仅对单张卡 24 小时降权并立刻换人，全部点过回落候选面板；复制写完整原值，toast 脱敏摘要（如 `已复制卡号 6225 **** 8842`）+ 末四位反白 600ms + 轻触感。
- **规则模块与本地统计**：新增独立零依赖 `now-rules.js`（时段 / 到期 / 阈值 / 评分 / 字段映射 / 理由 / 脱敏 / 入账 / Luhn / 身份证校验 / 剪贴板整串解析 / 74 条 BIN 表）；统计加密存 `cardwallet.now.v1`（56 天滚动窗口、5 秒同卡去重、备注不计入、不进备份与导出）。
- **粘贴即记**：点击底栏「粘贴」现场重读剪贴板并整串识别 银行卡 / 18 位身份证 / 手机号（身份证 → 银行卡 → 手机号优先）；半成品确认面板（脱敏预览 + 眼睛、借记 / 信用切换、发卡行 / 持卡人 / 有效期可补、补充信息打开原表单）；未命中仅提示「没认出卡号 / 身份证号 / 手机号」；保存不计推荐统计。回前台只静默读一次，命中仅亮「粘贴」角标（点击 / 60 秒 / 后台清除）。
- **设置「此刻推荐」**：个人总开关（关闭即回列表、停统计、不读剪贴板，主动点粘贴仍可用）、首屏模式、11 行只读本地统计（含当前首屏）与阈值进度、清除推荐数据（二次确认）；编译级 `NOW_HOME_ENABLED` 可一键精确回 v2.6。界面不出现「AI / 智能推荐 / 大模型 / 助手」。
- **D+ 视觉**：`--now-*` 令牌与 dark / paper / midnight 覆盖；仅此刻背景层三团低饱和径向渐变环境光随主角类型换色（绿 / 蓝靛 / 紫 / 暖），无 `filter: blur`；27px 等宽卡号、22px 标题、控件纯色；`prefers-reduced-motion` 关闭动效；热区 ≥44px；六项样式门禁基线不升。
- **工程**：`build-release.sh` 资源同步五件套（+ now-rules.js）；`tests/run_all.py` 109 断言 + `tests/now-rules.test.cjs` 149 断言全过；无头 Edge 65 项实测与编译开关关闭实测通过。
- versionCode 93 / sw v3.25.0。数据本地加密存储，不上传服务器。

---

## v2.6.0 — 2026-12-15

### 石墨浅灰高级配色：纯色无渐变，玻璃质感保留
- **整体配色换为中性石墨灰**：冷灰白底 + 石墨灰主色/文字，彻底去除上一版的"政务蓝"高饱和感，更克制高级。
- **全局去掉渐变**：移除背景 5 处彩色光斑渐变改纯色；移除 4 处主色渐变按钮（FAB/主按钮/头像等）改纯色，彻底无渐变。
- **玻璃质感完整保留**：blur(26px) 饱和 215%、半透明填充 .42、顶边高光、厚度阴影、sheen 斜光一个参数未动——只是背景变纯色后，质感改由高光与厚度体现。
- 保留删除红 / 免费绿等功能性语义状态色（非装饰渐变）。
- 六项样式门禁全通过；首页/详情/我的三页实测零 JS 错误、无裁切。
- versionCode 92 / sw v3.24.0。数据本地加密存储，不上传服务器。

---

## v2.5.0 — 2026-12-15

### 真·液态玻璃：高通透 + 强折射质感

> v2.4.0 换成了信赖蓝配色，但卡片/顶栏其实是不透明的——背景光斑被挡住，看不到玻璃质感。本版把默认主题改成真正的液态玻璃：半透明卡片透出背景光斑、强模糊折射、顶边高光与厚度阴影，且文字依旧清晰。

**玻璃质感升级（styles-src → styles.css，六项门禁全通过）**
- 玻璃填充不透明度 .62→.42，通透度大幅提升：每张卡片能透出不同颜色光斑（身份证淡绿 / 借记卡蓝 / 账号淡紫 / 信用卡蓝紫）
- 模糊 18px/180%→26px/215%（含亮度 1.07），玻璃折射感更强
- 减弱并收窄白色 sheen 反光（.72→.58、覆盖 42%→30%），避免白光盖住透过的光斑色——让"通透"真正可见
- 底边暗边 .10→.16、外投影 .22→.30，玻璃厚度与浮起感更明显；光斑浓度整体提高
- 修复半透明后左滑删除按钮透红问题（操作层默认隐藏、左滑打开才显色，打开态取消模糊保证按钮可读）
- 深色/暖纸/深夜三个主题保持原外观不变

**验证**
- 六项样式门禁全通过（裸色值 0、内联 style 100/100、px 109/109、主题块 5/5、var fallback 0、合成新鲜度）
- 浏览器实测：首页/详情/我的三页零 JS 错误、无重叠裁切、无横向溢出，文字清晰可读
- APK 校验：versionName=2.5.0 / code 91 / sw v3.23.0

---

## v2.4.0 — 2026-12-15

### 信赖蓝液态玻璃主题 + 全功能免费开放

> 默认主题整体升级为「信赖蓝液态玻璃」：冷蓝白底 + 柔和蓝色光斑 + 金融深蓝主色（#2B5AA8）+ 深海军蓝文字，卡片浮起于光斑之上、顶栏/底栏玻璃态。同时新增收费总开关并默认关闭——所有功能（含 OCR、PDF 导出）无限次免费使用。

**主题与视觉（styles-src → styles.css，六项门禁全通过）**
- 新增信赖蓝原色板（tokens.css Primitive 层），`/:root` 默认浅色主题整体换色
- 背景三处柔和蓝色光斑（`--app-bg`），让玻璃卡片"有东西可透"
- 主色/渐变/投影/焦点环/选中态/骨架屏统一为金融蓝调；dark/暖纸/深夜三主题保持原样
- 保留卡片类型色系统（借记卡/证件/会员等色标不变）、卡号脱敏、双主题

**商业化开关（app.js）**
- 新增总开关 `PAYMENT_ENABLED = false`（当前关闭）：关闭时 `canUseFeature()` 恒可用、`incrementUsage()` 不计数
- 设置页显示"当前版本全部功能免费开放"、我的页显示"全部免费"徽标，购买/激活入口隐藏且被事件守卫拦截
- 数据持久化字段（activated/usage）保留，未来开启开关即可无缝恢复收费

**验证**
- 六项样式门禁全通过（裸色值 0、内联 style 100/100、px 109/109、主题块 5/5、var fallback 0、合成新鲜度）
- 浏览器实测：首页/详情/我的/设置页视觉无重叠裁切、零 JS 错误、收费关闭态正确
- APK 校验：versionName=2.4.0 / code 90 / sw v3.22.0 / 签名 CardWallet / md5 e0f79f61...

---


## v2.3.2 — 2026-12-02

### 修复：坚果云备份失败（409） + PC 查看器改版

> 用户反馈「坚果云备份失败，提示 409」。根因为 Android 的 `HttpURLConnection.setRequestMethod()` 不支持 MKCOL/PROPFIND（抛 ProtocolException），导致同步目录创建失败、PUT 上传时坚果云报 409 AncestorsNotFound；JS 层又忽略了建目录结果。本版改用原生 SSLSocket 直发 WebDAV 请求，并做 PC 查看器界面与配置精简。

**手机 App（app.js / 原生）**
- 新增 `WebDavHttp.java`：用 SSLSocket 手写 HTTP，支持 MKCOL/PROPFIND/PUT/GET 任意方法，零第三方依赖；加坚果云域名白名单防滥用
- `HttpNativePlugin.request` 改走 WebDavHttp，彻底绕开 setRequestMethod 方法白名单
- JS 层校验 MKCOL 结果（201/405/409 视为目录就绪），失败不再盲目 PUT；细化账号/应用密码错误提示
- 版本四件套：2.3.2 / code 89 / sw v3.21.0

**PC 查看器（web/）**
- 界面重新设计：私人档案馆风格（衬线标题 / 编号系统 / 纸张纹理 / 精致双主题）
- 减少配置输入：首屏只填账号、应用密码、备份密码 3 项；同步目录 / 文件名 / 代理收进「高级设置」
- 代理配置可勾选「本机记住」（localStorage 跨会话回填）；备份密码永不落盘、不进 localStorage

**验证**
- 坚果云 WebDAV 实测：MKCOL 201 → PROPFIND 207 → PUT 201 → GET 200 → DELETE 204 全通过
- `web-viewer-test.py` 27/27 通过（含解密渲染、脱敏、记住配置、安全边界）

---

## v2.3.1 — 2026-12-02

### 修复：下载链接与版本更新国内可达性

> 用户反馈「下载链接失效（页面打不开/转圈）」「检查更新提示失败」。根因为 App 内下载按钮硬编码 GitHub Pages（国内常不可达）、更新源硬编码单一 Gitee raw 地址（302 跳转易失败）。本版改为国内可靠直链 + 多源互备。

**手机 App（app.js）**
- 下载主链接：`DOWNLOAD_URL_APK` 改指向 Gitee CDN 直链 APK（`raw.giteeusercontent.com/.../cardwallet-latest.apk`），免登录、微信可达、国内高速；实测全量 MD5 与 v2.3.0 一致
- 「分享下载」与「检查更新 → 下载新版」按钮均改用直链 APK，不再依赖 GitHub Pages（国内打不开/转圈）
- 检查更新重写为**四源 fallback**：`raw.giteeusercontent` 直链 → `gitee.com/raw` → `jsDelivr` → `GitHub raw`，任一成功即停止；逐源 try/catch 自动切换
- 增加内容有效性校验：必须含 `## vX.Y.Z` 版本号标记，防止把 HTML 错误页/微信 OAuth 登录墙误判为有效 CHANGELOG
- 版本四件套：2.3.1 / code 88 / sw v3.20.0

**验证**
- `v231-test.js` 17/17（下载直链常量、多源逻辑、版本号解析、门禁、发布面）
- 多源 fallback 运行时 E2E：首源失败切换、登录墙跳过、全失败提示、真实首源解析四场景全过
- 六项样式门禁全过（内联 style 仍 100、px 仍 109，未新增）

---

## v2.3.0 — 2026-11-29

### 坚果云加密同步 + PC Web 只读查看器

> 用户需求：①「需要一个 web 端，用来 pc 端查看信息」②「需要支持备份配置文件和数据到坚果云」。方案定稿（用户 4 项全选推荐）：PC 只读查看 + 手动备份 + 用户自设密码 ENC2 + 复用现有 CloudBase 云函数做代理。

**手机 App（app.js）**
- 「我的 → 数据」新增「坚果云同步（v2.3.0）」分组：坚果云配置 / 备份到坚果云 / 从坚果云恢复三个入口
- 配置存 `settings.cloud`（账号/应用密码/目录/文件名），**备份密码不落盘**——每次操作现场输入
- 备份：`buildBackupForEncryption()` → `encryptBackupWithPassword()`（PBKDF2-SHA256 10万次 + AES-256-GCM，格式 `ENC2:`）→ 原生 PUT 到坚果云；恢复：GET → `decryptBackupWithPassword()` → 复用 `processImportText()`（字段清洗/自定义类型合并/付费字段防重置）
- `cloud` 凭证块在两个备份构建函数中均剔除，绝不进备份文件；密码强度要求 ≥6 位（非 4 位 PIN）
- 先 MKCOL 建目录（幂等）再 PUT；无原生 HTTP 环境明确提示「需在 App 内使用」，不静默失败

**Android 原生（HttpNativePlugin.java）**
- 新增通用 `request` 方法：支持 method/headers/body/timeoutMs，覆盖 WebDAV 的 PUT/MKCOL/PROPFIND；原 get/post 保留零回归

**CloudBase 代理（05-开发者工具/cloudbase-webdav-proxy/）**
- 新增 `webdav-proxy` 云函数：GET/PUT/PROPFIND/MKCOL 透传；三层防护——访问密钥 `CW_PROXY_KEY` + URL 白名单锁定坚果云（`new URL()` 规范化后再校验 pathname 防 `..` 逃逸）+ 凭证仅内存转发不落盘不记日志

**PC Web 只读查看器（web/）**
- 独立静态页：输入坚果云账号/应用密码/备份密码/代理地址与密钥 → 经代理拉 ENC2 → WebCrypto 本地解密 → 只读卡片网格（搜索/复制/证件照查看/刷新）
- 备份密码绝不发送；坚果云凭证仅存 sessionStorage（关闭标签即失效）；深色模式 + 响应式
- 修复真实 bug：`.photo-mask{display:flex}` 覆盖 `[hidden]` 导致隐藏遮罩拦截点击，加 `[hidden]{display:none!important}`

**验证**
- v230_test.js 33/33；webdav-proxy-test.js 13/13（含路径穿越/开放代理攻击用例）；web-viewer-test.py 19/19（真实 ENC2 端到端：解密/搜索/复制/刷新/错误密码/退出）；v227 回归 39/39；六项样式门禁全过；App 数据页 Playwright 渲染三个入口可见

---

## v2.2.7 — 2026-11-24

### 明文流量收紧（安全加固）+ Obtainium 自动更新渠道

> 承接「应用商店上架可行性分析」与「GitHub 同类项目调研」两项结论：全局明文流量配置与信任用户 CA 是 Google Play / IzzyOnDroid 收录的共同前置风险；同类隐私卡包普遍采用 Obtainium + GitHub Releases 分发。本版一次性完成两项零风险加固，纯配置与分发层改动，App 行为零变更。

**Android 网络安全配置（03-Android原生工程）**
- `res/xml/network_security_config.xml`：`base-config` 的 `cleartextTrafficPermitted="true"` → **`false`**；移除 `certificates src="user"`（不再信任用户自行安装的 CA，防中间人抓包读取银行卡/证件信息）；删除 vercel.app / upstash.io / workers.dev / aip.baidubce.com / rest.baidubce.com / fanyi-api.baidu.com 六个外部域名的明文白名单
- 仅保留 `localhost` / `127.0.0.1` 回环地址明文许可（本地调试与插件回环通信，数据不出设备）
- `AndroidManifest.xml`：`android:usesCleartextTraffic="true"` → **`false`**（minSdk 23，对 NSC 未覆盖的老系统同样生效，双保险）
- **兼容性核实**：Capacitor `server.androidScheme = "https"` + `hostname = localhost` + `allowMixedContent = false`，WebView 本地资源走 `https://localhost`，不依赖明文；全工程无 `http://` 请求，CloudBase / 百度 OCR / jsdelivr CDN / Pages 全部 HTTPS —— 收紧后功能零影响

**Obtainium 接入**
- 在公开发布仓 `Tony-zd/cardwallet-release` 建立 **GitHub Release**（tag `v2.2.7`，附 `cardwallet-v2.2.7.apk`），Obtainium 以仓库 URL 为源即可检测版本并自动更新
- 下载页新增「🔄 自动更新（推荐）」区块：官方 redirect 一键导入深链 + Obtainium 徽章 + 手动源 URL
- README 新增 Obtainium 章节与发布流程步骤（每版必须同步创建 GitHub Release，否则自动更新断档）

**验证**
- 解包验证：versionName 2.2.7 / versionCode 86 / applicationId com.cardwallet.app；Manifest `usesCleartextTraffic="false"`；编译后 NSC（`res/8G.xml`）base-config=false、仅 system CA、仅回环白名单；签名 `CN=CardWallet` SHA-256 `00a57aa0…` 与历史一致；assets/public 四件套 md5 与源码逐值一致
- 六项样式门禁全过；APK md5 `aa91812e683c22f6f77e2bf5a67ecf27`（9,798,648 字节）

---

## v2.2.6 — 2026-10-27

### 全站按钮体系统一「体系 A · 淡彩呼吸」

> 用户反馈：「按照一个按钮样式改了之后，觉得整个 app 所有的按钮样式都可以设计一下，不然感觉不协调，不一定要一样但一定要整体协调」。产出全站按钮体系 UI 稿（诊断：4 套圆角/3 套高度/2 套字重/3 种填充混用；按五职责层给出 A 淡彩呼吸 / B 实心层级 / C 柔胶囊三套）后，用户选 A。

- **五职责层骨架**：①页面主 CTA（一屏唯一实心渐变+柔投影）②次级（中性灰底）③行内（类型色淡底）④危险（淡红底红字）⑤图标钮（34px 级灰底按压显色）
- **.btn 家族**：primary 实心纯色 → 实心渐变 `linear-gradient(135deg, primary, primary-2)` + `--shadow-primary`；ghost 白底 1px 描边 → 中性灰底无描边；danger 白底红描边 → 淡红底红字无描边；字重 600 → **700 全站统一**；按压 opacity .8 → **scale(.97) 统一**
- **弹窗动作条 sheet-actions**：40px/20px 胶囊 → 42px/12px；primary 变体加渐变投影；secondary 主色字 → 中性灰字；ghost 字重 500 → 700
- **图标钮统一**：dd-sort 42px/12px/白底描边 → 40px（与并排下拉齐高）/11px/灰底/按压显主色；meta 行 eye-btn 32px 正圆主色 → 34px/11px/灰字按压显色；copy-btn 40px 正圆 → 34px/11px 同语言
- **孤档废除**：btn-sm 圆角 8px → 10px（全站圆角收敛两档：按钮 ≤12px / 图标 11px）；btn-ocr 字重 500 → 700；detail-pdf 虚线钮与 btn-ocr 语言统一（主色淡底+虚线边）；PWA 安装横幅 ib-btn 圆角 8px → 10px、字重 600 → 700
- **v2.2.5 成果完整保留**：卡片操作条 37px/11px/类型色淡底、k-{kind} 注入、--tc/--tc-soft 令牌零改动
- **深色模式**：全部走语义令牌（surface-2/text-2/danger-soft/danger-on-soft/primary-2/shadow-primary），四主题自动适配，渲染验证实测通过
- **未改动**：左滑操作块（uc-act 实色为手势强确认语义）、tabbar 中央 FAB（渐变+投影本就是主 CTA 语言）、头像浮动编辑钮（正圆装饰元素）
- **验证**：v226_test.js 新增 48 项全过；v221/v222/v223 回归 45/33/73 全过；v225 结构性断言全过（版本号类 5 项为过时断言）；六项样式门禁通过；Playwright 真实结构计算样式断言（五职责层 + 深色适配）通过

---

## v2.2.5 — 2026-10-27

### 首页操作按钮「方案一 · 留白呼吸」改版

> 用户反馈：「首页这个卡片列表，卡片的样式不够美观精致，请重新设计几种卡片样式，给出 ui 稿」。产出四方案 UI 稿（留白呼吸 / 左色带 / 渐变卡头 / 紧凑行，真实数据渲染）后，用户决定「用方案一，但是只改按钮样式」——卡片结构、图标、投影、描边、脱敏值展示等一律不动，仅重做操作条。

- **主按钮类型色淡底**：`.ur-copy` 从实心靛蓝（`--primary` + `--shadow-primary` 投影）改为所在卡片类型的 10% 淡底 + 同色文字（`--tc-soft` / `--tc`），与图标底、类型徽章同源，整屏视觉噪音大幅下降
- **次按钮中性化**：`.ur-copy-all` 从主色淡底改为中性灰底灰字（`--surface-2` / `--text-3`），不再与主操作抢权重
- **按钮微调**：高度 44→37px、圆角 12→11px、字号 13→12.5px、字重 800→700、按钮内图标 15→13px、按钮间距 9→8px、次钮宽 112→108px；按压态 `scale(.97)` 保留
- **类型色注入方式**：`.ucard` 根元素新增 `k-{kind}` class，12 个内置类型色在 tokens.css 定义为 `--tc` / `--tc-soft`（8 位 hex 10% 透明度，与现行 `${color}1a` 内联用法视觉一致，全 WebView 兼容）；v2.0 自定义类型无对应 `k-*` 类，自动回退主色，行为不变
- **门禁合规**：内联 style 保持 100 处不增（未引入新内联样式）、裸色值 0、var fallback 0、主题补丁零散落、styles.css 与 styles-src/ 同步，六项样式门禁全部通过
- **渲染验证**：真实卡片结构 + 合并后 styles.css 经 Playwright 计算样式断言：四类型按钮色值与图标底逐值一致、自定义类型回退主色、37px/11px/12.5px/无投影全部到位
- **无行为变更**：按钮的 data-act / title / 文案、左滑编辑删除、复制次数角标、卡片排序等逻辑零改动；卡片其余样式（图标/徽章/投影/描边/脱敏值）未动

---

### 更新日志清空 + 公开发布准备

> 用户决定：清空 app 与下载页的更新日志信息，以干净面貌对外发布（配套海报 + 软文推广）。

- **app 内更新日志整体移除**：删除 `changelogHTML()`、`DOC_PAGES` 注册项与关于页「更新日志」菜单项（关于页保留 检查更新 / 帮助说明 / 问题反馈）
- **下载页更新内容区清空**：发布仓 index.html 的 31 个历史版本 changelog 块全部移除（主要功能 / 安装说明等保留）；`update-release-surfaces.py` 改为「剥离全部 changelog 块」并删除版本块常量
- **仓库 CHANGELOG.md 保留**：开发变更档案不清空，仅清用户可见面
- **无功能变更**：卡片数据、加密导出（ENCW）、导入兼容等行为与 v2.2.3 完全一致

---

## v2.2.3 — 2026-10-21

### 导出备份二选一（内置密钥整文件加密 / 不加密普通备份）

> 用户反馈：「配置导出加密不是要这个效果，不要有什么加密开关，要么导出不加密，要么导出加密，加密的话要么全部内容加密（不确定是否可行），要么文件加密，先出一个方案看一下，不要有用户设置密码才能导出配置加密这个操作」；方案确认后进一步明确「现有的完整备份删掉，用文件加密替换，普通导出备份保留」。

- **导出备份二选一（无开关）**：「🔐 加密导出（推荐）」用内置密钥对整份文件做 AES-256-GCM 加密（新增 `ENCW:` 前缀，格式与 ENC2 同构、密钥改为内置派生），只能在卡包 App 内导入自动解密、无需密码；「📄 普通备份文件」维持不加密明文 JSON（剔除 OCR 密钥等敏感字段）。导出加密不再依赖应用密码，也不需要「先设置密码」
- **入口精简**：移除「完整备份」与「加密备份文件（ENC2 密码加密）」两个导出选项；`buildFullBackup` 改为 `buildBackupForEncryption`（敏感字段明文携带、由整文件加密保护）。ENC2 / ENC1 的**导入侧解密分支全部保留**——v2.2.2 及更早导出的备份文件照常可导入（旧加密备份仍弹密码验证、旧完整备份仍自动解密）
- **回滚 v2.2.2 开关式导出加密**：数据页「导出加密」开关、`exportEncrypt` 默认配置、开启即直出的分支全部移除；数据页说明块改为「导出备份二选一」口径
- **安全边界（不夸大）**：内置密钥防误分享与随手查看，不防逆向提取密钥后的定向解密——与既有 ENC1 字段级加密同级的信任定位
- **测试**：新增 v223_test.js 73 项（ENCW 往返 / 篡改检测 / 非法输入、旧格式 ENC2/ENC1 导入兼容机器、新面板两项与无密码依赖、加密导出对象字段口径、回滚源码断言）；v221 45 项、v222 33 项回归通过；v210 历史 2 项失败经基线复跑确认为过时断言

---

## v2.2.2 — 2026-10-21

### 导出加密配置 + 详情页两处精简

> 用户反馈三连：①「数据配置导出支持加密，或者不加密，加密的话对整个文件加密」②「卡片详情页如果不存在图片，不要显示 pdf 导出按钮」③「卡片详情页面不要显示创建时间更新时间，但是数据正常记」。

- **数据页「导出加密」开关（默认开）**：开启时点「导出备份」直接整文件加密（应用密码派生密钥，复用 ENC2: 整文件机制），导入时验证密码；未设应用密码时回退多选面板并提示，不会卡死导出。关闭时保持原三选项面板（完整备份 / 加密备份文件 / 普通备份）
- **备份对象构建抽为 `buildBackupExport()`**：加密直出与原多选面板共用同一组装逻辑（version 3，剔除 OCR 密钥 / 密码哈希 / 激活与试用状态）
- **详情页 PDF 入口按有无图片显隐**：`detailPdfSection(card)` 纯函数，无 `card.photo` 时不渲染按钮（导出能力本身不变，无图时导出无意义）
- **详情页移除创建 / 更新时间行**：仅 UI 移除，`createdAt/updatedAt` 照常写入，仍参与排序与首页渲染签名

---

## v2.2.1 — 2026-10-21

### 账号卡片默认标签「账号」

> 用户反馈：「账号卡片比较特殊，不应该和其他卡片混在一起」。评估后采用轻量落地：暂不改动信息架构（四 Tab / 分组 / 密码本等页面方案不实施），给账号类卡片默认打「账号」标签，复用 v2.0 已有的标签筛选体系，改动最小、当天可发布。

- **新建账号卡预填**：添加卡片页选中「账号」类型时，标签行自动带上「账号」（可见、可删）；切到其他类型时自动摘除预填项，用户手动增删的其他标签一律保留
- **存量与导入自动补**：`parseCards` 加载时幂等补齐（单卡标签数已满 8 个则跳过，不挤掉用户已有标签）；导入备份经 `sanitizeImportedCard` 同样补齐，口径一致
- **筛选即刻生效**：首页标签筛选条（v2.0 A3）出现「账号」筛选项，可与类型筛选叠加；关键词搜索也能命中标签
- 实现：`ensureAccountTag`（幂等补齐）/ `syncAccountTagDraft`（表单草稿预填与摘除）两个纯函数 + 3 处调用点（parseCards / sanitizeImportedCard / 类型切换），编辑保存不强制回填——标签始终归用户管

---

## v2.2.0 — 2026-10-22

### 样式框架四件套：Tokens 两层架构 / 五基础组件 / 目录分层 / 业务孤岛收编 + CI 门禁

> 治理目标：把 v1.x 以来在 styles.css 单文件里自然生长出的 2300 行样式，重构为「设计令牌两层（Primitive→Semantic）+ 四主题覆盖」的可治理体系；组件只引用语义令牌，主题只覆盖语义层，裸色值/写死色归零。

- **B1 Tokens 两层架构**：原散落各处的色值/圆角/阴影/动效全部收敛为两层令牌。语义层默认浅色 + dark/paper/midnight 三主题块覆盖，11 + 10 + 11 条 scattered 主题补丁全部收敛为令牌（主题补丁清零）；新增语义令牌：type-opt 选中态、card-border、menu-list、search、skel-shimmer、tile 瓦片系、press-overlay、on-primary-15/72、danger-line、ok-line、knob-line、toast-bg、editor-bg/text-3 等
- **B2 五基础组件**：抽取 .btn/.card/.field/.list-row/.chip 五个基型 + 分组修饰符（chip-{warn,danger,ok,info}）；app.js 模板中 8 处写死内联色值改用组件类；删除死代码 .tag* 系
- **B3 目录分层**：styles.css 拆分为 styles-src/ 四文件（tokens 248 行 / base 224 / components 1368 / features 457），新增 merge-styles.sh（合并）与 check-styles-fresh.sh（防陈旧，styles.css 头注「由四文件生成」）；拆分经 40 视图 × 4 主题像素回归 40/40 零视觉变化
- **B4 业务孤岛收编**：OCR 配置状态卡、底部面板按钮、导出成功信息区、旋转裁剪编辑器、Toast、Switch 滑块等孤岛样式全部令牌化；修复深色/暖纸主题下导出信息区写死 #f7f8fa 亮灰块（约 19% 画面差异）、底部面板主按钮仍是 v1.x 天蓝 #5dade2 未跟随 v2.0 靛紫主色两处主题断裂
- **CI 样式门禁** check-style-gates.sh（基线制只减不增）：裸色值 0 / 内联 style 100 / 内联 px 声明 109 / 主题补丁收敛 tokens.css / var fallback 0 / 合成新鲜度；已接入 build-release.sh [1.5/6]，样式不合规直接阻断发布构建
- **回归方法升级**（噪声根因定位）：入场动画 300ms 采集相位差导致亚像素文字抗锯齿噪声误报——harness 加入 350ms 预等 + 动画状态检查 + 连拍稳定性哈希（12 次重试），diff 工具加入 3×3 腐蚀过滤（AA 细线不计入），区分 raw%/实体% 双指标
- 验证：B1/B2/B3/B4 四轮像素回归（40 视图 × 4 主题）逐轮验收；B4 另采 16 组同会话 A/B 专项对照（4 主题 × 4 弹窗视图）逐项定性；e2e 全量回归 14 个套件零产品回归（4 项失败均为基线上同样失败的历史过时测试：.hs-btn 控件移除 / 类型计数演进 / 启动时序重构 / 测试脚本自身 bug）

---

## v2.1.9 — 2026-10-21

### 启动零转圈 + 修「点我的概率跳回首页」

> 用户反馈：①「首页的转圈刷新是必须的嘛，每次一进来就是这个转圈刷新，让人感觉不爽」②「总是会概率出现点击我的，然后跳回首页」。

- **启动链两段式重构（常规启动零转圈）**：原流程先渲染首屏、再 await 含 Preferences 原生桥的整条长链（Keystore 检查→解密→Preferences 恢复），窗口期首页只能显示「加载中」。现拆为：第一段 checkCrypto→卡片/设置从 localStorage 直读解密→主题→渲染首屏（数据先行，常规启动直接出列表）；第二段隐私协议→Preferences 权威路径覆盖→首装时间→`renderView(state.view)`。权威值与快照一致时首页签名短路，零重建不闪
- **新增设置本地快路径** `loadSettingsFromLocalFast`：只读 localStorage 不等原生桥，供第一段首屏使用
- **骨架屏替代 spinner**：`.list-loading` 由转圈改为三张微光骨架卡（深色主题单独适配 shimmer 配色）；加载态仅剩首装/解密异常路径
- **修返回手势误触（问题②路径1）**：`backOneLevel()` 加 300ms 时间窗——进入新视图 300ms 内的返回事件按误触吞掉（仍消费不退出）；全面屏手机点右下角 tabbar「我的」时，点击与系统预测性返回手势竞争导致刚到「我的」即弹回首页
- **修 sw 热更新踢回首页（问题②路径2）**：`controllerchange` 触发 reload 前把当前视图写入 sessionStorage，boot 时恢复（支持 detail 带卡恢复）；只读视图白名单恢复，表单工作流不恢复
- **tab 高亮收口**：`go()` 统一驱动 home/add/profile 三主 tab 的 active（render 函数尾部兜底保留为幂等），消除 applyHomeChrome/renderProfile 分散维护的残留
- 排查记录：浏览器 100 轮四场景压力测试未复现（原生桥时序被压缩，见研究报告），本次修复基于静态全链路穷举锁定的两条真实路径
- 验证：v2.1.9 专项 e2e（数据先行零转圈/骨架兜底/reload 恢复/返回窗口/四主题）、v2.1.8 回归 31/31、v2.1.6 14/14、v2.1.4 26/26、v2.1.1 48/48、机检 44 项

---

## v2.1.8 — 2026-10-20

### 所有卡片预览删除（v2.1.6 / v2.1.7 收口）

> 用户原话：「所有的预览都删掉」。

- **详情页 hero 封面预览删除**：`renderDetail` 首行的 `detail-hero`（cardVisualHTML 封面卡）整体移除，详情页打开即「复制全部信息」+ 信息清单；至此添加卡片、编辑卡片、卡片详情三处卡片预览全删净
- **死代码连根清除**：`cardVisualHTML` 函数（含身份证特判分支）、仅它使用的 `HOLDER_LABEL` 常量、styles.css `.card-visual` 全套（::before/::after 光斑、cv-top/bottom/number/holder/brand/chip、id-card 证件样式、12 个 data-kind 渐变、custom-kind 自定义 Type 渐变）、`.detail-hero` 间距规则、深色/纸墨/午夜三主题的 `.card-visual` box-shadow 微调
- **保留边界（功能流预览，非卡片预览）**：OCR 拍照确认预览（ocr-photo-preview，拍照后核对再识别）、旋转裁剪画布预览（#cePreview，裁剪操作界面本身）、导出 PDF 前 A4 排版预览（#pdfPreviewCanvas，确认排版再保存）——三者删任一即断对应功能，故保留
- 影响面评估：`displayTitle/displayNumber/displaySub/maskStr/customKindOf` 等封面曾用的共用函数在首页列表、复制、PDF、搜索处仍有多处调用，不受影响；首页紧凑列表的左侧色标（KIND_COLORS）保留
- 验证：v2.1.8 专项 e2e 31/31（详情页首元素=复制全部、三页预览皆无、功能按钮在位、四主题无残留、功能区预览保留）、v2.1.6 专项 14/14、v2.1.4 专项 26/26、v2.1.1 回归 48/48、机检 44 项

---

## v2.1.7 — 2026-10-20

### 新建卡片页顶部预览也删除（v2.1.6 延续）

> 用户原话：「添加卡片的顶部预览也删除」。

- **新建「添加卡片」页顶部预览整体移除**：v2.1.6 删了编辑态后用户进一步要求新建态也删净。现添加/编辑卡片均无预览块，首屏从类型网格开始；卡片完整效果由详情页 hero 承担（用户未要求删详情页封面卡）
- 同步清理：`renderForm` 的 previewHTML 分支、input handler 的预览刷新死代码（.form-preview-wrap 已不存在）、`.form-preview-wrap`/`.preview-label` CSS
- 影响面评估：预览刷新仅服务于表单页；删除后输入事件仍实时同步草稿（必填依赖）与提醒副标题（v2.1.4 方案B 保留）
- 验证：v2.1.6 专项 e2e 14/14（新建态无预览断言已反转）、v2.1.4 专项 26/26、v2.1.1 回归 48/48、机检 44 项

---

## v2.1.6 — 2026-10-20

### 编辑页删顶部预览 + 自定义字段专项修复（完整链路检查）

> 用户原话：「1 卡片详情页的顶部卡片预览删掉吧」「2 针对新增字段的bug较多，比如新增字段的必填校验未生效，已存在的卡片编辑时新增字段，无法填写内容并显示，针对自定义字段的功能完整检查并修复问题」。

- **编辑卡片页删除顶部预览块**：编辑态字段与信息在上，预览卡与表单内容重复且首屏遮挡；新建「添加卡片」页保留（选择类型时预览实时变化仍有用）。用户可在详情页看到完整卡片效果
- **修复自定义字段必填校验失效（三处断链全补）**：
  1. `normalizeXFields` 清洗只留 k/l/icon——二次编辑读取时 `ph`（填写提示）与 `req`（必填属性）被悄悄丢弃，是必填失效的表象根因之一；现透传两者
  2. `saveFieldEdit` 的 formCard 分支 push 定义时漏掉 `req`——字段编辑页勾了「必填」不入库；现随定义持久化
  3. `saveForm` 的必填校验只遍历模板字段（注释明言「附加字段没有必填概念」）；现补卡片级附加字段校验，留空保存被拦截并提示「请填写××」
- **修复「添加字段后无法输入」的体验问题**：添加完成回表单后**自动聚焦新输入框 + scrollIntoView 滚入可视区 + focus/click 组合唤起键盘**（WebView 手法与 OCR 回填一致）；此前新输入框常落在键盘外/屏外，移动端只能手动找
- **加固**：`renderView('edit')` 从字段编辑页/新建类型返回时，detailId 若与正在编辑的卡不一致曾被踢回首页或串卡；现 editingId 兜底找回
- 全链路走查复核（无问题确认项）：自定义类型「加到整个类型」模板字段的 req/ph 清洗（normalizeFieldDef）本就保留；删除字段（formDelField）定义+值+落库口径正确；详情展示/复制全部/搜索/导出 PDF 对 xfields 覆盖完整
- 验证：v2.1.6 专项 e2e 14/14（含必填拦截/聚焦/持久化/回填/二次编辑再拦截/非必填不误伤）、v2.1.1 回归 48/48、v2.1.4 专项回归 26/26

---

## v2.1.5 — 2026-10-19

### 字段排序抓手视觉协调化（行内点阵）

> 用户原话：「这个拖拽的体验还行，但是这个拖拽的图标也太不协调了，和整体比较，格格不入，优化一下」。

- **去掉通高灰底板**：v2.1.4 的抓手是贴在行左缘的 36px 通高浅灰实心块 + 竖分割线，在圆角白行里像一块「补丁」，与整体风格割裂。新版改为**行内点阵**：常态背景全透明，只剩一排淡雅六点（--text-3），与行浑然一体
- **按住才点亮**：新增 `:active` 态——手指按住的瞬间抓手点亮（--primary-soft 淡靛紫底 + --primary 靛蓝点，圆角 8px），与行内 mi-ico 图标块完全同色系；桌面端 hover 时点色提档（--text-2），松手即隐、拖拽中持续点亮。热区尺寸 36×30px 不变，命中率不受影响
- 五段式拖拽交互零改动（按住-浮起-跟手-让位-落位），v2.1.4 全部 26 项拖拽断言原样通过（验收规范同步更新为 36×30 透明底）

---

## v2.1.4 — 2026-10-19

### 字段排序原生级拖拽 + 到期提醒开关改版

> 用户原话：「1 新增类型页面的字段自定义拖动，太丑了，而且拖动很生硬，一点不丝滑」「2 卡片详情页的提醒，不要这么傻，到期提醒我，能不能学学其他app，比如直接到期提醒，也比到期提醒我好呀，而且字和按钮挤在一起」。

- **字段排序「五段式」拖拽重做**：旧实现是指针每越过一行边界就整页重渲 + 重绘后补间，快速拖动时一帧一跳。新交互对标 iOS/Android 原生列表：**按住→浮起**（大阴影+放大+微倾，像被拿起）→**跟手**（整行 transform 随手指平移，DOM 完全不重锻）→**让位**（其余行按新顺序独立计算目标槽位平滑滑过去）→**落位**（松手动画归位、落库、重排）。全程 60fps、无重绘闪烁
- **抓手区独立成块**：36px 通高浅灰抓手（六点矩阵 + 竖分割线），一眼可拖；序号不再是小数字，融进行副标题「字段 N · 属性」
- **到期提醒开关改版**：文案「到期前提醒我」→**「到期提醒」**（与系统通知名「卡片到期提醒」对齐，去掉口语「我」的傻气）；副标题从空话改为**真实信息**——有有效期时显示下次提醒日（「11-18 提醒 · 提前 30 天」）、窗口内显示「正在提醒」、过期显示「已过期 N 天」、没填时提示「填写有效期后生效」；输入有效期即实时刷新；行高放到 56px、文字与开关间距 12px，不再挤
- 修复 v2.1.3 遗留的拖拽边界问题：拖到目标行中心恰好落在槽位中心时，旧版严格小于判定会插到前一行（差一格），改为 >= 判定
- 验证：单测三套件 217 项全过；v2.1.1 e2e 48/48 回归（拖拽场景断言时序适配新交互）；v2.1.4 专项 e2e 26/26（含「拖拽中 DOM 不重锻」「输入有效期副标题实时变」关键断言）；四主题（浅色/暗色/暖纸/午夜）拖拽浮起态逐一看过

---

## v2.1.3 — 2026-10-19

### 四条用户反馈修复（分享失效/文案精简/预览白底/拖拽体验）

> 用户原话：「1 卡片的到期提醒开关，文字描述过多，直接说明这个是提醒的开关吧」「2 新增卡片页面，新增的卡片类型顶部白色」「3 新增卡片类型页面，字段排序三个号太小，而且排序拖动有点生硬」「4 分享下载功能失效了」。

- **修复：APK 内点「分享下载」无任何反应**。根因：原生 `SharePlugin` 旧版只有 `shareFile`（分享文件）没有 `share`（分享文字），而前端 `Share.share(...)` 遇到方法不存在直接同步 TypeError，`.catch` 挂不上去、连回退都不执行。修复：① 原生侧补 `share()` 方法（`ACTION_SEND` text/plain + 系统分享面板）；② 前端 `shareApp()` 加 `typeof Share.share === 'function'` 防御 + try/catch，任何环境失效都回退「复制下载链接 + toast」双路保险
- **到期提醒开关文案精简**：标题「卡片到期前提醒我」+ 两行长副标题 → 只留「到期前提醒我」一行，改用 v2.1.2 建立的 `.fe-sw-row` 紧凑开关行；长说明（提前天数/节奏）留在设置页
- **修复：新增自定义类型预览卡白底**。自定义类型 kind key 是随机生成的，CSS 里没有匹配的封面渐变 → 预览卡/详情页一片白底白字。修复：`cardVisualHTML` 输出 `custom-kind` 类，CSS 统一深蓝灰渐变（`#475569→#64748b`），预览、详情、输入实时刷新三态同步生效
- **字段排序手柄与拖动体验**：手柄由 15px 字符「⋮⋮」（letter-spacing -2px 挤成一坨）改为 **24×30px 六点矩阵**（CSS radial-gradient，各平台渲染一致、命中区域更大）；`kfDragMove` 增加 **FLIP 过渡动画**（重绘前记录行位置 → 重绘后先倒放到旧位再滑到新位），被拖行浮起（阴影 + scale 1.02、不再 0.55 暗淡），松手后动画回弹收尾
- 验证：单测三套件 217 项全过（数据层不受影响）；e2e 48/48 旧场景回归 + 新增 33/33 四条反馈专项（D4b 精确复刻 APK 环境验证回退路径）；分享修复在浏览器/APK 两条路径均实测

---

## v2.1.2 — 2026-10-19

### 字段配置页视觉重构（「太丑了」反馈的针对性优化）

> 用户原话：「这个字段配置页面也太丑了」。原结构直接套用了设置页的菜单卡片：图标行占了近 90px 的大卡、「字段信息」三段白卡堆叠、输入框嵌在卡片里横排（72px 标签挤压中文 placeholder）、四个开关行高松垮。这是「填表单」场景却长着「浏览设置」的样子。

- **扁平表单化重构**：图标/名称/提示合并为**一张卡片**（`.fe-card`），行间用 1px 分割线分隔；输入改为「标签在上」的现代表单形态（横向 72px 标签是中文长 placeholder 的灾难）；图标行压缩为一行（40px emoji 方块 + 一句说明 + chevron），选过的图标直接显示在方块里
- **属性区收紧**：四个开关行（必填/默认隐藏/多行/卡号分组）行高 60px → 52px，副标题字号 12 → 11，「点眼睛查看」之类废话删除；分割线统一为全宽（禁用 menu-item 自带的 58px 缩进线，与新卡片语言一致）
- 主题适配：icon 方块底色用 `--surface-2`（中性自适应），不走写死的紫色；**四种主题（浅色/暗色/暖纸/午夜）逐一看过**
- 验证：单测三套件 217 项全过（数据层不受影响）；e2e 48/48（图标断言同步改为 `.fe-icon-box`）；新增三态截图（空态/填写态/编辑回填态）+ 三主题截图

---

## v2.1.1 — 2026-10-19

### 字段排序/编辑交互重构 + 提醒下沉到卡片（反馈落实版）

> 用户原话诉求：「新建类型页面 ■ 字段列表支持拖动排序，不要通过弹框来设置」「■ 添加字段页面，应该支持今天属性设置，而不是新建之后再弹框设置，包括字段编辑页面，也是这样」「自定义类型管理页面 ■ 是否进行提醒，应当放在具体某个卡片上，而不是某个类型」「自定义类型管理只需要管理自定义类型就可以」「卡片编辑页面 ■ 新增自定义字段保存后，无法删除」「标签的位置有点奇怪，请优化一下，感觉是不是放在复制次数的前面好一点」。

- **字段列表拖动排序**：自定义类型编辑页每个字段行左侧新增「⋮⋮」拖拽手柄（pointer events，鼠标/触屏通用，跨元素即时交换），拖放即换序并立即落库；row 同行组作为整体拖动。原「上移/下移」弹框操作整体移除
- **字段添加/编辑独立成页**：替代原「弹框填名称」链，新页面一次填好字段名称、填写提示、图标（74 候选网格）与四个属性（必填/默认隐藏/多行/卡号分组）；类型模板、加到整个类型、仅当前卡片三种范围共用该页；编辑已有字段同页回填；非新增的模板字段页内可直接删除。返回表单时经 formResume 保留填了一半的草稿
- **到期提醒下沉到卡片**：`card.remind`（undefined/true=提醒，false=不提醒）；添加/编辑卡片页新增「卡片到期前提醒我」开关（仅当类型配了日期字段时出现），拨到关写 remind:false、拨回开删键（与老数据「无字段即提醒」同口径）；`getExpiringCards` 过滤 remind===false；导入清洗只放行布尔 remind；native ReminderReceiver 只消费 JS 预写的 pending 队列，原生侧零改动
- **自定义类型管理页只管自定义类型**：内置 12 类型区块、「有效期」入口、"隐藏"痕迹整体移除，页内只剩自定义类型列表（图标/名称/字段数/日期来源）+ 空态 + 一句说明「这里只管自定义类型」
- **修复：卡片编辑页新增字段保存后无法删除**。根因两层：① 界面上删除钮只改草稿，删完直接返回而不点「保存修改」，再进编辑字段还在（定义为 display:none 死代码）→ 改为编辑态即时落库 + save()，用户点删除就应生效；② `sanitizeImportedCard` 放行非布尔 remind 脏值（已在本次改为只认布尔）
- **修复：编辑已有自定义类型后保存报错卡住**。`saveKindDraft` 清理已删字段旧值时 `new Set(...).filter` 抛 TypeError（Set 无 filter 方法）→ 改 `Array.from(new Set(...))`；已补单测 F 组防线
- **详情页标签位置**：标签区块从复制次数之后移到其之前（hero → 字段 → PDF → 标签 → 复制次数/时间），信息排布更顺
- 验证：v2.1.1 数据层单测 18/18（含 remind 保存语义四方向、导入布尔清洗、Set.filter 回归）；既有回归 51+148 全过；Playwright e2e 48/48 + 11 张视觉截图（拖拽换序即时落库/字段编辑页属性一次到位/删除后不保存也生效/卡片级开关三态/标签位于复制次数前/管理页只剩自定义类型）

---

## v2.1.0 — 2026-10-19

### ➕ 新增能力全部内联到「添加/编辑卡片」页 + 取消类型隐藏（交互重构版）

> 用户原话诉求：「字段的新增，标签的新增，卡片类型的新增，入口应该在新增页面，编辑页面，这才符合用户操作习惯」「新增页面的选择卡片类型，应该有个加号，允许新增，新增之后允许删除」「下方的字段，应该也允许新增字段，新增字段支持配置字段图标，弹框选择图标，弹框中图标不要一行一个」「所有类型不支持隐藏」「设置里面的类型与字段管理，改为自定义类型管理，允许新增删除自定义类型，若删除了，则这个类型所有的卡片数据都删除」。另调研过其他 App（Notion/滴答清单/支付宝卡包）的同类交互后确认诉求方向正确：建类型/建字段这类「录入过程中才发现缺什么」的操作，放在录入现场完成才是主流做法。

- **入口迁移（三类新增能力）**：① 新建页类型网格尾部新增「＋ 新类型」瓦片（虚线框），点开即建（名称 → 图标网格 → 字段列表），建完自动选中并回填写到一半的草稿；类型瓦片右上角新增红色删除角标（仅新建态出现——编辑态锁定证件类型是 v1.9.9 起的安全约束，删除会把在编卡片变成无类型孤儿），删除走确认面板并明示该类型卡片数。② 字段区末尾新增「＋ 添加字段」行：自定义类型弹「加到整个类型还是仅这张卡片」（前者入 customKinds 模板、后者入 card.xfields），内置类型仅支持本卡；名称 → 图标网格（6 列铺开、当前值预选高亮、可取消）→ 完成。③ 添加/编辑页新增标签区，标签面板（勾选已有 / 新建 / 清除）可直接唤出且支持连续多选（reopen 参数）
- **字段图标（field icon）**：`normalizeFieldDef` 新增 icon 字段（emoji，截断 8 字符）；`ICON_CHOICES` 35 → 74 个；图标选择从「弹框里一行一个的列表」改为 6 列网格（`.icon-grid`），当前图标预选并 scrollIntoView，取消返回 null 不污染原值；类型管理页「编辑类型字段」也可随时设置/更改图标
- **卡片附加字段 xfields（新增）**：`card.xfields: [{ k, l, icon }]`，值存 `card[k]`；键名强制 `xf_` 前缀（内置字段与模板字段的语义绝不能被卡片级字段撞名改写）；`MAX_XFIELDS_PER_CARD=12`；`genXFieldKey` 避开模板字段与已有 xfields 取最小可用序号；全链路贯通：buildCardText 追加行、displayTitle/displaySub 兜底（模板优先保证存量观感不变）、首页搜索含 xf 值与名、详情页渲染行、导入白名单放行并清理「无定义的 xf_ 野值」
- **删除自定义类型级联删卡**：确认面板明示「该类型下 N 张卡片将一并删除，不可撤销」，执行时 `state.cards.filter` 后落库；从表单页发起删除时安全返回添加页（formResume 机制：不丢填了一半的草稿）
- **取消隐藏能力**：v2.0 的 `hidden` 配置在 `loadSettings`/`loadSettingsDecrypted` 加载时由 `stripKindHidden` 清理（删 hidden 键、清空条目整体删除、非对象条目删除）——v2.0 隐藏过的类型升级后自动回来；`allKinds()` 恢复 `[...KINDS, ...customKindView]` 全集，内置 12 类恒可见，新建页/筛选栏选项集合回到 v1.x 基线
- **设置页改名**：「卡片类型（类型与字段管理）」→「自定义类型管理」，页内只剩自定义类型的增删与字段编辑说明（内置类型区块整体移除，隐藏按钮随能力一起退场）
- **回归发现并修复 v2.0 缺陷**：备份导出自 v2.0 起把 `customKinds` 放在**顶层**，而导入「替换全部」路径只恢复 `settings.kindConfig`、随后 `Object.assign({}, DEFAULT_SETTINGS, parsed.settings, …)` 把 customKinds 覆盖为空——换机「替换全部」后自定义类型全部丢失（合并路径不受影响）。修复：替换路径恢复顶层 customKinds（同样过 `normalizeKindDef` 清洗、上限截断）
- 验证：v2.1 数据层单元测试 51/51；v1.x/v2.0 既有行为全量回归 148/148（含导入双路径、导出结构、显示链路、排序搜索、清洗规则、标签、到期解析、复制计数）；Playwright e2e 27/27 + 13 张视觉截图逐张人工验收（图标网格 6 列/当前值预选、字段带图标与删除钮、新建类型瓦片与删除角标、级联删除确认文案、自定义类型管理页无隐藏 UI、hidden 迁移后 12 类型不减）；备份版本维持 v3（xfields 为卡片内增量字段，旧版 App 读取时忽略未知键）

---

## v2.0.0 — 2026-10-18

### 🧩 平台化：自定义卡片类型 + 自定义字段 + 标签（A1/A2/A3，A4 经用户确认不做）

> 大版本跳跃的原因：从「12 种内置卡片」变成「类型由用户定义」的平台。用户对范围的确认原话：「A4需求不做，其他开始吧」「自定义类型/字段定义存进 settings」「管理入口放在设置页新增一行」「内置类型推荐就行（只读 + 可隐藏）」。

- **A1 自定义卡片类型**：设置页新增「卡片类型」入口（两级管理页）。可新建类型（`xk_` 前缀 key 强制，绝不与内置重名；上限 20 个）：名称、图标（35 个 emoji 选择器）、字段列表（字段 key/标签/占位、必填、掩码、多行、卡号分组、拖拽排序，单类型上限 24 字段）。内置 12 类型字段结构**只读**（字段是卡片数据的物理存储键，删改会让已录入数据失去访问入口——数据还在但读不出来，比功能缺失更危险），但**可隐藏**：隐藏后从新建页与筛选下拉消失，存量卡片照常渲染，随时恢复
- **A2 有效期映射**：`getExpiryDate` 不再写死 `validThru`，字段名由 `expiryFieldOf(kind)` 决定（kindConfig 覆盖 → 自定义类型自带声明 → 默认 validThru）。自定义类型指定任意字段为「有效期来源」后，其卡片自动进入到期提醒与每日通知
- **A3 标签与分组**：标签直接存在卡片对象上（`card.tags: string[]`，单卡 ≤8 枚、单枚 ≤12 字），**刻意不维护独立标签总表**（总表与卡片分离就需要双向同步，删卡后极易残留孤儿记录；候选项与计数从卡片实时算出）。详情页标签区块增删（面板勾选已有标签带「N 张卡片在用」计数、新建、清除全部）；首页顶部出现横向滚动标签筛选条（`tag-bar`），与类型筛选**叠加取交集**，两个维度互不覆盖；标签参与搜索；删除最后一张带某标签的卡后该标签自动消失（无孤儿）
- **升级零感知（硬约束，逐字验收）**：没用过自定义类型/标签的老用户升级后观感与 v1.9.17 完全一致——标签条仅当存在至少一个标签时才渲染；新建页类型网格仍是 12 格；筛选下拉仍是 13 项；设置页只多一个分组
- **持久化加固**：类型定义存进 settings 后，设置改为 **Preferences + localStorage 双写**（`cardwallet_settings_v1`）——进程被系统清理时 localStorage 可能未落盘，没有双写会让自定义卡片重启后渲染成空壳
- **备份升 v3**：导出携带 `customKinds` + `kindConfig`；导入时先合并类型定义再清洗卡片（顺序错了自定义卡片会被误判非法剔除），同名类型不覆盖本地修改、总数封顶截断；标签是导入白名单里唯一的数组字段，逐项核验（非字符串剔除、截 12 字、≤8 枚），非数组形态整体丢弃
- **结构防御而非修复**：脏类型定义（非法 key / 原型污染键 / 无字段 / fields 非数组）整体丢弃——半修复的字段结构比没有更危险
- **渲染管线配套**：首页渲染签名加入 `typeVersion()` 与 `tagFilter`，改类型/改标签立即反映；自定义卡片的标题/副标题/主字段按用户定义字段顺序取第一个有值非隐私字段（不再显示「暂无主字段」）
- 验证：单元测试 89/89（直接从 app.js 抽取真实源码片段执行，非复刻）；类型平台专项 53/53；标签专项 43/43；全量回归 580/580。过程中捕获并修复 6 个真实 bug（合并上限腰斩、新建类型有效期面板读草稿、自定义主字段解析、tags 非数组放行、删卡后孤儿标签残留、启动写回竞态导致的测试失真）

---

## v1.9.17 — 2026-10-18

### 🔔 通知可靠性修复 + 提醒节奏按用户确认重排（5 项确认选择 + 1 个 P0）

> 用户对通知方案 5 个选择项的确认：① 过期后第 3 天再提醒一次（需要）② 临近 7 天周期去重（可以）③ 点击直达卡片详情 ④ 提醒时间 08/09/10 可选 ⑤ 锁屏 PRIVATE（可以）。实现时顺带坐实并修复了一个 P0 缺陷。

- **P0：每日提醒闹钟从未真正注册（v1.9.3 起累积）**：`ReminderReceiver.scheduleNext` 调用 `AlarmManager.setExactAndAllowWhileIdle`，但 targetSdk 35 且 manifest 未声明 `SCHEDULE_EXACT_ALARM`——Android 12+ 上该调用直接抛 `SecurityException`，被外层 `catch (Exception)` 吞掉，闹钟实际从未排上，「退后台后到期提醒」从 v1.9.3 第一天起就是坏的，而注释还写着「无需精确闹钟权限」（恰恰相反）。修复：① manifest 声明 `SCHEDULE_EXACT_ALARM`（安装即授予的普通权限）；② 精确调用单独 try，用户若在系统设置撤销精确闹钟权限，降级 `setAndAllowWhileIdle`（无需权限、Doze 可唤醒，代价仅分钟级延迟，对每日提醒无感知）
- **过期卡片每天重发通知**：旧逻辑 `key = cardId_今天` 按天去重，过期卡片每天都是新 key——每天 09:00 闹钟一条 + 开 App 立即一条，约两周后仍天天响。按用户确认重排为：到期前 7 天周期节点（remindDays=30 → 30/23/16/9/2 天各一条）；到期前 1 天内排「到期当天」一条（当天开 App 立即发，没开由系统闹钟按时发，两端经统一 key `cardId_发送日` + `KEY_SENT` 双向去重）；已过期仅第 3 天再提醒一次，其余天数不再打扰（卡片在「我的 → 到期提醒」页常驻可查）
- **通知点击直达卡片详情**：通知构造 `contentIntent`（`PendingIntent.getActivity` 带 `cardId` extra）→ MainActivity singleTask 的 `onNewIntent` 直接调 JS `go('detail')`（热启动）；冷启动写 CapacitorStorage、JS init 就绪后读 prefs 跳转并清除。新增 `window.__cwOnNotificationClick` 桥
- **提醒时间 08/09/10 可选**：新增设置项 `reminderHour`（默认 9，设置页「每日提醒时间」下拉）；`registerDailyReminder` 按所选值注册并把小时数写 CapacitorStorage，`BootReceiver` 开机恢复闹钟时读取（缺省 09:00）
- **锁屏可见性 PRIVATE**：通知渠道 `setLockscreenVisibility(VISIBILITY_PRIVATE)` + 通知 builder `setVisibility(PRIVATE)` + `setPublicVersion`（锁屏只显示「点击查看详情」，不泄露卡片名称/类型），JS `ensureNotificationChannel` 的 visibility 参数由 PUBLIC(1) 改为 PRIVATE(-1)
- 验证：native 侧逐项代码审查（权限/降级/两个发送路径的 PRIVATE 与 contentIntent）；JS 逻辑用等价单元测试覆盖 reminderNodes 全部分支（30/23/16/9/2 节点、明天到期兜底、-3 天、-1/-2/-4 均不排）；既有全量回归套件复跑无破坏；发布前未就此专项另跑 Playwright 端到端（通知为原生系统行为，WebView 探针无法触达），建议装机后按更新日志手动核验一次

---

## v1.9.16 — 2026-10-18

### ⚡ 首页刷新体感优化（1 条反馈）

- **首页「总是转圈刷新」体感修复**：用户反馈「首页列表的刷新操作很影响体验，为什么总是有转圈刷新，数据应该不多呀，为什么这么明显的刷新反应，能优化吗」。根因：除冷启动外，几乎所有 `renderHome()` 调用（切 tab 返回、进详情返回、筛选、排序、逐字搜索）都全量 `innerHTML` 重建列表，并重放 `.ucard-list .ucard:nth-child(N)` 的 `cardEnter` 交错入场动画（6 卡约 500ms 级联滑入）——数据少时卡片大、动效长，体感就是「整个页面刷新了一遍」；同时内容区整页替换会丢滚动位置（滚到一半返回直接跳回顶部）。修复分四层：
  1. **渲染签名短路 + 首页 DOM 缓存挂回**：签名 = 筛选/排序/关键词 + 每卡 `id:updatedAt:copyCount`（编辑/新增/同步必写 `updatedAt`，签名覆盖一切可见内容变更；`recentUsedAt` 仅影响同次数排序的 tie-break、不参与展示，不计入签名，保证进详情的 `markUsed` 不会导致返回时整表重建）。签名相同说明用户看到的列表一模一样——首页 DOM 整体缓存在 `_homeWrapNode` 中，切 tab / 进详情返回时 `replaceChildren` 原样挂回：零重建、零动画；挂回时顺手复位残留临时态（滑开的卡片、展开的筛选下拉）
  2. **入场 stagger 一次性**：v1.9.14 的 `.settled` 机制从「播完再加」改为「只在冷启动首屏播放，非首屏重建直接加」——筛选/排序/搜索后的数据真变化仍会重建列表，但零动画，不再整表从头滑入
  3. **滚动位置记忆**：`go()` 导航漏斗统一记录——离开首页前记 `elContent.scrollTop`，返回时（重建路径与挂回路径均覆盖）恢复，滚到一半切走再回来停原位
  4. **搜索输入防抖 80ms**：逐字 `input` 不再立即重建，快速连打合并为一次渲染；防抖回调带 `state.view === 'home'` 守卫，防止防抖窗口内切到其他页后把首页内容画回来（窜页）
- **init 链瘦身**：`loadAppVersion`/`getDeviceId`/`checkReminders`/每小时检查计时器后移到 `renderView` 之后——这些步骤要过原生桥或解密、但不参与首屏渲染，避免拖长首页加载态窗口（转圈时间）；隐私同意、Preferences 恢复、加密检查、卡片/设置加载仍在阻塞段，启动语义不变
- **顺带修复（v1.9.12~v1.9.15 缺陷）**：搜索态下每敲一个字，`renderHome` 就把顶栏返回/关闭键收走（`elBack.hidden = true`），用户输入后找不到关闭搜索的入口，只能切 tab 脱身。`applyHomeChrome` 新增 search-mode 分支：搜索态下返回键保持显示并维持「点击关闭搜索」语义（v1.9.16 起 renderHome 尾部顶栏恢复逻辑抽为该函数，短路路径与全量路径共用）
- 验证：专项 v1916 29/29（探针实测：切 tab/详情返回 anims=0、DOM 挂回同节点、滚动 300→300；筛选/排序 anims=0；连打 2 字 1 次重建；删除/编辑/新增后列表即时更新无陈旧）；全量回归 354/354

---

## v1.9.15 — 2026-10-19

### 📤 PDF 分享 + 权限只申请一次 + 类型排序 + 后台保障简化（5 条反馈）

- **PDF 导出支持分享到其他 App**：用户导出 PDF 后往往不会去系统目录翻找文件。导出成功面板新增「📤 分享到其他应用」按钮：安卓端新增自研 `SharePlugin`（ACTION_SEND + MediaStore content URI + 临时读权限 + 系统分享面板），一键分享到微信/QQ/邮件/打印/云盘；浏览器/其他 WebView 环境探测 Web Share API Level 2（文件分享）后提供同一入口，不支持时提示手动到 Download 目录查找。新增 `shareExportedFile()` 统一两条路径，用户主动取消分享面板时静默不报错
- **通知权限只申请一次**：根因是每次打开通知开关都重新走 `requestPermissions`——安卓 13+ 对「已拒绝过」的权限再次请求时系统直接返回拒绝且不再弹窗（`shouldShowRequestPermissionRationale` 语义），用户体感就是「反复申请、还开不了」。修复分两层：原生 `LocalNotificationsPlugin` 改为 Capacitor `@Permission`/`@PermissionCallback` 声明式模式，用户操作后（而非请求发射后）才 resolve；JS 侧新增 `notificationPermissionAsked` 设置项——已授权直接开（不申请），申请过被拒则不再重复弹窗、仅 revert 开关并引导去系统设置，后续开/关只影响 App 内通知逻辑与每日闹钟注册
- **类型下拉优先级排序**：`KINDS` 重排为借记卡 → 信用卡 → 地址 → 账号 → 身份证 → 联系人 → 会员卡 → 交通卡 → 驾驶证 → 护照 → 车辆 → 其他。排序依据：支付类卡片是卡包 App 最高频用途；地址/账号/身份证为用户点名的常用信息类；联系人同属查找高频；会员卡/交通卡频率低于银行卡；驾驶证/护照/车辆为低频证件垫后；「其他」固定兜底。该顺序同时作用于新建页类型网格与首页筛选下拉
- **后台提醒保障化繁为简**：原「后台提醒保障卡片」带「跳转省电设置 / 加锁引导」两个跳转按钮与多级引导弹层，用户反馈"没必要"。改为「让提醒准时送达」纯提示块：每天 09:00 自动检查推送（无需打开 App），担心收不到时照做两步——① 系统设置 → 电池改为「无限制/允许后台运行」；② 最近任务里下拉应用卡片上锁。删除三个引导函数（`openBatteryDoneGuide`/`openBatteryManualGuide`/`openLockGuide`）、两个 act 处理器与全部 `.battery-card` 样式
- 验证：专项 v1915；全量回归

---

## v1.9.14 — 2026-10-18

### 🧘 复制后列表抖动修复 + OCR 配置页输入框精致化（2 条反馈）

- **复制后整表抖动**：根因是 `useCopy` / `useCopyAll` 均调用 `renderHome()` 整表重建——`elContent.innerHTML` 替换导致全部 `.ucard` DOM 节点重建，`.ucard-list .ucard:nth-child(N)` 的 `cardEnter` 交错入场动画（delay .04s~.50s）全部重放，且滚动位置弹回，体感就是「整个列表抖动刷新」。修复：新增 `refreshCardAfterCopy(id)` 局部刷新——只更新该卡的「已复制 N 次」角标，并按当前排序用 `insertBefore` 挪位（remove + insert 同帧完成无闪烁），DOM 节点复用、动画不重放、滚动位置保持；同时从 renderHome 提取 `homeVisibleCards()` 共享「筛选 → 搜索 → 排序」口径，保证局部刷新与整表渲染顺序一致。非首页视图或卡片被筛选/搜索隐藏时自动退回整表渲染
- **OCR 配置页输入框重做**：原页面复用全局 `.field`（白底 1px 细边框、标签与输入框并列挤在一行、无聚焦反馈），观感粗糙。新版 `.ocr-field`：图标 + 顶部小标签 + 等宽字体输入 + 右侧「显示/隐藏」切换的独立输入行；聚焦时整行边框变主色并带 3px 柔光环（`focus-within`）；密钥默认 `type="password"` 掩码防窥视，点击「显示」临时明文核对；`.ocr-status` 状态块补上页面版样式（默认灰底、已配置绿底）；步骤序号圆点由实色主底改为 `--primary-soft` 柔色。全局 `.field`（新建/编辑表单页在用）不动
- 验证：专项 v1914；全量回归

---

## v1.9.13 — 2026-10-18

### 🚀 启动空态闪现修复 + 工具页瘦身 + 滚动缝隙（5 条反馈）

- **启动闪现空态**：init 步骤 0 的 `go('home')` 在数据就绪前渲染空列表，每次启动都先看到「还没有信息」空白页——新增 `state.ready` 门闩，未就绪时渲染「加载中」（`.list-loading` 旋转指示），init 链完成后置 `ready` 并 `renderView(state.view)` 刷新出真实列表；启动链整体 try 兜底，任何一步失败也亮出当前已有内容，不停在加载态
- **工具页移除 PDF 入口**：`renderTools` 删除「证件照导出 A4 PDF」菜单项、试用剩余次数显示、PDF 说明块与 `pdfTool` act 处理器；详情页「导出 A4 PDF」按钮、设置页水印说明、`TRIAL_LIMITS.pdf` 试用数据均保留不动（用户要求「其余地方不要动」）
- **全局移除 QQ 联系方式**：隐私政策/用户协议（app.js）、06-在线法律文档 privacy-policy/user-agreement、发布仓法律文档包.zip、CHANGELOG 历史条目中的 QQ 号码全部删除；反馈邮箱保持不变
- **滚动缝隙修复**：topbar 底沿（56px）与 dd-row 吸附位（72px）之间的 16px 间距带透明，滚动时卡片从缝里露出且可误点（elementFromPoint 命中 `.uc-front`）——新增 `.dd-row::before` 上延 16px、同底色盖住缝隙；吸顶零位移保持不变（滚动前后 dd-row 均 72px）
- **卡片详情箭头移除**：`ur-detail` 按钮、CSS 规则、`useDetail` act 处理器整体删除；点卡片主体任意位置仍进详情（v1.9.12 合并交互不变）
- 验证：专项 v1913 18/18；全量回归 264/264（v170 71 + v180 37 + v190 26 + v192 15 + v193 8 + v194 20 + v195 9 + v196 28 + v1912 19 + v1913 18 + back 13）

---

## v1.9.12 — 2026-10-18

### 🗂️ 浏览/取用双模式合并为统一信息卡（反馈）

- 用户反馈「分成浏览和取用之后，浏览页的作用弱化了」——双模式合并为单一列表：`renderHome` 单分支渲染统一信息卡 `.ucard`，首页顶部「浏览 | ⚡取用」切换栏、大卡片样式（`.card-item`）、样式切换按钮整体移除
- 卡片交互对齐需求 5 条：点卡片主体进详情页；第二行保留「复制 / 全部」双按钮；左滑展开「编辑 / 删除」双按钮（`.uc-actions-back` 140px）；复制次数功能保留并新增「复制次数」排序、设为默认；排序按钮从顶栏移到筛选行右侧
- 排序口径：copyCount 降序 → recentUsedAt 降序 → updatedAt 降序；`loadSettings` 迁移旧档 `updated/custom → copyCount`，SORT_OPTIONS 删除「自定义」
- 副标题扩展到全类型：银行卡「持卡人 · 有效期」、身份证「性别 · 民族」、地址/联系人/账号/车辆走 `displaySub`（电话/关系/账号/品牌），合并不丢信息
- 清理：删除拖动排序系统（pointer 事件链 + customOrder 保存）、`setHomeMode`/`finishHomeRender`、双模式滚动记忆；`.dd-row` 吸附位 top 归零 = 自然位 72px，滚动零位移
- 验证：专项 v1912 19/19；全量回归 246/246（v170 71 + v180 37 + v190 26 + v192 15 + v193 8 + v194 20 + v195 9 + v196 28 + v1912 19 + back 13）

---

## v1.9.11 — 2026-10-17

### ✨ 筛选行滚动零位移（反馈）

- 修复 v1.9.10 遗留：浏览态「类型筛选 + 样式切换」行滚动时被推上去、顶到「浏览 / 取用」切换栏——`.dd-row` 吸附位由 121px（切换栏底沿）下移至 135px，与其自然位置完全重合，静止与吸附状态零位移、全程不动（`top: 49px → 63px`）
- `.home-seg::after` 伪元素向下延伸 14px 盖住切换栏与筛选行之间的间距带：卡片不会从缝里穿过，原有 14px 间距视觉保留；伪元素均不覆盖切换栏盒自身，圆角外观不变
- 验证：专项 v1100 9/9（新增 B8 实测零位移：滚动前后 seg 72.0→72.0、dd-row 135.0→135.0，位移 ≤1px）；全量回归 304/304

---

## v1.9.10 — 2026-10-17

### ✨ 吸顶缝隙修复 + 浏览态筛选行吸顶（反馈）

- 修复 v1.9.8/v1.9.9 遗留：滚动卡片时 topbar 与切换栏之间 16px 缝隙带仍有卡片穿过、在栏顶沿被硬切（用户看到的「线」）——`.home-seg::before` 伪元素向上延伸 16px 盖住缝隙带；滚动时 `seg-stuck` 类将栏圆角清零，卡片不会从圆角缺口露出
- 浏览态「类型筛选 + 样式切换」行（`.dd-row`）跟随吸顶：`position: sticky; top: 49px` 精确贴在切换栏吸附底沿，负 margin + padding 铺满宽度，不透明背景遮住滚过的卡片；吸附后下拉仍可正常点开
- `finishHomeRender` 同步 `seg-stuck` 类——修复切模式恢复滚动后类丢失（恢复位置与当前相同时浏览器不触发 scroll 事件）
- 验证：专项 v1100 8/8（缝隙带无穿越、吸附位置 gap=0、背景/z-index、下拉可点、切模式保持、use 态保持）；全量回归 303/303

---

## v1.9.9 — 2026-10-17

### ✨ 吸顶切换栏分割线移除（反馈）

- 现象：v1.9.8 吸顶后，滚动卡片时切换栏下方出现一条明显的分割线（吸顶阴影带）
- 修复：`.home-seg` 移除 `box-shadow` 并清理冗余背景声明——seg 背景即页面底色（var(--bg)），卡片从栏下滚过时在底缘干净裁切，完全无缝；吸顶位置、点击/横滑切换、双模式滚动记忆均不变

---

## v1.9.8 — 2026-10-17

### 📌 首页切换栏吸顶（反馈）

- 现象：浏览/取用列表滚动后，顶部「浏览 | ⚡取用」切换栏跟着滚走，要切换得先滑回顶部
- 修复：`.home-seg` 改 `position: sticky; top: 0` + 页面底色背景 + 负 margin 补偿内容区内边距，滚动时切换栏稳定停在顶部；横滑切换、双模式滚动记忆、切换动画均不受影响

### 🔋 后台提醒保障重设计（反馈）

- 修复「点此允许后台运行点了没反应」：v1.9.4 依赖 `ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`（多数 ROM 无此界面或启动空白页，且 Play 政策不推荐直接调用）；v1.9.8 起——跳转成功给确认引导 sheet，失败/插件缺失给分步手动引导，任何环境点击都有明确反馈
- 新增稳定兜底：原生插件 `openAppDetail()`（标准 `ACTION_APPLICATION_DETAILS_SETTINGS`，全 ROM 可用），从应用详情页进「电池」修改省电策略
- 卡片视觉重做：图标 + 标题 + 双操作按钮（⚙️ 跳转省电设置 / 🔒 应用加锁方法）+ 虚线分隔的双保险说明
- 新增「应用加锁方法」引导：最近任务界面下拉或长按「信息卡包」卡片 → 点锁定，防一键清理误杀；sheet 内附各品牌（小米/华为/OPPO/vivo/三星）操作差异

---

## v1.9.7 — 2026-10-17

### 📱 取用态手机号脱敏（反馈）

- 取用态手机号改为前 3 后 4 脱敏展示：`138 **** 8000`（长度不足 7 位的号码原样展示）
- 复制 toast 摘要同步脱敏：「✓ 已复制电话 138 **** 8000」；**剪贴板复制的仍是完整号码**，复制逻辑一行未动
- 卡号/身份证维持分组脱敏（前 4 后 4、中间逐组 `****`），账号等其余字段原样

### 🎛️ 按钮样式决策记录

- 取用态操作条按钮（「📋 复制<字段名> | ⧉ 复制全部」）经六轮 20+ 套样式方案对比评估（胶囊分段 / 描边 / 渐变 / 图标钮 / 全宽大钮 / 行即复制等），最终**维持 v1.9.6 现行设计不变**——信息区分层结构（v1.9.6）才是解决「看不清复制的什么」的根本，按钮形态让位于信息清晰度

---

## v1.9.6 — 2026-10-17

### 🗂️ 取用态卡片「上下分层」重构（反馈）

- 现象：取用行右侧「复制 + 全部」双段按钮与详情钮固定占约 208px，信息区被挤到 ~123px，标题被截成「孙通 · …」、脱敏串被截成「6222 •••• 8…」，用户看不清自己复制的是什么卡
- 重构：识别信息与操作分层——第一行图标 + 标题/类型签/复制次数角标 + 详情入口，第二行主字段分组脱敏拿满行宽零截断，第三行操作条「📋 复制<字段名> | ⧉ 复制全部」
- 按钮文案自带字段名（复制卡号 / 复制身份证号 / 复制手机号 / 复制账号），所见即所复制；点行主体仍等于复制主字段，与「复制」按钮同效
- 类名沿用 `ur-copy` / `ur-copy-all` / `ur-main`（测试锚点），仅布局移入分层结构

### 🔢 卡片展示复制次数（反馈）

- 取用态标题行新增「已复制 N 次」角标（copyCount > 0 时显示），与「按复制次数排序」的语义互相印证
- 详情页时间信息区同步展示「复制次数」，无复制记录时不占位

### ✨ 复制反馈与脱敏格式升级

- 复制成功 toast 带脱敏摘要（如「已复制卡号 6222 **** **** 8901」），复制后可就地核对；剪贴板内容不变，仍为完整值
- 取用态卡号展示改分组脱敏：≤4 位原样，5-8 位前 4 后 4，>8 位按 4 分组首尾原样、中间逐组 `****`（如 6222 **** **** 8901 / 3101 **** **** **** 34）

### 🏦 银行卡第二行

- 借记卡/信用卡展示「持卡人 · 有效期」，核对用卡信息不必再进详情；其余类型行结构不变

---

## v1.9.5 — 2026-10-17

### 🪄 修复快速连点底部「首页」按钮页面抖动（反馈）

- 现象：快速连续点击底部「首页」tab，首页内容反复重建 + 淡入动画不停重放，视觉上抖动
- 根因：tab 导航未判断「已在目标视图」，每次点击都 `go('home')` → renderHome 全量重建内容区并重放入场动画
- 修复：tab 处理器在 `state.view === v` 时短路（仅同步 tab 高亮）；从其他页进入、删除刷新等真实导航与数据刷新场景不受影响

### ↔️ 浏览/取用切换丝滑化（反馈）

- 横滑切换去掉 110ms 滑出空窗：松手过阈值即刻切换，新列表从拖动方向滑入（左滑进取用从右进、右滑回浏览从左进），seg 点击切换同样有滑入动效，两种入口观感一致
- 浏览/取用**各自记忆滚动位置**：切回另一模式时恢复到离开时的位置，长列表不用从头翻
- 未过阈值仍回弹；卡片左滑露出删除的手势判定不变，零冲突

---

## v1.9.4 — 2026-10-17

### 📊 取用态按「复制次数」排序（反馈）

- 排序驱动力从「最近使用时间」改为「复制次数」降序：常用的自动靠前；次数相同再看最近使用
- 复制次数（copyCount）随卡片备份/导入自动携带，换机不丢使用习惯；旧备份无该字段按 0 兜底
- 区分「复制」与「查看」：只有复制动作计数，进详情/浏览点卡只刷新最近使用时间

### 📄 A4 PDF 导出入口显性化（反馈）

- 新增入口：我的 → 工具 →「证件照导出 A4 PDF」（显示试用剩余次数/激活后无限），选卡即可导出
- 详情页导出按钮升级：块级显眼按钮 + 用途说明，且**去掉照片限制**（未带照片的卡片也显示，点击时按原逻辑提示）
- 身份证正反面上下排列 A4 版式、可选水印、保存到 Download 目录

### ↔️ 「浏览 | ⚡取用」支持横滑切换（反馈）

- 顶部 seg 栏跟手横滑：左滑进取用、右滑回浏览，松手位移过阈值即切换，未过阈值回弹
- 防冲突设计：仅响应起始于 seg 栏的手势；卡片左滑露出删除的操作完全不受影响（两套手势判定天然不交叉）

### 🔋 到期提醒补开机自启 + 白名单引导（反馈核实）

- 新增 BootReceiver：设备重启后每日 09:00 闹钟自动恢复注册（此前重启即失效，要等下次打开 App 才恢复）
- LocalNotifications 插件新增 openBatterySettings：提醒页「后台提醒保障」一键跳转电池优化白名单（REQUEST_IGNORE_BATTERY_OPTIMIZATIONS，ROM 不支持时回退应用详情页）
- 现有链路确认：AlarmManager.setExactAndAllowWhileIdle（Doze 可唤醒、无需精确闹钟权限），App 杀后台/锁屏均可每日 09:00 提醒，无需常驻

### 📐 浏览页间距微调

- 类型下拉框与卡片列表间距 18px → 10px，首屏信息密度提升

---

## v1.9.3 — 2026-10-16

### 🐛 修复覆盖安装后首次打开，点「我的」页突然跳回首页

- 现象：更新 App（覆盖安装）后第一次打开，点底部「我的」进入个人页，界面突然弹回首页；之后再操作不再复现
- 根因：初始化是异步链（Keystore 检查 → 解密卡片/设置 → 版本信息 → 隐私协议 → Preferences 恢复），数据就绪前的「首屏渲染」在链末尾。底部导航是常驻静态结构、白屏窗口期即可点击；覆盖安装后首启的原生初始化明显变慢，用户在窗口期进入「我的」后，链末尾的首屏渲染再把用户强行切回首页
- 修复：首屏渲染前移到初始化第一步（不再白屏等待）；数据就绪后只刷新当前视图，不再改变用户所在页面——首启窗口期进入任何页面都不会被踢回

---

## v1.9.2 — 2026-10-16

### 🧹 移除首页「常用」区与置顶功能

- 用户反馈：「浏览页的常用功能删除吧」——常用区 chip、置顶按钮（紧凑卡/封面卡/卡片菜单）、置顶优先排序全部移除
- 复制的单字段能力由「⚡取用」态完整承接（点行即复制），列表回归纯管理姿态
- 置顶数据字段兼容保留（不再有任何入口），已置顶卡片自动按回常规排序

### ⧉ 取用态新增「全部」按钮（复制收口）

- 用户反馈：「取用页……我以为在外面就能复制所有呢」「新加的卡片类型都不能在外面复制，是不是应该统一」
- 决策：复制能力统一收口「⚡取用」态，不在浏览态补零散按钮（一个能力一个入口）
- 取用态每条目双段按钮：左「复制」= 主字段（点行主体同效）｜右「全部」= 整卡全部信息一键复制
- 浏览态移除卡片上的 📋 复制按钮与菜单「复制卡号」项；地址/联系人/账号等全部 12 类型在取用态一视同仁
- 「复制全部」沿用 buildCardText：密码/CVV 等敏感字段永不进剪贴板

### 🎛️ 修复设置页开关「像置灰、感觉没开启」

- 用户反馈：「主题切换的时候，设置页的开关按钮配置，像是置灰一样，感觉没开启一样」
- 根因：深色/暖纸/深夜主题的 `.switch .slider` 规则与 `input:checked` 规则特异性相同但位置在后，把开启态轨道覆盖成了主题灰色
- 修复：主题规则限定 `input:not(:checked)`，开启态恢复主色；暖纸未选中态轨道加深一档、滑块加淡边框提升辨识

---

## v1.9.1 — 2026-10-16

### ⚡ 首页「⚡取用」模式（选项 2：首页内模式切换，一次做全）

用户决策：「走选项 2·首页内模式切换（顶部 seg『浏览 | ⚡取用』），真增量全部保留、不添第二个『我的卡片』入口。不要分两步了」

1. 首页内容区顶部新增模式切换 seg「浏览 | ⚡取用」，选择记忆 localStorage（cardwallet.homeMode），刷新/返回后保持
2. 「浏览」态 = 原首页全部能力（筛选/排序/常用区/置顶/拖拽/滑动管理/封面视图），seg 常驻其上方
3. 「⚡取用」态 = 纯执行态：无筛选行、无管理操作、排序按钮隐藏；按 **recentUsedAt 最近使用**自动排序，无记录按 updatedAt 垫后
4. 取用态每行：类型图标 + 标题 + 主字段脱敏展示（卡号 6222 •••• 8888）+ 低调「›」详情入口 + 56×44 大复制按钮；点整行即复制
5. 复制或查看详情时 markUsed(id) 写 recentUsedAt 并持久化（随加密卡片库），复制后该条在取用态**自动跳到首位**——越用越顺手
6. 主字段解析抽为 primaryFieldOf（number → phone → phone2 → **account**），常用区 chip 与取用态共用；账号类（GitHub 等）从此可一键复制（此前只能进详情）
7. 取用态支持顶栏搜索（18 字段），空态文案区分有无关键词
8. 安全红线不变：密码（secret）不进任何一键复制路径；「复制全部信息」继续排除密码


---

## v1.9.0 — 2026-10-16

### 🎨 修复新类型封面白底白字（用户反馈）

1. 用户反馈：「新增的几个卡片类型，编辑页顶部卡片都是白色，看不清楚」
2. 根因一：`.card-visual[data-kind]` 渐变色只定义了 8 个原有类型，address/contact/account/vehicle 无定义 → 白底 + 白字
3. 根因二（潜伏 bug，同期发现并修复）：表单输入实时刷新预览用 `next.firstChild` 取节点，而模板字符串前导空白使 firstChild 成为**空白文本节点**——`replaceWith(文本节点)` 把预览卡替换成空白，导致**一输入内容预览卡就消失**。改为 `firstElementChild`，补 A.5 断言回归

### ⚙️ OCR 识别设置弹框改子页面（用户反馈）

1. 用户反馈：「ocr 配置，还是弹框，也改成子页面」
2. 设置 → OCR 识别设置由 openScrollSheet 弹框改为 `renderOcr()` 子页面（view: ocr）：状态块 + 双密钥输入 + 清除按钮同页呈现
3. 「如何获取密钥」4 步说明从二级弹框内嵌为页面下方说明块——OCR 页完全无弹框
4. 清除密钥后局部刷新状态（refreshOcrStatus，不整体重渲染、输入焦点不丢）；打开页面时已配置则直接显示清除按钮
5. 删除 openOcrSettingsSheet / openOCRHelp 死代码；返回链路：从设置进入 → 返回回设置页（subFrom 自适应）

### 🧪 验证

1. Playwright 集成测试 26/26 通过（新增 14 项断言：4 类型预览渐变与白字、输入后预览卡存活与实时刷新、OCR 子页面/返回键/无弹框/密钥保存/状态切换/清除、死代码清除、12 类网格回归）
2. 回归 75/75 + 37/37（v1.7.x/v1.8.0 全部历史断言）+ 返回键 13/13
3. APK 解包校验：versionName=1.9.0、sw.js v2.9.0、node --check 通过、签名完好

---

## v1.8.0 — 2026-10-16

### 🆕 阶段二：信息类型扩展（4 个新类型）

1. 用户确认「开始阶段二」并拍板：社保卡不做，其余按需求文档建议默认值执行（`/workspace/阶段二-需求清单.md`，v1.8.0 交付第 1+2 批）
2. 新增 4 种信息类型，沿声明式架构（KINDS + FIELD_DEFS）接入，自动获得表单/详情/复制/筛选/置顶/导入导出等既有能力：
   - **地址** 📦：收货人（复用 holder）/电话/省市区/详细地址/标签/备注
   - **联系人** 📇：姓名/电话+关系（双列）/备用电话/邮箱/公司/联系地址（复用 address）/备注
   - **账号** 🔑：平台（复用 brand）/账号/密码/绑定手机+邮箱（双列）/备注
   - **车辆** 🚙：车牌号（主字段）/品牌型号/颜色+年检到期（双列）/车架号 VIN/车主/备注
3. 字段 key 最大化复用现有键（holder/name/brand/number/address/remark 已被搜索、封面、复制覆盖），特判改造量压缩到 6 处代码

### 🔒 密码安全复制策略

1. 账号密码 `mask + secret` 双标记：详情默认打码、点眼睛临时展开；展开前无复制按钮
2. `buildCardText`「复制全部信息」排除规则由硬编码 cvv 改为按 `secret` 标记——密码永不进整段复制，防误粘贴泄露（安全红线，用户确认）
3. `secret` 为字段定义级标记，旧数据同享策略

### 🔍 搜索覆盖新类型字段

1. 首页搜索字段数组 7 → 18 个 key：新增 phone/phone2/email/company/region/detail/tag/account/city/vin/color
2. 搜手机号/车牌/平台名/省市区/车架号均可命中

### 🎛️ 封面与常用区适配

1. 列表副标题改用 displaySub：地址→电话、联系人→关系、账号→账号、车辆→品牌型号（原逻辑只认 holder，新类型副标题错乱，测试捕获后修正）
2. 视觉封面持有人标签按类型映射：收货人/车主（账号为持有人），不再一律「持卡人」
3. 无 number 类型封面中行取副标题（电话/关系/账号）而非脱敏乱码占位
4. 首页「常用」区 chip：地址/联系人等无 number 类型点击复制电话（Q1 按建议默认值）
5. KIND_COLORS 追加 4 个主题色；车辆年检到期接入到期提醒（通知渠道描述同步更新）

### 📖 使用指南

- 「8 种类型」→「12 种类型」；新增密码安全说明条目

### 🧪 验证

1. Playwright 集成测试 37/37 通过（新增 28 项断言：12 类接入、4 类字段结构与文案、UI 添加流程与必填校验、密码打码/眼睛/复制全部不含密码、标题副标题、5 项搜索、年检到期徽标、筛选计数、常用区电话 fallback、封面标签）
2. 回归 75/75 通过（v1.7.x 全部历史断言未破坏）；返回键回归 13/13 通过
3. APK 解包校验：versionName=1.8.0、sw.js v2.8.0、代码标记「无 number 的类型回退到电话」、node --check 语法通过

---

## v1.7.6 — 2026-10-16

### 📍 「隐私与协议」「关于」移至设置页最底部

1. 用户反馈：「隐私协议和关于还是放到设置里面，设置的最下面」——我的页只保留身份/数据/工具，合规与版本信息归设置
2. 我的页 8 → 6 横条：到期提醒 → 高级会员 → 数据 → 工具 → 设置 → 分享下载
3. 设置页 4 → 5 组：新增「法律与关于」组沉底（隐私与协议 / 关于，关于带版本号）
4. 法律与协议页/关于页及全部长文文档页保留 v1.7.5 的子页面形态，仅入口位置变更
5. 返回链路按来源自适应：从设置页进入法律/关于页，返回仍回设置页（新增 subFrom 来源记录，与 docFrom 分离——初版曾把两者合并为一个字段，doc 页会覆盖二级页来源导致返回错位，测试捕获后修正）

### 🎛️ 问题反馈页按钮改并排

1. 用户反馈：「问题反馈页的按钮样式不好看，拉长了」
2. 原因：.btn 的 flex:1 在 column 方向容器中被 stretch 到全宽
3. 改并排（flex-direction: row，各占一半、高 44px），实测按钮宽 158px 不满格

### 🧪 验证

1. Playwright 集成测试 75/75 通过（新增 8 项断言：我的页 6 横条与顺序、设置页 5 组与法律与关于、法律/关于页从设置进入并返回设置、反馈按钮并排不拉长）
2. 返回键回归 13/13 通过（S9/S10/S11 入口改为经设置页）
3. 截图实证：我的页 6 横条、设置页底部法律与关于组、反馈页并排按钮

---

## v1.7.5 — 2026-10-16

### 📄 「隐私与协议」「关于」弹框改子页面

1. 用户反馈：「隐私协议和关于，这两个还是弹框，没有和其他的改成一样的交互」——v1.7.4 把数据/工具子页面化后，这两个横条仍是弹框，交互不统一
2. 新增两个子页面视图（legal/about）：
   - 法律与协议页：隐私政策 / 用户协议 / 第三方 SDK 清单 + 「数据仅存储于本设备」说明
   - 关于页：版本行（保留七连点开发者面板入口）+ 检查更新 / 更新日志 / 帮助说明 / 问题反馈
3. 长文文档统一页面化：隐私政策/用户协议/SDK 清单/更新日志/帮助说明/问题反馈由 openScrollSheet 弹框迁移为 DOC_PAGES 注册表驱动的 doc 页面（参数化渲染，新增文档只需注册一条）
4. 返回链路三级：我的 → 法律/关于 → 文档页，应用内返回键与系统返回键逐层回退（backOneLevel 扩展，docFrom 记录来源）
5. 首次启动隐私同意屏中的《隐私政策》《用户协议》链接保持弹框形态（同意屏未关闭时的「引用查看」，导航会断裂）
6. 问题反馈页保留「发送邮件 / 复制反馈邮箱」操作按钮（页面底部按钮组）

### 🧪 验证

1. Playwright 集成测试 74/74 通过（新增 10 项断言：法律页/关于页进入、doc 长文页、三级返回链、更新日志含 v1.7.5 条目）
2. 返回键回归 13/13 通过（新增 S9 法律页、S10 关于页、S11 长文页返回法律页）
3. 截图实证：法律页、隐私政策长文页、关于页

---

## v1.7.4 — 2026-10-16

### 📐 我的页功能横条连排（去间距）

1. 用户反馈：「我的页的每个功能横条之间不要间距」
2. 到期提醒/高级会员/数据/工具/隐私与协议/关于/设置/分享下载全部并入单一 `menu-list` 连排：条目间无卡片间距，仅内嵌分割线分隔（微信设置页形态）
3. 此前每个横条是独立圆角卡片（margin 18px），视觉碎、上下滑动节奏断裂；连排后为一整列，首尾圆角自然收口

### 📂 「数据」「工具」升级为子页面入口

1. 用户反馈：「像工具这种，应该是有一个工具横条，点击进入工具页，里面有一个图片水印，后续还可以继续追加，数据也是一样」
2. 新增两个子页面视图（data/tools）：我的页只留「数据」「工具」两个入口横条，点击进入专属页面
   - 数据页：导出备份 / 导入恢复 / 清空所有卡片 + 「数据仅存储于本设备」说明
   - 工具页：图片加水印（免费）+ 功能说明；结构预留，后续追加工具只需在 renderTools() 中加条目
3. 返回链路：数据/工具页与应用内返回键、系统返回键行为一致（回我的页），backOneLevel() 层级同步扩展

### 🧪 验证

1. Playwright 集成测试 64/64 通过（新增 12 项断言：连排单容器、8 横条顺序、数据/工具子页面进入与返回、我的页不再直接展开子项）
2. 返回键回归 10/10 通过（新增 S7 数据页、S8 工具页两个场景）
3. 截图实证：我的页连排形态、数据页、工具页

---

## v1.7.3 — 2026-10-15

### 🧰 图片加水印移出设置：我的页新增「工具」组

1. 用户反馈：「加水印不应该加在设置里面，设置就是设置」——工具功能不该占用设置页
2. 「设置 → 图片工具」整体搬迁至「我的 → 工具」，设置页从 5 组收敛为 4 组（高级会员/隐私与安全/显示设置/识别设置），只放设置项
3. 选址依据：微信范式（工具类功能在「我」页而非设置页）；底部「+」是整页「添加卡片」表单，工具混入会破坏添加语义
4. 使用指南中「设置 → 图片工具」路径同步更新为「我的 → 工具」

### 📋 我的页顺序重排

1. 用户反馈：「高级会员可以在上面，但是设置分享下载应该在下面」
2. 新顺序：到期提醒 → 高级会员 → 数据（导出/导入/清空）→ 工具（加水印）→ 隐私与协议 → 关于 → 设置 → 分享下载
3. 分层逻辑：个人相关（会员/数据/工具/协议/关于）居中，应用管理类（设置/分享下载）沉底，与微信「我」页一致

### 👆 菜单条目交互微信化

1. 用户反馈：「我的页和设置页功能条的交互可以参考微信」
2. 行高加大：min-height 50px + padding 13px（原约 40px），触摸更舒适
3. 按下态改中性灰（--surface-2）：原用主色淡化（--surface-3 靛紫），与微信的灰色高亮对齐
4. 分割线改内嵌：自图标右侧（文字起点 58px）起，不再通宽（微信风格）
5. 按下背景加 .12s 过渡

### 🧪 验证

1. Playwright 集成测试 51/51 通过（新增 5 项断言：我的页顺序三条、加水印归位两条、设置页 4 组）
2. 返回键回归 8/8 通过
3. 截图实证：我的页新顺序（工具组/设置沉底）、设置页 4 组、水印全流程从我的页进入正常

---

## v1.7.2 — 2026-10-15

### 📐 首页「常用」区：两列网格 → 单行快捷按钮

1. 用户反馈：两列网格约占 2.5 张卡片行的高度，把列表首屏压到 2-3 张，「反而影响了主体」
2. 改为单行按钮行：图标 + 名称，点一下即复制主字段；垂直占用从约 166px 降到约 82px，首屏列表恢复约 4.5 张
3. chip 去掉号码摘要与详情箭头（按钮化）：号码在列表行内本就有，顺带消除「与列表重复」的观感；详情经列表卡片进入
4. 超过 3 个置顶：默认收起为「更多 N ›」，点击原地展开（纯 CSS 切换，不重渲染、不跳滚动），可再收起
5. 竞品调研结论：1Password iOS（首页收藏夹栏目 + 固定到首页点即复制）、支付宝（「我的小程序」上首页黄金位）均把常用放首页；桌面端（1Password Mac / Bitwarden 侧边栏筛选）是宽屏范式，移动端不适用——常用区保留在首页，只解决「太占地方」

### 📦 我的页填空：设置功能按归属层级上浮

1. 用户反馈：我的页空白约 50%。按「我的页 = 身份/数据/合规，设置 = 应用行为配置」的分层搬移
2. 新增「数据」组：导出备份 / 导入恢复 / 清空所有卡片（标红）——数据是用户资产，归属个人页
3. 新增「隐私与协议」与「关于」（带版本号）；头部副标题 enrich 为「本地加密存储 · 共 N 条信息」
4. 设置页从 7 组收敛为 5 组（高级会员 / 图片工具 / 隐私与安全 / 显示设置 / 识别设置），更聚焦应用配置
5. 使用指南中「设置 → 数据管理」路径同步更新为「我的 → 数据」

### 🧪 验证

1. Playwright 集成测试 44/44 通过（新增 15 项断言：单行 chip 按钮形态、更多展开/收起、我的页 5 项搬入、设置页 3 项移除 + 5 组、头部条数显示）
2. 返回键回归 8/8 通过（v1.6.5 逐层回退行为未破坏）
3. 截图实证：常用区单行 + 5 置顶展开态、我的页填空后、设置页收敛后

---

## v1.7.1 — 2026-10-15

### 🧹 界面瘦身：我的页去重

1. 我的页移除「卡片统计区」（总数/类型数/已置顶/常用类型）：四项指标均无决策场景——总数随时间边际价值递减、类型数只反映录入历史、已置顶是内部机制外泄且与统计弹窗入口重复、常用类型定义模糊；展示型数字不如一个可行动的入口
2. 我的页移除「置顶卡片区」：与首页「常用」区数据同源（都是 pinned）造成重复维护，置顶能力收敛到首页一个入口
3. 删除 `showKindStats()` 死代码及相关样式（含 theme-paper/midnight 主题变体），根除不出一行残留
4. 保留「到期提醒」入口：唯一带行动徽标的统计——有到期/已过期卡片时才出现，点击直达待办，是功能入口而非仪表盘

### 📐 首页「常用」区改两列网格

1. 去掉左右横滑：横滑手势发现性差、与竖向滚动冲突，测试中多次误触发页面滚动
2. 改为两列网格：一屏看全，chip 主体点击即复制主字段，右侧箭头进详情，交互与列表一致
3. 无置顶时不占位，列表区直接顶上来

### 🧪 验证

1. Playwright 集成测试 29/29 通过（v1.7.1 瘦身断言 5 项：统计区/置顶区已移除、到期提醒保留、常用区仅在首页、我的页无 chips）
2. 返回键回归 8/8 通过（v1.6.5 逐层回退行为未破坏）
3. APK 解包校验：versionName=1.7.1、sw.js v2.7.1、代码标记「唯一保留的统计」、node --check 语法通过

---

## v1.7.0 — 2026-10-15

### 🎯 定位升级：从「卡包」到「常用信息管理」

1. 应用名由「卡包」更名为「信息卡包」：卡、证件、地址、账号——你常用的信息，都在这（包名 com.cardwallet.app 不变，不影响覆盖升级）
2. 产品内文案全量切换：首页标题「我的信息」、欢迎语、使用指南（先讲取用再讲录入）、分享文案、法律文档口径一致
3. 底部导航「卡包」改为「信息」；manifest / title / 桌面名 / strings.xml / capacitor.config.json 同步

### ⚡ 一键取用增强

1. 详情页新增「复制全部信息」：按 `FIELD_DEFS` 类型模板生成「标签：值」多行文本，寄快递、填表一次粘贴；CVV 安全码不进入整段复制（身份证号等场景必需字段保留）
2. 复制成功提示具体字段（「已复制卡号」），详情页复制按钮热区 32px → 40px

### 📌 首页「常用」快捷区

1. 置顶（pinned）能力升级为取用入口：首页顶部横滑 chips（图标 + 名称 + 脱敏号码摘要）
2. 点 chip 主体 = 复制主字段（银行卡→卡号，身份证→身份证号）；点右侧箭头进详情
3. 复用 pinned 字段不增加录入成本；列表内置顶与「我的」页置顶区保留

### 🖼️ 图片加水印（独立入口 · 免费）

1. 设置 → 图片工具 → 图片加水印：相册选图 → 水印编辑实时预览 → 保存 PNG 到系统相册
2. 新增 GalleryPlugin（Java）：MediaStore.Images 写入 Pictures 目录，兼容 Android 10+ 分区存储；浏览器环境回退下载
3. 默认水印取设置项「PDF 水印文字」，斜向平铺、保留原图比例；免费，不计入 PDF 试用 10 次

### 🧪 验证

1. Playwright 集成测试 24/24 通过（常用区交互 / 整段复制 / 水印全流程 / 免费口径 / 叙事切换 / 返回键回归）
2. 返回键回归 8/8 通过（v1.6.5 行为未破坏）；水印弹窗系统返回可关闭

---

## v1.6.5 — 2026-10-15

### 🧭 交互修复

1. 系统返回键与应用内返回键行为统一：`MainActivity.onBackPressed` 经 `evaluateJavascript` 转发 `window.__cwOnSystemBack()`，Web 层按最上层优先逐层消费（锁屏 → 照片查看器 → 操作面板 → 动态浮层 → 筛选下拉 → 搜索 → 视图回退 → 退出），manifest 固定 `enableOnBackInvokedCallback=false`
2. 锁屏状态下系统返回键被屏蔽，防止绕过应用锁

### 🔒 合规修订

1. 隐私政策如实修订：明确设备标识符、试用用量、激活码、付款邮箱的服务端传输（腾讯云 CloudBase），以及百度 OCR 图片上传说明
2. 用户协议补充试用、激活码与付费条款：试用额度（OCR 10 次 + PDF 10 次）、激活码设备绑定规则、购买流程、虚拟商品退款规则
3. 第三方 SDK 清单新增腾讯云 CloudBase 条目；首次启动同意弹窗口径同步修正
4. 法律文档包.zip 同步更新

---

## v1.6.1 — 2026-10-14

### 🔒 安全加固

1. **试用同步签名升级 v2（防重放）**：签名引入时间戳 + 随机 nonce，服务端校验 ±300 秒时间窗口，Redis 记录 nonce（600 秒 TTL）拒绝重复请求，根治旧版签名可被重放刷试用次数的问题；四套后端（cloudbase/vercel/scf/worker）同步升级
2. **付款接口不再向用户返回激活码**：payment 接口收到付款后自动生成激活码并登记为已发货，激活码仅通过 Server酱 推送开发者本人（响应体不含码），堵住「付款即自助领码」漏洞；admin:deliver / admin:resend 保留作补发工具
3. **备份导出脱敏**：导出文件自动剔除百度 API Key、锁密码、激活码、设备 ID、激活状态、试用次数等敏感字段
4. **备份支持加密**：设置过应用锁的用户可选择「加密备份文件」（PBKDF2-SHA256 10 万次迭代派生密钥 + AES-256-GCM，`ENC2:` 格式），导入时自动识别并提示输入密码，可跨设备解密
5. **PIN 哈希升级 PBKDF2**：12 万次迭代 + 随机盐，兼容旧版无盐哈希；连续输错 5 次锁定 5 分钟（防暴力枚举），锁定状态持久化
6. **导入数据字段级清洗**：类型白名单、单字段长度上限、照片 3MB 上限、剔除原型污染键、非法卡片类型丢弃，无效卡片计数提示
7. **WebView 禁止混合内容**：与 capacitor.config.json 的 allowMixedContent:false 统一，防止 HTTPS 页面被注入 HTTP 资源

### ✨ 功能修复

1. **百度 OCR 切换原生 HTTP 通道**：改走自研 HttpNativePlugin（原生层发请求），彻底绕过 WebView CORS 限制，任何网络环境稳定可用（浏览器环境仍回退 fetch）
2. **到期提醒后台化**：新增 ReminderReceiver + AlarmManager 每日定时唤醒，应用被杀后台后提醒仍能送达；原生已发送记录与 JS 队列双向去重，重启自动重注册（自愈）
3. **设备 ID 体系统一**：激活与试用共用同一设备 ID（原生取号失败时不再生成两套不同前缀的 ID），修复付款发货后试用记录写错 key 的问题
4. **卡片保存串行队列**：修复并发保存时旧数据覆盖新数据的乱序问题

### 🧹 清理

1. 删除 `opencv.js`（8.9MB，无任何入口加载的死重文件）及相关死代码，PWA 源码目录从 9.6MB 降至 720KB
2. 删除 `verify.html` 样式验证残留页
3. 文档修正：试用限额、minSdk/targetSdk、签名机制、目录结构与代码实际状态对齐

---

## v1.6.0 — 2026-10-14

### 🎨 视觉升级（方案 C · 现代质感）

- 主色升级为靛紫渐变（#6366F1 → #8B5CF6），更现代通透
- 卡片圆角增大至 18px，阴影更柔和分层
- 浅色背景改为 #F8FAFC 浅灰蓝，干净不刺眼
- 底部导航栏玻璃态半透明效果

### ✨ 交互动效系统

- 卡片点击 ripple 涟漪扩散 + scale 按压反馈
- 卡片列表交错入场动画（依次淡入上移）
- 底部操作面板 350ms 弹性上滑弹出
- Toast 提示 spring 弹性弹出
- 开关滑块 spring 弹簧切换
- FAB 加号按钮弹性缩放按压
- 页面切换淡入上移过渡
- 空状态图标轻浮动

---

## v1.5.10 — 2026-10-13

### 🐛 修复

- 恢复原始浅色主题（干净灰底白卡），撤销磨砂玻璃渐变
- 修复主题切换下拉面板定位问题

### ✨ 新增

- 两套可选 UI 主题：暖纸、深夜，可在「我的 → 设置 → 主题」切换

---

## v1.5.9 — 2026-10-13

### ✨ 新增

1. **三套可选 UI 主题**：
   - 云柔（Apple Wallet 风）：暖灰底 + 柔蓝主色，白卡无框轻阴影
   - 暖纸（纸质温暖感）：暖白底 + 墨绿主色，暖色细边
   - 深夜（Notion 深色风）：深蓝灰底 + 柔紫主色，深灰卡细白描边

### 🎨 优化

1. **交互全面克制化**：所有主题交互仅 `opacity .2s ease`，无 scale / 发光 / 弹跳
2. **保留原有主题**：浅色（磨砂玻璃）、深色、跟随系统 三种模式继续可用
3. **全局统一**：顶栏、卡片、列表、菜单、弹窗、输入框、底部导航全部跟随主题

---

## v1.5.6 — 2026-10-12

### ✨ 重构

1. **驾驶证 OCR 解析器完全重写**：
   - 改用逐行（line-by-line）解析，替代整段正则匹配，更稳更准
   - 先定位标签行（证号/姓名/准驾/有效期限/初次领证），中英文标签都兼容
   - 标签同行有值直接取，无值则取下一个"看起来像值"的行（跳过 Name/Class 等英文双语标签）
   - 有效期从标签位置向后扫描所有日期，自动拼接起止日期
   - 日期统一格式化为 YYYY-MM-DD
   - 顶部逐行解析 + 底部正则兜底，双重保障

---

## v1.5.5 — 2026-10-12

### ✨ 优化

1. **驾驶证 OCR 准确率提升**：
   - 通用 OCR 改用百度 `accurate_basic` 高精度版（失败回退标准版）
   - 新增 `detect_direction` 参数自动检测图像朝向
   - 驾驶证证号：优先匹配"证号"标签后的数字，排除日期等干扰数字
   - 驾驶证姓名：支持跨行匹配、中英双语 Name 标签
   - 驾驶证有效期：支持中文（有效期限）和英文（Valid Period）标签，处理中间空格
   - 驾驶证准驾车型：支持中英文 Class 标签
   - PaddleOCR 结果按 y 坐标从上到下排序后再解析

---

## v1.5.4 — 2026-10-11

### 🐛 Bug 修复

1. **删除交通卡拍照识别**：交通卡不支持 OCR，改为仅手动输入
2. **切换卡片类型时照片串到其他类型**：修复切换类型时 formDraft 未清理，照片残留到其他表单
3. **驾驶证识别失败**：百度 driver_license 专用 API 未开通时，自动回退到通用文字识别 + 正则解析

---

## v1.5.3 — 2026-10-11

### 🐛 Bug 修复

1. **交通卡/驾驶证/护照 OCR 识别失败**：
   - 驾驶证使用百度专用 `driver_license` API，护照使用 `passport` API（不再走通用识别）
   - 修复驾驶证 kind 不匹配 bug（`driver` → `license`），正则解析不再被跳过
   - 百度 OCR 失败后增加 Tesseract 兜底引擎（之前缺失）
   - 交通卡号匹配规则增强，支持 8-20 位卡号

---

## v1.5.2 — 2026-10-10

### 🐛 Bug 修复

1. **付款码长按保存到相册**：长按付款码图片即可保存到系统相册，方便截图转账

---

## v1.5.1 — 2026-10-10

### ✨ 功能改进

1. **更新付款码**：替换为最新收款二维码
2. **清空 App 内更新日志**：应用内更新日志面板清空，历史记录保留在代码仓库 CHANGELOG.md

---

## v1.5.0 — 2026-10-10

### ✨ 功能改进

1. **移除应用内测试数据**：首次安装不再自动生成演示卡片（银行卡、信用卡、身份证、会员卡、交通卡），用户从零开始添加自己的卡片

---

## v1.4.9 — 2026-10-10

### 🐛 Bug 修复

1. **移除 QQ 联系方式**：问题反馈、隐私政策、用户协议中的 QQ 号已删除，仅保留邮箱联系

---

## v1.4.8 — 2026-10-10

### 🐛 Bug 修复

1. **修复付款弹窗键盘遮挡输入框**：使用 visualViewport API 动态调整弹窗位置
2. **优化付款通知**：付款后自动生成激活码，一条 Server酱 通知推送（含激活码）
3. **激活流程统一**：我的页入口合并到设置页，激活页显示设备 ID 支持复制

---

## v1.4.7 — 2026-10-09

### 📝 下载页优化

1. **下载页介绍改为功能导向**：突出「银行卡号一键复制」「证件照随时打印」核心价值，不再以安全为主要宣传点
2. **移除下载页更新日志模块**：该模块内容为空，不再展示

### 📝 App 内更新日志优化

1. 技术性条目（CDN 切换、仓库调整、架构变更等）统一归类为「Bug 修复」
2. 用户可见的功能改进单独列出，更新日志更清晰易读

---

## v1.4.5 — 2026-10-08

### 🔧 缓存修复（覆盖安装生效）

1. **WebView 禁用缓存**：MainActivity 设置 `LOAD_NO_CACHE` + 启动时 `clearCache(true)` + ServiceWorkerController 禁用缓存
2. **Service Worker 改 network-first**：移除 app.js/styles.css 预缓存，所有同源请求网络优先（本地资源必定成功），彻底避免旧代码缓存
3. **index.html 加 no-cache meta**：Cache-Control/Pragma/Expires 三重禁用
4. **缓存破坏版本号**：app.js/styles.css 查询串更新为 `?v=1.4.5`

### 🔧 下载入口切换

1. **下载主入口改为 GitHub Pages**：Gitee Pages 已下线，App 内分享和检查更新下载按钮均指向 `https://tony-zd.github.io/cardwallet-release/`
2. **下载页 PC/移动响应式**：PC 端双栏布局（左品牌介绍+右下载卡），移动端单栏

---

## v1.4.4 — 2026-10-08

### 🎨 UI 优化

1. **「我的」页高级会员行**：去掉突兀的绿色/紫色渐变背景，改为白色卡片 + 图标容器颜色区分（琥珀金👑/紫色💎/深紫🔑）+ 右侧小徽章（已激活/随心转账），与设置、分享下载等菜单完全协调

---

## v1.4.3 — 2026-10-08

### 🔧 修复

1. **重新打包**：v1.4.2 APK 中实际打包的是旧 jsDelivr URL，v1.4.3 重新打包确保 App 内为最新 Gitee raw URL
2. **下载页备用链接**：改为 GitHub raw（支持 12MB APK 直链，不受 Gitee 100MB 限制）
3. **公开仓双推**：Gitee + GitHub 双平台冗余备份

---

## v1.4.2 — 2026-10-08

### 🔧 架构调整

1. **代码与发布产物分离**：新建公开仓库 `cardwallet-release`（Gitee + GitHub），专用于 APK 发布，与私有代码仓分离
2. **检查更新改用 jsDelivr CDN 直连公开仓**：撤销 v1.4.1 的云函数代理方案（不再依赖 CloudBase + Gitee token）
3. **付款码图片改用 jsDelivr CDN**：从公开仓拉取，App 内购买激活码弹窗可正常显示
4. **下载页改用公开仓 Pages**：`https://zhongda-st.gitee.io/cardwallet-release/` 和 `https://tony-zd.github.io/cardwallet-release/`

### 🐛 修复

- 修复检查更新失败：原方案 Gitee raw URL 因仓库私有 + 访问限制返回 403

### 📦 公开仓结构

- `apk/cardwallet-latest.apk` 最新版
- `apk/cardwallet-vX.Y.Z.apk` 历史版本
- `CHANGELOG.md` 版本日志（App 检查更新拉取源）
- `index.html` 下载引导页
- `pay-qrcode.png` 付款码

---

## v1.4.1 — 2026-10-08

### 🐛 修复

1. **检查更新失败**：原方案直接调 Gitee raw URL，因仓库私有 + Gitee raw 限制返回 403 而失败
2. **改为云函数代理**：CloudBase 云函数带 token 调 Gitee API v5 获取 CHANGELOG.md，解析最新版本号 + 更新要点，App 端无 token 泄露风险
3. **更新弹窗新增更新要点**：云函数解析 CHANGELOG 提取该版本的关键变更条目，弹窗展示给用户

### 🔧 技术细节

- 云函数新增 `fetchLatestVersion()`：通过 Gitee API v5 获取 CHANGELOG.md base64 内容，提取 `## vX.Y.Z` 版本号
- 云函数新增 `action: 'version'` POST 接口：返回 `{ ok, version, notes, downloadUrl }`
- App `checkUpdate()` 改为 POST 云函数 `version` action（复用现有签名机制）
- 需在云函数环境变量配置 `GITEE_TOKEN`（用户已在 Gitee 生成的私人令牌）

---

## v1.4.0 — 2026-10-08

### ✨ 新功能 / 调整

1. **品牌升级**：「专业版」全面更名为「高级会员」，名称更贴近用户视角
2. **自由定价**：激活定价从固定 ¥9.9 改为「随心转账 · 多少随你」
   - 购买弹窗新增「转账金额（可选）」输入框，用户可自主填写实际转账金额
   - 后端付款记录保存用户填写的金额，未填则默认「随心转账」
3. **付款码图片正式启用**：付款码图片（微信个人转账码）已上传 Gitee 仓库 assets 目录

### 🔧 技术细节

- `ACTIVATION_PRICE` 由 `'¥9.9'` 改为 `'随心转账'`
- `submitPaymentInfo(email)` → `submitPaymentInfo(email, amount)` 支持动态金额
- CloudBase 云函数默认 amount 同步调整为 `'随心转账'`
- 全局 `专业版` → `高级会员` 共 8 处文案替换

---

## v1.3.9 — 2026-10-08

### 🔧 优化

1. **「我的」页激活入口合并**：移除已激活状态下冗余的「点击查看设备信息」独立弹窗，已激活用户点击「高级会员已激活」入口直接跳转设置页查看详情
2. **设置页高级会员区块统一**：已激活状态下新增「设备 ID」展示项（带复制按钮），与激活状态、激活码集中展示，避免信息分散
3. **设备 ID 异步获取**：优先使用缓存的 deviceId，缺失时异步获取并回填，提升响应速度

### 🐛 修复

- 删除冗余的 `showActivationStatus()` 函数及事件委托分支

---

## v1.3.8 — 2026-10-08

### ✨ 新功能

1. **购买激活码**：「我的」页新增购买入口，展示远程付款码，用户输入邮箱后点击「我已付款」提交设备ID+邮箱到 CloudBase
2. **输入激活码**：独立入口，激活后绑定当前设备
3. **设备信息展示**：已激活用户可查看并复制设备 ID
4. **版本更新检测**：设置页「检查更新」从 Gitee 拉取 CHANGELOG 对比版本，有新版本提示下载
5. **分享下载**：「我的」页新增分享入口，复制或系统分享下载链接
6. **下载引导页**：仓库根目录 `index.html`，可部署到 GitHub Pages / Gitee Pages
7. **个人资料增加邮箱字段**：用于接收激活码，备份恢复时包含

### 🔧 技术细节

- 付款码图片从 Gitee 远程加载，可随时更换无需重新打包
- 付款信息复用现有 CloudBase HTTP 接口 + HMAC 签名校验
- 激活码仍为本地 HMAC-SHA256 校验，无需服务器

---

## v1.3.7 — 2026-10-07

### 🐛 Bug 修复

1. **"我的"页类型查看区分卡片类型与常用类型**：点击"卡片类型"显示所有用户拥有的类型；点击"常用类型"只显示数量 ≥ 2 的类型

---

## v1.3.6 — 2026-10-07

### 🐛 Bug 修复

1. **修复手动排序不生效的根因**：onDragPointerUp 在 dragCleanup() 之前调用 getLiveItems()，避免 dragList 被清空后返回空数组导致 customOrder 无法更新
2. **优化"我的"页类型查看**：点击"卡片类型"/"常用类型"现在只显示用户实际有的类型列表（按数量降序），不再列出全部固定类型

---

## v1.3.5 — 2026-10-07

**Commit**: 待提交

### 🐛 修复 & 优化

1. **手动排序持久化**：拖拽排序后持久化 `settings.sortBy = 'custom'`，重启后仍生效
2. **全局禁止复制/选中**：CSS 全局 `user-select: none` + JS 禁止 contextmenu/selectstart（输入框除外）
3. **头像和昵称备份恢复**：导出/导入备份时包含 nickname 和 avatar
4. **"我的"页隐藏搜索和排序**：这两个功能只在卡片列表页显示
5. **卡片类型指标可点击**：点击"卡片类型"/"常用类型"弹出所有类型明细
6. **PDF 保存位置只读**：改为灰色只读显示，不再可修改
7. **更新日志简化**：改为用户友好文案，不展示技术细节
8. **身份证反面按钮统一**：拍照 → 拍照识别，与正面一致

---

## v1.3.4 — 2026-10-07

**Commit**: 待提交

### 🐛 Bug 修复

- **修复覆盖安装后更新日志缺失**：根因是 `index.html` 中 app.js 的 cache buster 参数还是老版本 `?v=2.1.5`，WebView 命中旧 JS 缓存导致 changelog 不更新
  - 修复：更新 index.html 中的 cache buster 为 `?v=<versionName>-<versionCode>`，每次发版自动更新
  - 效果：覆盖安装后 WebView 会强制加载最新 JS，版本号、changelog、功能变更全部即时生效
- **发版 Checklist 新增 cache buster 检查项**：防止后续发版遗漏

---

## v1.3.3 — 2026-10-07

**Commit**: 待提交

### ✨ 新功能

- **内置默认 OCR 配置**：开箱即用，用户无需自配百度 OCR 密钥即可使用云端 OCR 识别
  - 凭证信息硬编码在 app.js 中，**不展示给用户**
  - 用户在「设置 → OCR 识别」看到的提示：应用已内置默认配置，可直接使用
- **每月 50 次免费额度**：内置默认配置共享每月 50 次调用上限
  - 用 localStorage 记录当月已用次数（按月份自动重置）
  - 接近上限（剩余 ≤ 5 次）时温和提示用户自配
  - 用尽后引导用户在「设置 → OCR 识别」配置自己的密钥继续使用
- **设置页新增「本月默认额度」状态行**：实时显示剩余 / 总次数
- **自配优先级**：用户自配密钥后不占用应用默认额度，无次数限制

### 🔧 改动

- `getBaiduAccessToken()`：从 `state.settings` 取凭证改为 `getActiveOcrCreds()`，返回 `{ apiKey, secretKey, isDefault }`
- token 缓存增加 `isDefault` 字段，用户切换自配/默认时自动刷新 token
- 设置页 API Key / Secret Key 输入框 placeholder 改为「选填」

### 🔒 安全

- 内置 OCR 凭证写在源码中（APK 已混淆），但仓库私有 + 已开启 R8 代码混淆
- 凭证可被反编译获取，仅作"防止普通用户直接白嫖"用，**不是真正的密钥保护**
- 如需更换凭证，修改 app.js 中 `DEFAULT_BAIDU_OCR` 后重新打包

---

## v1.3.2 — 2026-10-07

**Commit**: `d54a643` (打包本次 v1.3.2 的二次更新版本)

### 🐛 Bug 修复

- **修复通知功能失效**：新增 `LocalNotificationsPlugin.java` 原生插件，与 Capacitor 标准 LocalNotifications 接口完全兼容
  - 修复根因：原 MainActivity 未注册此插件，前端调用拿到的总是 null
  - 接口实现：`checkPermissions` / `requestPermissions` / `createChannel` / `schedule`
- **修复系统设置中无法打开应用通知的问题**
  - 根因：AndroidManifest 未声明 `POST_NOTIFICATIONS` 权限（Android 13+ 必需）
  - 修复：在 AndroidManifest.xml 添加 `android.permission.POST_NOTIFICATIONS` 声明

### 📦 工程规范

- 修正「版本」菜单项的显示，去掉括号中的 versionCode 数字
- 新增 `构建环境备忘.md` 文档，固化打包工具版本，避免后续重试
- 新增 `release-history/` 目录，按版本号归档 APK，不覆盖旧版本

### 📝 同步更新

- app.js 默认版本号 → `1.3.2 / versionCode 7`
- app.js `openChangelog()` 加入 v1.3.1 / v1.3.2 条目

---

## v1.3.1 — 2026-10-07

**Commit**: `fd95d79`

### ✨ 调整

- **试用次数统一为 10 次**（OCR + PDF 导出，原为 5 + 3）
- **联系方式更新**：
  - 邮箱：`sunt.flow@gmail.com`
- **固定正式签名 keystore**：解决「换 APK 就丢 deviceId」问题
  - 启用 25 年有效期正式签名（debug.keystore 替换为 cardwallet-release.keystore）
  - 同一用户在同一设备重装 APK 后，ANDROID_ID 保持稳定，激活码继续有效
- **支持覆盖安装**：versionCode 递增 + 签名一致 → 系统允许覆盖升级，数据保留

---

## v1.3.0 — 较早版本

### 🔒 安全加固

- 卡片与设置经 Android Keystore AES-256-GCM 加密存储
- 关闭 allowBackup，数据不可通过系统备份外泄
- WebView 加固：禁用文件访问，防止恶意脚本读取本地文件
- 启用 R8 代码混淆，提升反编译难度

### ⚙️ 功能

- Root 检测：检测到设备已 Root 时提示安全风险
- 统一弹窗样式：帮助说明、问题反馈、导出结果等改为居中浮层

### 📄 法律文案

- 隐私政策、用户协议、SDK 清单参考行业规范重写

---

## v1.2.0 — 较早版本

### ✨ 功能

- 集成 SmartCropper 智能裁剪，自动识别卡片边框
- 新增隐私政策、用户协议、SDK 清单

### 🐛 修复

- 修复应用内版本号与系统版本号不一致
- 关闭数据备份，加固 WebView 安全

### 📦 优化

- 优化 APK 体积（仅保留 arm64-v8a）

---

## v1.1.0 — 早期版本

### ✨ 功能

- 新增卡片旋转裁剪功能
- 支持导出备份到公共下载目录
- 备份包含全部配置数据
- 默认主题改为浅色

---

## 发版 Checklist（每次发版必走）

1. [ ] 更新 `app/build.gradle` 的 `versionCode`（至少 +1）和 `versionName`
2. [ ] 更新 `app.js` 中的 `let appVersion = { versionName: 'x.x.x', versionCode: N };`
3. [ ] 更新 `index.html` 中的 cache buster：`<script src="app.js?v=versionName-versionCode">`
4. [ ] 在 `app.js` 的 `openChangelog()` 函数顶部追加新版本条目
5. [ ] 在本文件顶部追加新版本条目
6. [ ] 同步 PWA 源码（app.js + index.html）到 Android 工程的 `assets/public/`
7. [ ] 运行 `./gradlew assembleRelease`
8. [ ] 验证签名：`apksigner verify --print-certs <APK>` 看 SHA-256 是否为 `00a57aa0...508e`
9. [ ] 验证版本号：`aapt dump badging <APK> | grep versionCode`
10. [ ] 验证 changelog 内嵌：`unzip -p <APK> assets/public/app.js | grep -c "v新版本号"`
11. [ ] 验证 cache buster：`unzip -p <APK> assets/public/index.html | grep "app.js"`
12. [ ] 归档：`cp <APK> 04-APK产物/release-history/cardwallet-v<versionName>.apk`
13. [ ] 更新指向：`cp <APK> 04-APK产物/cardwallet-release.apk`
14. [ ] 提交并推送到 GitHub + Gitee
