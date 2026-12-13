# 像素工坊 PixelForge

一个纯前端、零依赖的**可视化 2D 游戏开发平台**。打开 `index.html` 就能用：拖素材、摆关卡、即时试玩、一键导出可独立运行的游戏 HTML。

## 快速开始

双击 `index.html`（Chrome / Edge / Safari 均可），示例关卡会自动载入。

| 操作 | 说明 |
| --- | --- |
| 素材库点击 / 拖入画布 | 添加地面、平台、玩家、金币、敌人、终点、装饰 |
| 选中对象后拖四角控制点 | 缩放对象 |
| 方向键 / Shift+方向键 | 1px / 10px 微调 |
| 滚轮 / 空格拖动 | 缩放 / 平移画布 |
| Del、Ctrl+D、Ctrl+Z、Ctrl+S | 删除、复制、撤销、保存到本地 |
| ▶ 试玩 | 立刻在浏览器里运行关卡 |
| 导出游戏 | 生成单文件 HTML，双击即玩，可发给任何人 |

## 内置玩法

- 玩家受重力影响，可左右移动、跳跃（A/D/WASD 或方向键 + 空格）
- 地形块参与 AABB 碰撞，可作为地面与平台
- 金币收集计分（含粒子反馈），敌人左右巡逻并造成伤害（3 条命）
- 触碰终点旗帜通关，R 键随时重开

## 导出与数据

- `导出项目`：输出 `.pf.json`，可再次导入继续编辑
- `保存 / 读取`：项目存在浏览器 localStorage
- `导出游戏`：把当前关卡与运行时打包成单个 `.html`，无任何外部依赖

## 技术说明

- 单文件 HTML，原生 JS + Canvas 2D，无框架、无构建步骤、无网络请求
- 编辑器与导出游戏共用同一份运行时 `GameRuntime()`，通过 `Function.prototype.toString()` 注入，避免逻辑分叉
- 关卡数据即普通 JSON（`world` + `objects`），易于二次开发

## 精选游戏开发资源（GitHub）

| 方向 | 项目 |
| --- | --- |
| 引擎 | godotengine/godot、bevyengine/bevy、phaserjs/phaser、raysan5/raylib、4ian/GDevelop、BabylonJS/Babylon.js |
| 美术工具 | aseprite/aseprite、piskelapp/piskel、Orama-Interactive/Pixelorama、patch-gg/pixelfx |
| 素材与学习 | ellisonleao/magictools、dawdle-deer/awesome-learn-gamedev、shorepine/kenney（CC0 素材）、leereilly/games |

完整条目与说明见平台内「资源」标签页。
