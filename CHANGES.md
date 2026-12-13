# 改动清单（相对上游 VISE 0.5.0）

基线：`https://github.com/letilav0/VISE` 标签 `v0.5.0`。
本版**不改任何二进制、不重编译**，只发外部语言包与一份脚本译文。

## 1. 交付物

| 文件 | 说明 |
| --- | --- |
| `locales/zh-CN.json` | 语言包，1,626 条，UTF-8 无 BOM，123,707 B |
| `examples/auto_pitstop_hud.luau` | 官方示例脚本中文版 |
| `README.md` | 安装与限制说明 |
| `LICENSE` | 上游 MIT 原文 |

## 2. 词条来源与统计

1. 从 `v0.5.0` 源码抽取界面字面量（`trainer.cpp`、`scarlett_runtime.cpp`、`menu_ui.cpp`、`menu_settings.hpp`、`plugin_menu_registry.hpp`、`luau_script_manager.hpp`、`saved_locations.hpp`、`vehicle_favorites.hpp`），去重后 1,346 条。
2. 与官方 `builtin_zh_cn_table()`（547 条）比对，已覆盖 891 条。
3. 排除武器/载具/服装/行人/地点等游戏数据名（约 130 条），其余逐条翻译。
4. 与内置表合并、补齐官方漏翻的界面词（脚本刻度频率、帧预算、修改器刻度、动态模糊等），最终 1,626 条。

## 3. 语言包加载机制

- 目录：`plugins\locales\`（与 `vise-menu.asi` 同级的 `locales` 文件夹；源码里是 `resolve_default_locales_dir()` → 模块目录下 `locales`）。
- 文件名即语言代码，`zh-CN.json` 会作为 `zh-CN` 语言的覆盖层；`_name` 字段是语言列表里的显示名。
- 覆盖层优先级高于内置表，缺失的键回落到内置中文，再回落到英文原文。因此官方升级 0.5.x 时这个包依然有效。

## 4. 脚本译文

`auto_pitstop_hud.luau` 只改字符串字面量，逻辑一行未动：

- 菜单标题：`进站整备与遥测`
- 条目：自动修复 / 速度单位：英里每时 / 显示进站整备 HUD / 一键进站整备 / 出站加速 / 重置极速记录
- HUD：`极速 …  |  进站次数 …  |  引擎 …  车身 …  脏污 …`
- 徽标：待机 / 离线 / 步行中 / 引擎熄火 / 自动 / 手动
- 全部弹窗提示改为中文

## 5. 没有改的

- 任何游戏文件（exe / rpf）
- 任何 VISE 二进制（`vise_core.dll`、`vise-menu.asi`、`ViceHook.dll` 等全部用官方 bundle 原样）
- 游戏内数据名（车型、枪名、服装、人物、模型、地点、主题）

## 6. 已知限制

- 运行时拼接的字符串（`BODYGUARDS (12)`、`Active: xxx`、`Spawned bodyguard: xxx`）按整串精确匹配，语言包无法命中，仍显示英文；彻底解决需要重编译并在翻译函数里做前缀回退。
- 长说明句在窄菜单里可能折行。