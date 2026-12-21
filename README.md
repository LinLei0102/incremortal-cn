# Incremortal 简体中文汉化

> 游戏原名 **Incremortal** v0.3.4 by **Sam** — 魔法主题增量 RPG（学院 / 三幕 / 轮回重生）
> 原作：https://incremortal-dev-sam.itch.io/incremortal

本仓库提供游戏的**简体中文补丁构建**：Windows 原生 exe、网页版离线包、以及在线试玩（GitHub Pages）。
游戏素材版权归原作者 Sam 所有；本仓库仅用于中文玩家的本地化体验，请支持原作。

## Windows 原生 exe（推荐）

下载 Releases 里的 **`Incremortal-CN-v1.1-win64.zip`**（约 98 MB），解压后双击 `Incremortal-CN.exe` 即可玩。
**单文件 exe，游戏数据已内嵌，无需安装、无需联网、无需 Python / 浏览器。**

- 系统要求：Windows 10/11 64 位，显卡支持 OpenGL
- 存档位置：`%APPDATA%\Godot\app_userdata\Incremortal\`（与网页版 localStorage 不互通）
- 运行时 Godot 4.7.2，游戏数据由原版 4.6.1 构建打补丁而来，已验证兼容

## 在线游玩

启用 GitHub Pages 后访问：https://LinLei0102.github.io/incremortal-cn/

首次加载需下载约 66 MB 的 index.pck，请等进度条走完。

## 离线包（无需联网游玩）

不想在线玩、或想留一份本地存档？下载 Releases 里的 **`Incremortal-CN-v1-offline.zip`**（约 63 MB）：

1. 解压到任意目录（建议纯英文路径）
2. 双击 **`启动游戏.bat`**（或 `START.bat`）—— 脚本自动开本地服务器并用浏览器打开游戏
3. 玩完关掉标题为 `Incremortal CN Server` 的黑窗口即可

**免安装**：启动脚本会依次尝试 Python → py → Node.js → PowerShell，
Windows 10/11 自带 PowerShell，所以即使什么都没装也能玩。macOS/Linux 用 `bash 启动游戏.sh`。

> 说明：Godot 网页版用 fetch 读取 `index.pck`，浏览器不允许 `file://` 直读，
> 所以必须经 `http://127.0.0.1`。离线包已把这一步封装进启动脚本，端口自动分配。

## 汉化范围

| 项 | 数量 |
|---|---|
| 去重词条 | 5,102 → 译出 5,101 |
| 实际替换 | 5,794 处，涉及 130 个脚本 |
| 覆盖内容 | 全部界面、任务/物品/法术/地点名、图鉴与帮助长文、剧情文本、工具提示、加载台词 |

中文使用缝合像素字体 Fusion Pixel（12px proportional zh_hans，OFL 许可，见 FUSION_PIXEL_OFL.txt），
以运行时动态加载方式接入，与游戏原有 Alegreya 字体组成 fallback 链。

## 技术实现

1. 游戏为 Godot 4.6.1 导出，网页版全部资源在 index.pck（格式 v3：目录在尾部，偏移相对 file_base）。
2. .gdc 是 GDSC + zstd 压缩字节码，用 GDRE Tools 反编译成 .gd。
3. 翻译后重新编译 .gdc（字节码 101 / 4.5.0 定义，与原版 header 一致），再用 --pck-patch 写回 pck。
4. 字体不能走 Godot 导入系统：TTF 以 res://fusion_cjk.dat 塞进包内，启动时 FontFile.load_dynamic_font() 读取并挂到主题 fallback。
5. 场景静态文本（.tscn 的 text=）运行时读的是 .scn 二进制，改用代码在 _ready 覆盖。

### 翻译时的四道防崩规则

GDScript 里字符串既可能是显示文本，也可能是标识符。踩过三个坑后固化为规则：

- **词法级替换**：只在完整字符串字面量上替换（避免 "fight" and "fight:" 这类跨字面量误替换）
- **全大写标识符不翻**："TASKS"、"ITEMS"、"TASKS:" 是 get_script_constant_map() 的键，翻了所有数据表会变空
- **& 前缀的 StringName 不翻**，**meta / 信号 / 节点路径上下文不翻**：set_meta("earned") 之类只接受 ASCII 标识符
- **逐行自检**：替换后重扫该行，引号不平衡即回滚

## 本地运行

    python -m http.server 8099
    # 打开 http://127.0.0.1:8099/

## 已知取舍

- 游戏名 Incremortal、图标内嵌数字、纯格式串保留英文
- 像素字体在 13–20px 字号下按整数倍缩放，个别处偏小或偏糊属字体特性
