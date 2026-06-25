# 照片拼接工具 - Photo Stitcher

![Demo](https://via.placeholder.com/600x400/3b82f6/ffffff?text=Photo+Stitcher+Demo)

一款移动端优先的单 HTML 文件应用，通过简单直观的界面将多张照片拼接成组合图，便于社交媒体分享。

[![Cloudflare Pages](https://badgen.net/badge/Deployed/Cloudflare%20Pages/green)](https://photo-stitcher.example.cloudflarepages.com)

## 功能概述

- 📸 **照片上传**：点击上传 + 拖拽上传，最多支持 9 张照片
- 🖼 **多种拼接模式**：上下/左右/网格/自由拼贴（随机位置 + 旋转 + 碰撞检测）
- 🌈 **背景选择**：自由拼贴模式下支持 5-8 种预设背景（米白、浅灰、淡粉等）
- 📥 **结果下载**：生成 PNG 图片，支持一键下载
- 📱 **移动端优化**：适配小屏幕，最大宽度 480px
- 💡 **实时预览**：拼接结果实时显示

## 快速开始

1. 打开 `index.html` 文件（只需单击）
2. 点击上传区域或拖拽照片
3. 选择拼接模式（上下/左右/网格/自由拼贴）
4. 点击 "拼接生成"
5. 预览结果后点击 "下载"

## 部署到 Cloudflare Pages

1. 打开 [Cloudflare Pages](https://pages.cloudflare.com) → New project
2. 选择 GitHub 仓库（或上传 ZIP）
3. 配置：
   - 代码根目录：`/`
   - 构建命令：`n/a`（静态站点）
   - 部署路径：`/`
4. 点击 "Create automatic deployment" → 选择主分支（main）
5. 验证：访问 https://photo-stitcher.example.cloudflarepages.com

## 状态设计

| 状态 | 说明 |
|------|------|
| `activeMode` | 当前拼接模式（vertical/horizontal/grid/free） |
| `activeBg` | 当前背景选择（米白/浅灰/淡粉/淡蓝/薄荷/暖黄/纯白/纹理） |
| `isGenerating` | 是否正在生成图像 |

## 背景预设

1. **米白** (#faf7f2)
2. **浅灰** (#e8eaed)
3. **淡粉** (#fce4ec)
4. **淡蓝** (#e3f2fd)
5. **薄荷** (#e0f2f1)
6. **暖黄** (#fff8e1)
7. **纯白** (#ffffff)
8. **纹理**（点状图案）

## 代码结构

```
project-root/
├── index.html         # 主应用文件
├── Claude.md          # 项目设计文档
├── CHANGELOG.md       # 变更记录
├── .gitignore         # 忽略的文件
└── .claude/           # 本地配置
```

## 技术栈

- Vue 3 (CDN 引入)
- 原生 CSS + CSS 变量（响应式设计）
- Canvas 2D API（像素级拼接）
- Cloudflare Pages（静态部署）

## 贡献

1. 打开仓库
2. 创建新分支 `git checkout -b feature/your-feature`
3. 提交修改 `git commit -m "feat: your feature"`
4. 推送 `git push origin feature/your-feature`
5. 创建 PR

## 许可证

MIT License