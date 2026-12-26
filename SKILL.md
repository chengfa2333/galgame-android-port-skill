---
name: galgame-android-port
description: >-
  将 PC Windows 平台 Galgame / 视觉小说（含 MED/MDE 及自定义引擎）移植为独立签名安卓 APK 的完整端到端工作流，包含封包逆向、WebView + Canvas2D 运行时搭建、原著素材 UI 像素级还原与交付前强制全量自动化自检。当用户要求将 PC 视觉小说/Galgame 打包或移植为安卓 APK、逆向 MED/MDE/DXA/YB/WADY 封包、构建原生 HTML5/WebView 引擎，或排查修复移植版的剧情跳转、合图、音频、乱码或界面问题时使用。
---

# PC Galgame 原生安卓 APK 移植指南

将 PC Windows 视觉小说（特别是带汉化补丁的 MED/MDE 引擎作品）移植为不依赖 ONS/吉里吉里等外部模拟器的独立签名、支持覆盖安装保留存档的原生安卓 APK。

- MED/MDE 二进制格式与操作码规范：[med-engine-spec.md](./references/med-engine-spec.md)
- 交付前强制全量自动化自检清单：[self-audit-checklist.md](./references/self-audit-checklist.md)

## 阶段 0：便携工具链与工作区隔离

1. **只读保护原游戏目录**：严禁直接破坏原版游戏目录；如需修补可执行文件（如修正译名），必须先备份 `.bak`。
2. **集中部署便携安卓工具链**（例如 `D:\Tools\Androidtools\`）：
   - 便携 JDK 17（`JAVA_HOME`）、Android SDK（`platform-34`、`build-tools;34.0.0`）、Gradle 8.7（`GRADLE_USER_HOME`）以及 FFmpeg（用于 Opus 音频转码）。
3. **分离工程工作区**：将 Python 逆向/打包脚本、HTML5/Canvas2D 引擎（`engine/`）与 Android 工程放在独立目录中。
4. **桌面图标同步**：从原版 PC 主程序 `.exe` 提取 `MAINICON` 生成 `mipmap-mdpi`..`xxxhdpi\ic_launcher.png`，保证手机桌面图标与 PC 一致。

## 阶段 1：封包逆向、脚本编译与文本清洗

1. **反编译脚本并合并汉化补丁**：
   - 提取基础脚本包（如 `md_scr.med`）与汉化补丁覆盖脚本（如 `*_chs.exe` 内嵌的 `MDE0`）。
   - 导出每个脚本的**精确标签字节偏移表** `label_map`（`strs[u8 : u8+u10]` → `labels[0..u10]`），不可仅靠注释模糊匹配。
   - 解析引擎配置脚本（`_SPRSET`、`_BGSET`、`_VIEW`、`SELTREE`、`MON_DIC`）为结构化 JSON（`sprite_rules.json`、`bg_rules.json`、`cg_gallery.json`、`scene_tree.json`、`monster_dic.json`）。
2. **清洗 Shift-JIS 残留乱码**：
   - 中文汉化包常在 GBK 解码文本中残留未翻译的日文 Shift-JIS `0x81xx`/`0x82xx` 符号。需在 `strs[:u8]` 中将 `乧`（`0x8163`）→ `…`、`丂`（`0x8140`）→ `\u3000`、`乮`/`乯` → `（`/`）`，并将制作人员名单（`ENDROLLN`/`ENDROLLS`）中的全角英文乱码还原（严禁修改 `strs[u8:]` 标签表以及 `;` 注释或资源 ID）。
3. **手机端自动换行重排**：
   - **正篇对话**：合并连续 `0x01` 行并去除续行前导 `\u3000`，仅在引号对白边界（`」`/`』` 结尾或 `「`/`『` 开头）保留 `\n`，交由手机 CSS 自适应屏幕宽度折行。
   - **魔物/词典档案（`MON_DIC`）**：按空行与短句末尾标点（`。！？…」』`）合并分段为 `\n\n`。
4. **音频双编码别名表**：
   - 在 `asset_map.json` 中为 `se` 与 `cv` 同时建立 CP932 与 GBK 别名（包含 `SE_M*` → `SE_*` 及 `◆` 后缀变体），避免汉化脚本里的日文乱码语音/音效名静音。

## 阶段 2：Android WebView + Canvas2D 运行时与原著 UI 还原

1. **Android 容器与 Gradle 配置**：
   - 在 `MainActivity` 中通过 `WebViewClient.shouldInterceptRequest` 将 `assets/game/` 挂载到虚拟 HTTPS 域名（如 `https://game.local/index.html`），确保离线 `fetch()`、`Audio` 与 `localStorage` 正常生效。
   - 开启 `setMediaPlaybackRequiresUserGesture(false)`、`FLAG_KEEP_SCREEN_ON`、沉浸式全屏与横屏锁定（`sensorLandscape`）。
   - 在 `build.gradle` 中配置 `noCompress += ["webp", "opus", "ogg", "jpg"]`（允许 `.json` 压缩以大幅缩小体积），并在 `gradle.properties` 设置 `org.gradle.jvmargs=-Xmx8192m` 以支撑 GB 级全量资源打包。
2. **渲染器与虚拟机核心精度**：
   - **`#` 复合图名优先走合图规则**：对于 `#` 开头的图名，必须先匹配 `__EXPLICIT__` 与 `_SPRSET`/`_BGSET`（`body + face + parts`），再兜底裸图名 `assetMap.img[key]`，防止 `#...0000...` CG 因与局部头部文件名冲突而出现「只有头没有身体」。
   - **CG 统一缩放平移（`0x63`）**：`setBg()` 不可清除 `bgZoom`；需通过统一的 `ctx.scale` + `ctx.translate` 对 CG 的**全部图层**一起缩放平移。
   - **对话框双行对齐**：`#speaker-name` 必须保留固定行高占位（`flex: 0 0 22%` + 空人名时用 `visibility: hidden` 而非 `display: none`），保证无说话人的旁白也固定从第二行对齐。
3. **原著素材像素级 UI 还原**：
   - 直接复用原版 UI 底图（`TITLE_OFF`/`ON`、`EXTRA_OFF`/`ON`、`SYS_CGV1`/`2`、`CP01`/`CP01_ONM`、`SYS_MP_BASE`、`SYS_CFG1`/`3`、`SYS_SV1`、`SYS_LD1`、`SYS_BL_BASE`）。
   - 使用 Python（`PIL` + `numpy`）对常亮图与高亮图做像素差分，测量按钮与热区的精确 `%` 坐标（相对于 `1280×720`），配合 `clip-path` 实现原汁原味的高亮与透明点击区。
   - **CSS 布局坑**：内部使用百分比绝对定位子元素的容器（如 `#cg-grid`、`#scene-routes-layer`）必须设置 `position: absolute; inset: 0;`，切勿设为 `position: relative` 导致高度塌陷为 0。
   - 添加与游戏暗金酒红风格一致的启动致谢界面（自动淡出 + 轻触跳过，同时可作为手势解锁标题界面 BGM）。

## 阶段 3：交付前强制全量自动化自检

严禁仅靠人工点测几个画面就交付 APK。打包最终版前，必须使用原版资源运行 [self-audit-checklist.md](./references/self-audit-checklist.md) 中的自动化脚本验证：
- 全部脚本 **0 未处理核心指令**；
- Node.js 自动化跑通**全量回想场景（如 468 个）与主线分歧**（0 卡死、0 落入主线、0 缺脚本弹窗、0 意外黑屏）；
- **全部立绘与 CG 差分（如 5,238 组）** 0 缺层、0 头部坐标越界；
- **全部 BGM / SE / CV 调用** 0 缺失、**全库乱码计数为 0**。

## 阶段 4：两阶段打包与签名发布

1. **阶段 1（极速序章测试包）**：仅导出序章脚本与全部图鉴/画廊缩略图（~35 MB，10 秒级构建），快速迭代文字排版、对话框与 UI 还原度。
2. **阶段 2（全量高音质全语音包）**：
   - 使用 `ProcessPoolExecutor` 全量导出（`--full`），任务按 `(archive, offset)` 排序顺序读取磁盘，图片/语音按每 1,000 个分片目录存放（`img/00/..`、`cv/00/..`），通过 `.tmp.<ext>` + `os.replace()` 原子写入支持断点续传。
   - 图片转 WebP（`quality=82`/`80`）、BGM 转 64k Opus、语音转 32k 单声道 Opus（3 万+ 资源可控制在 ~1.3 GB，稳妥低于 Android 2 GB 兼容性红线）。
   - 使用 `robocopy /MIR /MT:16` 极速同步资源（退出码 `< 8` 视为成功），Gradle `assembleRelease` 编译后必须经 `apksigner verify --verbose`（v2 签名）验证。
   - 保持相同 `applicationId` 与签名密钥并递增 `versionCode`，确保用户可直接覆盖安装并完整保留 `localStorage` 存档。
