# galgame-android-port

用于将 **PC Windows 平台 Galgame / 视觉小说**（含 MED/MDE 及自定义引擎作品）移植为独立签名 **原生安卓 APK** 的 Antigravity Skill。

## 核心能力

- **零第三方模拟器**：基于 Android 原生 `WebView` + `Canvas2D` 构建独立引擎，内置虚拟 HTTPS 离线资源服务与 `localStorage` 持久化存档。
- **MED / MDE 引擎全链路支持**：涵盖 `MDE0` 脚本反编译与标签表导出、`MDE1`/`MDE8` (`YB`) 图像解码、`MDE6` (`WADY`) 与 `DXA v4` 音频提取与 Opus 高音质转码。
- **汉化文本与排版优化**：自动清洗残留 Shift-JIS 乱码，并对 PC 硬折行的对白与图鉴文本按手机屏幕自适应重排。
- **原著 UI 像素级还原**：复用原版游戏底图、按钮高亮与字体配色，并通过像素差分精确定位热区与透明按钮。
- **交付前强制全量自动化自检**：内置覆盖全部脚本、回想场景、CG 差分、合图碰撞、语音/音效别名与乱码清零的自动化校验清单。

## 目录结构

```text
galgame-android-port/
├── SKILL.md                           # 端到端移植主流程手册
└── references/
    ├── med-engine-spec.md             # MED/MDE 封包格式与操作码规范
    └── self-audit-checklist.md        # 交付前强制全量自动化自检清单
```

## 安装使用

将本仓库克隆至 Antigravity 全局技能目录即可在所有项目中自动生效：

```bash
git clone https://github.com/chengfa2333/galgame-android-port-skill.git ~/.gemini/config/skills/galgame-android-port
```
