# STACK MASTER

TinyPlayStudio 002：原生 HTML/CSS/JavaScript + Canvas 2D 的精准堆叠街机原型。

## 本地运行

无需安装依赖。直接双击 `index.html` 即可运行；也可以在项目目录启动任意静态服务器，例如：

```bash
python -m http.server 8080
```

然后访问 `http://localhost:8080`。

## 已实现

- Classic 无限堆叠：移动、点击/触摸/空格落块、重叠切割、掉落碎块动画。
- Perfect（偏移 ≤ 当前宽度 2%，落下前判定并吸附）、Good（≤ 8%）、普通命中、完全落空结束。
- 连续 5 次 Perfect 触发 Recovery，恢复初始宽度 10%，且不会超过初始宽度。
- 分数、层数、Perfect、Combo、个人最高分和失败结算。
- 暂停/继续、音效开关、鼠标、触摸、空格和 P/Esc 快捷键。
- 中文/英文切换，首次按浏览器语言选择；所有玩家可见文案统一在 `TEXT` 配置中。
- localStorage 保存最高分、最高层数、总 Perfect、最长 Combo、语言和音效设置。
- Levels/Daily 已预留菜单入口并标记 Coming Soon，不提供不可用操作。
- 响应式布局和窗口尺寸变化处理，无外部资源、引擎或后端依赖。
- V1.4 原创 Web Audio 背景音乐：约 100 BPM、32 小节（约 76.8 秒）循环，随层数平滑增加鼓点、低音和高层氛围层；音乐开关和音量与游戏音效独立保存。

## 文件结构

- `index.html`：页面结构与界面入口
- `style.css`：响应式视觉样式与动画
- `game.js`：状态、物理/判定、渲染、存档和事件处理

## 后续事项

Levels 与 Daily 尚未实现；当前版本聚焦 Classic 核心玩法。未来可在 `game.js` 增加模式配置、关卡目标和每日种子。
