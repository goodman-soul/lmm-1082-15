# Magical Gesture Christmas Tree (奇幻手势圣诞树)

这是一个基于 WebGL 和计算机视觉的创意前端单文件应用。通过手势控制，用户可以与由粒子和照片云构成的3D圣诞树进行互动。

## ✨ 特性

- **沉浸式视觉体验**：采用哑光绿、金属金与圣诞红的奢华配色，结合 UnrealBloomPass 后处理实现电影级辉光效果。
- **AI 手势控制**：集成 MediaPipe Hands，无需鼠标即可控制场景：
  - ✊ **握拳**：聚合所有粒子成为圣诞树形态。
  - 🖐️ **张开手掌**：炸开圣诞树，化作漫天星辰。
  - 👋 **移动手掌**：在散开模式下旋转观察视角。
  - 👌 **捏合 (OK手势)**：抓取并放大查看照片回忆。
- **照片云功能**：支持上传本地照片，自动替换场景中的金色卡片，生成独一无二的照片云。
- **平滑动画**：使用 GSAP 实现状态切换的丝滑过渡。

## 🛠 技术栈

- **Core**: HTML5, CSS3 (Vanilla), JavaScript (ES6+)
- **3D Engine**: Three.js (r128)
- **Computer Vision**: MediaPipe Hands
- **Animation**: GSAP
- **Post-Processing**: Three.js EffectComposer (UnrealBloomPass)

## 🚀 快速开始

由于浏览器安全策略（摄像头权限和 WebGL 跨域纹理限制），**请勿**直接双击打开 `.html` 文件。请使用本地服务器运行。

### 方法 1: 使用 Python (macOS/Linux/Windows 已预装)

1. 打开终端 (Terminal) 并进入项目目录：
   ```bash
   cd /Users/wahfung/Desktop/works-6849/1082
   ```
2. 启动简易服务器：
   ```bash
   python3 -m http.server 8000
   ```
3. 在浏览器访问：
   `http://localhost:8000`

### 方法 2: 使用 Node.js (http-server)

```bash
npx http-server .
```

## 📂 文件结构

- `index.html`: 包含所有 HTML 结构、CSS 样式、Three.js 逻辑和 MediaPipe 视觉算法的完整单文件应用。
- `README.md`: 项目说明文档。
- `THOUGHT_TRACE.md`: 开发思路轨迹。
- `SELF_TEST.md`: 自测报告。
