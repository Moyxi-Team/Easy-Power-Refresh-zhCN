# 电源刷新（Easy Power Refresh）· 简体中文分支

> 本仓库是上游 [ONElua/Easy-Power-Refresh](https://github.com/ONElua/Easy-Power-Refresh) 的**下游汉化分支**，默认分支 `main`。
> 菜单、弹窗、提示全部译为简体中文，内置 CJK 字库解决中文显示；功能与上游一致，自带可直接安装的成品 VPK。

## 一、这个软件做什么

PS Vita / PSTV 上的电源与系统维护小工具，常用功能：

| 功能 | 说明 |
|---|---|
| 更新数据库（Update DB） | 刷新 LiveArea 气泡，不丢失文件夹分类布局；对 PSM 游戏有用。刷新后自动重启 |
| 重载 taiHEN 配置 | 重新加载 `config.txt` |
| USB 连接模式 | 在 SD2Vita / 记忆卡 / 游戏卡之间切换 USB 连接 |
| NoNpDrm 游戏 | 扫描已安装的 NoNpDrm 游戏 |
| 导出多媒体文件 | 把 `ux0:Multimedia` 里的音乐/图片/视频导出到系统对应目录 |
| 重启 / 关机 | 快捷电源操作 |

## 二、与上游的区别

| 项目 | 上游原版 | 本中文分支 |
|---|---|---|
| 界面语言 | 英文 | 菜单/弹窗/提示 35 条全部简体中文 |
| 中文显示 | 不支持 | 内置完整中文字库：PGF 主字库 + `font.ttf`（20909 汉字完整子集）兜底 |
| 字体加载 | 系统默认 PVF | 换用新版 OneLua eboot（3.35 MB）+ `script.lua` 在所有 `dofile` 之后用**相对路径** `font.load("onefont.pgf")` 注入完整 DFHeiW5-A 简中 PGF；已实测 `app0:/` 前缀在 OneLua 中无效 |
| 功能逻辑 | — | 完全不变，仅汉化与字体/eboot 修复 |

## 三、安装

1. 已破解的 PS Vita / PSTV，装 VitaShell，有 HENkaku / Enso 环境。
2. 下载仓库根目录 `EasyPowerRefresh_v2.01（电源刷新_更新数据库_简体中文汉化版）.vpk`（或 Release 附件）。
3. 用 VitaShell 的 USB/FTP 把 VPK 拷进机器，任意目录。
4. VitaShell 中选中 VPK → 叉键 → 安装。
5. 回 LiveArea 打开新气泡。旧版直接覆盖安装即可。

## 四、按键

| 按键 | 作用 |
|---|---|
| 十字键 / 左摇杆 | 上下移动选中项 |
| 叉键（X） | 执行选中功能 / 确认弹窗 |
| 圆圈键（O） | 退出 |
| 三角键（△） / 方块键（□） | USB 模式等场景的额外选项 |

## 五、注意事项

- **「更新数据库」不会清空你的气泡分类布局**（不重建 `iconlayout`）；刷新后主机会重启。
- 需要 **Unsafe 模式**（`os.access()==0` 会提示并退出）。
- 自动更新会连上游服务器：如果更新覆盖了汉化文件，请重新安装本中文版 VPK。
- 本分支只做界面汉化，不改任何系统数据库结构。

## 六、来源与许可

- 上游：https://github.com/ONElua/Easy-Power-Refresh （release 2.01）
- 上游许可：Creative Commons Attribution-ShareAlike 4.0（CC BY-SA 4.0）
- 汉化内容：`system/lang/english_us.txt` 全量翻译 + 内置中文字体 + 字体加载适配，详见 [汉化说明.md](汉化说明.md)。
- 本仓库沿用上游 CC BY-SA 4.0 许可。

## 七、文件说明

- `EasyPowerRefresh_v2.01（电源刷新_更新数据库_简体中文汉化版）.vpk` — 成品，直接安装
- `汉化说明.md` — 汉化范围、字体方案、构建方法
- `汉化源码/script.lua` — 汉化版主脚本与字体注入源码
- `汉化源码/system/lang/english_us.txt` — 35 条简体中文语言文件

## 八、源码

- 上游源码：https://github.com/ONElua/Easy-Power-Refresh
- 本汉化分支源码：本仓库 `汉化源码/` 目录（`script.lua`、`system/lang/english_us.txt`），可直接比对上游改造点。

## 九、增量刷新说明

「更新数据库 / Update DB」是**增量刷新**：只扫描并补登新增/变更的应用，保留 `iconlayout.ini`、文件夹分类与气泡顺序；不像 VitaShell/工具箱的「重建数据库」那样清空布局重来。装了多个 NoNpDrm 游戏时，用它刷新可显著减少等待时间。
