# 🍅 番茄闹钟 — Pomodoro Timer

一个纯前端番茄工作法计时器，**开箱即用**，双击 `index.html` 即可在浏览器中运行。无需安装任何依赖，无需网络连接。

## ✨ 功能

| 模块 | 说明 |
|------|------|
| **计时器** | 25 分钟专注 → 5 分钟短休息 → 长休息（每 4 个番茄触发，默认 15 分钟），循环往复 |
| **任务列表** | 添加、删除、勾选完成任务；可将任务关联到当前番茄钟，每个任务自动累计关联的番茄数 |
| **数据统计** | 总完成番茄数、总专注时长汇总，近 7 天番茄数柱状图 |
| **自定义设置** | 专注时长、短休息、长休息、长休息间隔均可自由调节（分钟），修改即时生效 |
| **通知提醒** | 计时结束自动播放提示音 + 浏览器桌面通知（标签页不可见时弹出） |
| **状态恢复** | 刷新页面后计时状态自动恢复，所有数据通过 LocalStorage 持久化 |

## 🚀 使用方式

直接双击打开 `index.html`，或在命令行中：

```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

### 快捷键

| 按键 | 操作 |
|------|------|
| <kbd>空格</kbd> | 开始 / 暂停计时 |

## 🛠 技术实现

- **HTML5 + CSS3 + Vanilla JavaScript (ES6+)**，零框架、零依赖
- **SVG 环形进度条** 展示倒计时进度，不同阶段配色区分（红=专注、绿=短休息、蓝=长休息）
- **Web Audio API** 生成提示音（无需音频文件）
- **Web Notification API** 推送桌面通知
- **LocalStorage** 持久化设置、任务、统计数据、计时状态

## 📁 文件结构

```
first_cc/
├── index.html    # 应用入口（包含全部 HTML/CSS/JS）
└── README.md     # 本文件
```

## 📐 数据模型

| LocalStorage Key | 内容 |
|------------------|------|
| `pomodoro_settings` | `{ focus, shortBreak, longBreak, longBreakInterval }` |
| `pomodoro_tasks` | `[{ id, title, done, pomodoros, createdAt }]` |
| `pomodoro_stats` | `{ "2026-06-03": { pomodoros, tasks } }` |
| `pomodoro_state` | `{ phase, remaining, cycle, taskId }`（刷新恢复） |
