# MED / MDE 视觉小说引擎技术规范

基于 MED/MDE 引擎作品（如 *Monster Park 2* / `MONPA2.EXE` / `MONPA2_chs.exe`）逆向验证沉淀的技术参考。

## 1. 封包与资源格式

| 封包文件 | 文件头 | 内容与解码方式 |
| :--- | :--- | :--- |
| `md_scr.med` / 汉化 exe 内嵌 `SCR3` | `MDE0` | 编译后脚本（索引表含脚本名 + `u32` unk + `u32` size + `u32` offset）。载荷按 14 字节密钥 `878b959f929792ba97929f94978d` 逐字节减法模 256 解密。 |
| `md_gra*.med`、`md_jpg.med` | `MDE1` / `MDE8` | 图像资源。`YB` 头为自定义 LZSS + 可选 RLE（`flags & 0x40`）+ 3/4-bpp BGRA 通道排列（解码需分配 `target + 0x2000` 溢出缓冲）；`FF D8 FF E0` 为标准 JPEG。 |
| `md_bgm.med` | `MDE6` | BGM 音轨（`WADY` ADPCM/PCM → WAV → 转码 64k Opus）。 |
| `md_se*.med`、`md_cv*.med` | `DXA` (v4) | 12 字节循环异或混淆的 Ogg Vorbis 音频。SE 保留原 Ogg；CV 转码为 32k 单声道 Opus（`-c:a libopus -ac 1 -b:a 32k`）。 |

## 2. 编译脚本二进制结构（`MDE0` 单条记录）

16 字节文件头：`<IIHHI` → `(plen, bclen, u8, u10, u12)`
1. `bc = dec[:bclen]`：变长字节码指令流 `[u16 ln][u8 ilen][u8 op][args(ilen-1)]`，末尾以 `0x00` 结束。
2. `labels = u16[u10]`（位于 `dec[bclen : bclen + u10*2]`）：对应 `bc` 中的字节偏移。
3. `strs`（位于 `dec[bclen + u10*2 :]` 按 `\x00` 分割）：
   - `strs[:u8]`：正文对话、注释、资源名；
   - `strs[u8 : u8 + u10]`：与 `labels[0..u10]` 一一对应的**精确标签名**。导出时务必生成 `label_map = {nm.upper(): off for nm, off in zip(strs[u8:u8+u10], labels)}`。

## 3. 已验证操作码与核心避坑细节

### 文本、选项与控制流
- `0x01 [u16 sid]`：对话文本行（持续拼接直至遇到 `0x04`/`0x05`；忽略 `;` 注释与纯空白行）。
- `0x00`、`0x02`、`0x03`、`0x07`：行尾 / 注释 / 空操作 / 标记。
- `0x04`、`0x05`：**分页并等待点击**。若 `currentText` 为空则隐藏对话框，否则渲染说话人与正文并暂停等待。
- `0x0d [u16 sid]`：设置说话人名称。
- `0x06 [expr]`：变量赋值（`0xc000+` 为全局标记，`0xcf09` 为运行模式：`0` = 正常剧情，`2` = 回想/Scene Gallery 模式）。
- `0x1d [expr]`：`IF` 条件分支：
  - 若下一条指令为 `0x08 [u8 flag, u16 end_off]`：条件为假时直接跳至 `end_off`；为真时跳过 `0x08` 进入代码块。
  - 否则为单行 `IF`：条件为假时跳过与下一条指令同源码行号 `ln` 的所有指令（若其后紧跟 `0x08` 且首字节 `=== 1`，一并跳至其 `end_off`）。
- `0x1e`：`ELSE`。若下一条为 `0x08` 且上一条 `IF` 为真，跳至 `end_off`；否则跳过 `0x08` 进入 `ELSE` 块。
- `0x08`、`0x09`：代码块 `{` / `}` 标记。**严禁**在 `0x09` 处向后跳转！
- `0x21 [u16 unk, u8 cnt, u16 opt_off[cnt], u16 end_off]`：**交互选项头**（位于各 `0x0a` 选项之前）。每个 `opt_off` 指向对应 `0x0a [u16 sid, expr...]`，选项正文从 `idx + 1` 开始；分支执行完毕顺序遇到下一个 `0x0a` 时需跳至 `end_off`。
- `0x2a [u8 cnt, u16 opt_off[cnt], u16 end_off]`：**条件分发器**（如 `CHECK` 路线调度），跳至首个条件为真的 `0x0a` 分支。
- `0x2f`：女主角路线选择界面（设置 `V204`=`0x00cc` 为 `1..3` 并递增 `0x00c9..0x00cb`）。
- `0x1a [u8, u16 sid]`：`JMP` 跳转脚本（支持 `SCRIPT:LABEL`；若目标以 `END` 结尾且不在 `scripts_index` 中，则干净结束当前流程而非报错）。
- `0x1b [u16 sid]`：`CALL` 调用子脚本（支持 `SCRIPT:LABEL`，压入返回栈）。
- `0x1c [u16 sid]`：`GO` 跳转脚本内标签（优先查 `script.label_map`，再查 `scripts_index`）。
- `0x1f`：**`RETURN`**（弹出 `callStack` 或结束返回标题/回想界面——**不是** `IF` 结束符！）。
- `0x20`：**`WIN_CLOSE`**（隐藏对话框并清空文本——**不是** `RETURN`！）。
- `0x2c [u16 sid]`：设置章节标题。`0x31`：返回标题。

### 表达式求值（`0x06`、`0x1d`、`0x0a`）
- `0xeb <u8>`：立即数；`0xee..0xf4`：`+ - * / % & |`；`0xf5..0xfa`：`== / =`、`!=`、`<`、`>`、`<=`、`>=`。
- **关键坑点**：脚本有时会用连续两个 `0xf5`（`f5 f5`）表示 `==`，解析时需对连续 `0xf5` 去重；`0xfb`/`0xfc` 为 `&&`/`||`；`0xff` 结束。

### 图像、音频与特殊指令
- `0x10`、`0x11 [u8, u16 sid]`：切换背景/CG（`S000`/`SGGG`/`SG00`/`SGG0`/`SGG8` 等为 MED 17 进制 RGB 纯色码）。`setBg()` **不能**重置 `bgZoom`。
- `0x12 [u8, u8 cnt, u16 sids...]`：设置多立绘。`cnt === 0` 清空立绘；`sid === 0xffff` 保留空槽位间距。
- `0x13`：清空立绘。`0x47 [u8, u16 sid]`：设置左下角头像（`0xffff` 清除）。
- `0x63 [u16 scalePermille, u16 unk, u16 cx, u16 cy]`：**CG 缩放/平移**。`scalePermille === 0` 重置缩放；否则以 `(cx, cy)` 为中心对 CG 全部图层统一缩放。
- `0x38 [u8, u16 sid]`：全屏色调/闪烁（`OFF` 清除；`SGGGG` 为白光高潮闪烁、`SG00G` 为红光）。若紧接 `0x38 OFF`，需停留 ~90ms 再清除。
- `0x50`、`0x51`、`0x52`：数值型立绘/镜头位移动画——**切勿**将参数当成字符串 ID 或删除立绘！
- `0x5f`：解锁魔物图鉴编号（整数 ID）——**不是**切背景！
- `0x60`：标记 CG 画廊组（`C_xxxx` / `0xffff`）——**不是**切背景！
- `0x14 [u16 sid]`：播放语音（兼容 `cv` 与 `se` 中的 `SE_M*` 怪物声效）。
- `0x15 [u16 sid]`：单次音效。`0x16 [u16 sid]`：循环音效（**关键坑点**：`sid === 0xffff` 或 `'OFF'` 表示**停止**循环音效！）。
- `0x17`：停止循环音效。`0x19 [u16 tid]`：播放 BGM。

## 4. 合图规则与附加模式
- `_SPRSET` / `_BGSET`：解析 `PREFIX`、`BODY`、`FACE`、`PARTS` 与 `#EXPLICIT` 块。解析 `#NAME` 时务必先走 `#` 复合规则再兜底裸图名，防止 `#EA04A0000A0` 等 18 组同名碰撞 CG 丢失身体底图。
- `_VIEW`：5 页 × 20 格 = 100 槽位（含 5,238 个 CG 差分）。
- `SELTREE`：10 条路线节点 `(id, x, y, title, bg, chapters[])`，展开共 468 个回想场景。
- `MON_DIC`：39 条魔物图鉴（`:001`..`:039`）。
