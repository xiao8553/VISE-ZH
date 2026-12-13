# VISE 0.5.0 — 简体中文界面（社区汉化）

VISE（VI Script Extender）是 GTA VI 单机故事模式的模组加载器与内置修改器，作者 letilav0，MIT 许可。本仓库提供 0.5.0 的简体中文界面，非官方，与作者无隶属关系。上游：[letilav0/VISE](https://github.com/letilav0/VISE)。

A Simplified Chinese UI pack for VISE 0.5.0 — a locale file plus a translated example script. No rebuild required.

## 和 0.4.0 那版有什么不同

0.4.0 当时要改源码、重编译 `vise-menu.asi`。**0.5.0 不用了**：官方二进制已内置中文表，并且支持 `plugins\locales\*.json` 外部语言包覆盖。所以这一版只发一个 JSON 文件，升级 VISE 时中文不会丢，也不用再跟着官方版本重编译。

| | 0.4.0 汉化 | 0.5.0 汉化（本仓库） |
| --- | --- | --- |
| 交付物 | 改过源码的 `vise-menu.asi` | `locales\zh-CN.json` |
| 装法 | 覆盖插件二进制 | 丢一个文件进目录 |
| 官方升级 | 中文全丢，要重做 | 保留，覆盖层照旧生效 |
| 词条数 | 约 1,100 | 2,104 |

## v0.5.1 这版加了什么

| 批次 | 条数 | 内容 |
| --- | --- | --- |
| 刷任意 NPC 当保镖 | +70 | 进入页、快速选择、全部 NPC、9 个分类页的标题／搜索／筛选提示、分类名、`Custom Name / 0xHash`、`VALID / N/A / SPAWN` 徽标 |
| trainer.cpp 全量清扫 | +394 | 长说明句、章节标题（衣柜与模型更换器／任务重玩 / 关卡启动器／视觉特效 / 后处理）、加钱扣钱与转账、灯光组、属性等级、HUD 遥测标签 |
| 路径/引号类 | +14 | 含 `%LOCALAPPDATA%\VISE\*.json` 的说明句，按运行时真实字符建键 |

原生函数名、十六进制哈希、`%s / %.1f` 占位符在译文里原样保留，不做"翻译"。

## 词条是怎么来的

不是靠内置表凑数。从上游 `v0.5.0` 源码里逐条抽取真实界面字面量（`trainer.cpp`、`scarlett_runtime.cpp`、`menu_ui.cpp`、设置与脚本管理器等 8 个文件），共 1,346 条；v0.5.1 再把抽取范围扩到全部 `.cpp/.hpp`（剔除服装／场景／地点／载具目录等数据文件），补出 408 条。减去内置中文表已覆盖的、再减去车/枪/衣服/人名等游戏数据名，其余全部翻译，最终 2,104 条。

## 安装

1. 退出游戏。
2. 把 `locales\zh-CN.json` 放到 `Larp\bin\plugins\locales\`（和 `vise-menu.asi` 同级目录下的 `locales` 文件夹，没有就新建）。
3. 进游戏按 **F4** → **设置** → **界面语言** → 选「简体中文」→ **重新加载语言文件**。不用重启游戏。

想回退：删掉 `zh-CN.json`，语言切回 English 即可。

## 附带：进站整备脚本中文版

`examples\auto_pitstop_hud.luau` 是官方示例脚本的中文版（菜单标题、6 个条目名与说明、HUD 卡片、状态徽标、弹窗提示全中文）。放进 `Larp\bin\scripts\examples\`，然后在菜单里「刷新示例 / 重载脚本」即可。

## 覆盖范围

- 主菜单、全部子页标题与说明、开关状态（开/关）、搜索提示、面包屑、底部按键提示
- 保镖／伙伴、玩家与主角、通缉与犯罪档案、载具、武器、物件生成器、传送、相机与自由视角、世界与时间、Luau 脚本、扩展菜单、电台、配装预设、设置（全部条目）
- 状态徽标与通知：已刷出 / 已治疗 / 已解散 / 已保存 / 失败原因等

## 已知限制（说清楚，不装完美）

1. **带数字的动态标题翻不到**：菜单里 `BODYGUARDS (12)`、`Active: xxx`、`Spawned bodyguard: xxx` 这类是「英文前缀 + 运行时变量」拼出来的字符串，插件按整串精确匹配查表，语言包机制上无法命中，会继续显示英文。已向上游提 PR [letilav0/VISE#256](https://github.com/letilav0/VISE/pull/256) 在翻译函数里加「静态前缀 + 运行时值」回退，合并后这类标签即可随语言包翻译。
2. **游戏数据名保持英文**：车型、枪名、服装名、人物/模型名、场景名、任务名、地点名，共 128 条。一是官方没中文，二是改了会和游戏内文本对不上。
3. 极少数长说明句在窄菜单里会折行。

## 兼容性

- VISE 0.5.0（2026-12-12 官方 bundle，`VISE-Runner-Bundle-0.5.0-windows-x64.zip`）
- 游戏：GTA VI Xbox Series 版 1.0.2.1，经 LarpCity（larp 1.3.x）在 PC 上运行
- 只改界面文本，不触碰游戏文件

## 许可与署名

- 上游 VISE by letilav0，MIT。本仓库保留 LICENSE 原文与版权声明。
- 汉化词表与脚本译文：社区贡献，同样以 MIT 发布。
- 与 Rockstar Games / Take-Two 无关，仓库不含任何游戏文件。

## 历史版本

0.4.0 那套（改源码重编译的 `vise-menu.asi`）已归档为只读仓库 [xiao8553/VISE-ZH-0.4.0](https://github.com/xiao8553/VISE-ZH-0.4.0)，仅作历史存档。新装请用本仓库的 0.5.0 语言包。