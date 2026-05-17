---
name: color-exploration
description: MeetLoop 主题颜色探索记录
metadata:
  type: project
---

## 颜色探索历程

### 第一版
- 黄色 #e8b730 — 攻击性太强，否决

### 第二版
- Sage Green #5ea89b（亮色默认）— 冷静但有偏冷感
- Warm Amber #d4a574（亮色第二选择）— 太飘，不够稳重
- Dark + Sage #5ea89b（暗色）— 可行

### 第三版（试了 4 种）
- Tea：亮色 Rich Tea #c49a6c
- Coffee：亮色 Roasted Coffee #b07d52
- Taupe：亮色 Warm Taupe #a08068
- Dark：暗色 + Slate Blue #7085a8

### 最终选定
- **Coffee**（默认）：亮色 Roasted Coffee #b07d52，温暖、稳重、专注舒适
- **Dark**：暗色 ChatGPT 风 + Slate Blue #7085a8，蓝色在暗色下更显智能

### 色彩策略
亮色模式：深褐色系（温暖、专注、舒适，适合长时间办公）
暗色模式：灰蓝（智能、信任感，类似 ChatGPT/Notion）

### 实施
- 左上角按钮切换 Coffee ↔ Dark，偏好存入 localStorage
- 文件：index.html（CSS `:root` / `[data-theme="coffee"]` / `[data-theme="dark"]`）
