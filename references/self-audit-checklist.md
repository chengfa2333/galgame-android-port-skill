# 交付前强制全量自动化自检清单

在编译最终交付版 APK 前，必须直接在本地已编译的 `full_assets/data` 上运行自动化脚本（Python + Node.js）完成以下 5 项全量校验，避免让用户人工逐个排查。

## 1. 操作码与控制流覆盖校验（Python）
扫描 `scripts_index.json` 中所有非配置剧情脚本：
- 确认主流程/画面/音频路径上 **0 个未处理操作码**；
- 确认所有 `0x1a` / `0x1b` / `0x1c` 跳转目标均能在 `scripts_index` 或对应脚本 `label_map` 中解析（少数原版残留的 `*END` 途中结局由虚拟机优雅收尾）。

## 2. 全量回想场景与主线全流程模拟干跑（Node.js）
在 Node.js 中预加载全部脚本 JSON，并将 `global.setTimeout` 替换为 `setImmediate` 以实现秒级/十秒级全量跑测：
1. **主线序章与路线分歧回归**：
   - 以 `replayMode = false` 启动 `AA01XX` → 确认第一章标题为 `新娘之村`，完整经过 `AA01XX → AA08XX → CHECK`，分别选择三条女主角路线（`斯卡雷特` / `玛丽` / `莉安`）均准确进入 `SC01XX` / `MA01XX` / `RE01XX`，且无任何错误提示。
2. **全部回想场景（如 468 个）逐一试跑**：
   - 对每个 `(sc.script, sc.label)` 以 `replayMode = true` 启动并自动推进至结束，逐一断言：
     - `returnedTo === 'SCENE_GALLERY'`（严禁返回 `'TITLE'` 或落入下一章主线）；
     - `pages > 0`（严禁开场直接命中 `cf09 == 2` 菜单退出）；
     - `toasts.length === 0`（0 次「未找到脚本」报错）；
     - `badBg.length === 0` 且 `badSpr.length === 0`；
     - 若某回想场景在首句对话前没有任何 `0x10`/`0x11` 背景且页数 `>= 4`（如 `SC07XX:SC073B`、`SC18XX:SC183B`），确认虚拟机已自动向前回溯最近有效 `BG*` 补全背景。

## 3. 立绘、CG 合图与画廊全量校验（Python + Node.js）
- **CG Gallery**：遍历全部分页共 5,238 个差分，确认 `0` 缺失；
- **同名碰撞检查**：扫描全部脚本中 `#` 开头的复合图名，确认即使与局部头/面部底图重名（如 `#EA04A0000A0`），也必须解析为「身体 + 头部」双层；
- **图层坐标合理性**：校验 `_SPRSET` 中所有面部/部件偏移 `(dx, dy)` 均未超出对应身体图层尺寸。

## 4. 音频完整性与文本乱码清零校验（Python）
- **音频覆盖**：扫描全部 `0x14`（CV）、`0x15`/`0x16`（SE）、`0x19`（BGM）调用，确认在 `asset_map.json`（含 `cv || se` 与 CP932↔GBK 别名）中全数命中，且 `0x16 (0xffff)` 正确停止循环音效；
- **乱码清零**：扫描全部脚本的 `0x01`/`0x0d`/`0x0a`/`0x2c` 文本以及 `scene_tree.json`、`monster_dic.json`、`chapters.json`，确认 `乧`、`丂`、`乮`、`乯` 及制作人员名单全角英文乱码计数为 **0**。

## 5. 原著 UI 像素对齐与 APK 签名验证
- **UI 几何校验**：通过原版底图与高亮图像素差分核对热区与覆盖框位置，确保按钮文字单行不裁切、百分比定位网格（`#cg-grid`、`#scene-routes-layer`）使用 `position: absolute; inset: 0;`；
- **资源文件校验**：确认 `asset_map.json` 引用的所有文件均存在于磁盘且大小 `> 0`，总包体积控制在 Android 2 GB 限制以内；
- **签名校验**：`apksigner.bat verify --verbose` 必须输出 `Verifies` 且 `Verified using v2 scheme (APK Signature Scheme v2): true`。
