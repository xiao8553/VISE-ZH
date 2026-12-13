# 改动清单（相对上游 VISE 0.5.0）

基线：`https://github.com/letilav0/VISE` 标签 `v0.5.0`。
本版**不改任何二进制、不重编译**，只发外部语言包与一份脚本译文。

## 1. 交付物

| 文件 | 说明 |
| --- | --- |
| `locales/zh-CN.json` | 语言包，2,104 条，UTF-8 无 BOM，194,517 B |
| `examples/auto_pitstop_hud.luau` | 官方示例脚本中文版 |
| `README.md` | 安装与限制说明 |
| `LICENSE` | 上游 MIT 原文 |

## 2. 版本沿革

| 版本 | 条目 | 内容 |
| --- | --- | --- |
| v0.5.0 | 1,626 | 首版：抽取 1,346 条界面字面量，翻译后与内置 649 条合并 |
| v0.5.1 | 2,104 | 补「刷任意 NPC 当保镖」整条链路；再把 `trainer.cpp` 里剩余的长说明句、章节标题、灯光组、账户、等级、HUD 遥测标签全部翻译 |

v0.5.1 相对 v0.5.0 新增 478 条：

1. **刷任意 NPC 链路（70 条）**：`SPAWN ANY NPC AS BODYGUARD (2319)`、`ALL BODYGUARD NPCS (2319)  [/ SEARCH]`、`BODYGUARD QUICK PICKS (22)`、9 个分类页标题/搜索/筛选提示、9 个分类名、`Custom Name / 0xHash`、徽标 `VALID / N/A / SPAWN`（可用／不可用／刷出）。NPC 模型名一律保留英文。
2. **全量清扫（394 条）**：主说明句（如「通过 PED::SET_PED_MAX_HEALTH (0xB0CBE62C0A09C873) 调整主角最大生命 [100..2000] 并同步回满。」）、章节标题（衣柜与模型更换器／任务重玩 / 关卡启动器／视觉特效 / 后处理）、加钱扣钱与转账、灯光组、属性等级、喷漆预设说明、`Time Scale: %.2fx` 等 HUD 标签。
3. **转义/路径类（14 条）**：含 `%LOCALAPPDATA%\VISE\*.json` 路径与引号的说明句，按运行时真实字符（单反斜杠、半角引号）建键。

## 3. 词条来源与统计

1. 从 `v0.5.0` 源码抽取界面字面量（`trainer.cpp`、`scarlett_runtime.cpp`、`menu_ui.cpp`、`menu_settings.hpp`、`plugin_menu_registry.hpp`、`luau_script_manager.hpp`、`saved_locations.hpp`、`vehicle_favorites.hpp`），去重后 1,346 条。
2. 第二轮扩到全部 `.cpp/.hpp`（剔除服装／场景／地点／载具目录等数据文件），再得 650 条候选，剔除拼接片段后 530 条，翻译 408 条。
3. 与官方 `builtin_zh_cn_table()` 比对，已覆盖者跳过。
4. 排除武器/载具/服装/行人/地点等游戏数据名，其余逐条翻译，最终 2,104 条。

## 4. 语言包加载机制

- 目录：`plugins\locales\`（与 `vise-menu.asi` 同级的 `locales` 文件夹；源码里是 `resolve_default_locales_dir()` → 模块目录下 `locales`）。
- 文件名即语言代码，`zh-CN.json` 会作为 `zh-CN` 语言的覆盖层；`_name` 字段是语言列表里的显示名。
- 覆盖层优先级高于内置表，缺失的键回落到内置中文，再回落到英文原文。因此官方升级 0.5.x 时这个包依然有效。

## 5. 脚本译文

`auto_pitstop_hud.luau` 只改字符串字面量，逻辑一行未动：

- 菜单标题：`进站整备与遥测`
- 条目：自动修复 / 速度单位：英里每时 / 显示进站整备 HUD / 一键进站整备 / 出站加速 / 重置极速记录
- HUD：`极速 …  |  进站次数 …  |  引擎 …  车身 …  脏污 …`
- 徽标：待机 / 离线 / 步行中 / 引擎熄火 / 自动 / 手动
- 全部弹窗提示改为中文

## 6. 没有改的

- 任何游戏文件（exe / rpf）
- 任何 VISE 二进制（`vise_core.dll`、`vise-menu.asi`、`ViceHook.dll` 等全部用官方 bundle 原样）
- 游戏内数据名（车型、枪名、服装、人物、模型、地点、主题）

## 7. 仍然显示英文的 128 条

全部是「按规则不该翻」或「机制上翻不到」的：

| 类别 | 条数 | 举例 |
| --- | --- | --- |
| 场景/动画名 | 37 | `Dance: Stage Twerk`、`Sit: Park Bench` |
| 任务名 | 12 | `Dubious Provenance (Chase)`、`The End of the Road (Finale)` |
| 武器/载具等专名 | 68 | `Vom Feuer VF-G1`、`Wortham W-22` |
| 物件/动物名 | 6 | `Two-Headed Alligator`、`White-Tailed Deer` |
| 运行时拼接串 | 5 | `hdg=%.1fdeg…`、`Vehicle spawn rejected (status=` |

## 8. 已知限制

- 运行时拼接的字符串（`BODYGUARDS (12)`、`Active: xxx`、`Spawned bodyguard: xxx`）按整串精确匹配，语言包无法命中。已向上游提交 PR [letilav0/VISE#256](https://github.com/letilav0/VISE/pull/256) 增加「静态前缀 + 运行时值」回退，合并后这类标签即可随语言包翻译。
- 带固定数字的标题（如 `(2319)`、`(111)`）按当前目录数量写成整串条目；若上游改动行人库数量，需要重新生成。
- 长说明句在窄菜单里可能折行。