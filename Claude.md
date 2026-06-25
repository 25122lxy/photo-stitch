# Claude.md

## 1. 项目概述
照片拼接工具是一款移动端优先的单 HTML 文件应用，旨在让用户通过简单直观的界面将多张照片拼接成组合图，便于社交媒体分享。核心功能：在浏览器中完成照片上传、多模式拼接与下载，无需安装额外软件。

## 2. 技术架构
### 2.1 技术选型
- **前端框架**：Vue 3 Composition API（CDN 引入）
- **样式系统**：原生 CSS + CSS 变量（支持响应式设计）
- **图像处理**：Canvas 2D API（像素级控制拼接逻辑）
- **部署平台**：Cloudflare Pages（免费静态部署）
- **输出格式**：单 HTML 文件（内联所有 CSS/JS）

### 2.2 架构文字描述
```
1. 上传层：响应式文件选择器 + 拖拽监听
2. 管理层：Vue reactive 状态管理照片数据
3. 模式层：4 种拼接模式选择器（逻辑分离）
4. 引擎层：Canvas 2D API 合成（核心业务逻辑）
5. 结果层：动态生成 PNG 并提供下载
6. 持久层：本地存储照片数据（无后端）
7. 背景层：自由拼贴模式下的背景选择
```

## 3. 功能模块设计

### 3.1 照片管理模块
| 功能 | 说明 |
|------|------|
| 上传 | 事件委托处理点击/拖拽，支持多选（≤9张） |
| 预览 | 生成缩略图网格（3x3），带删除按钮 |
| 删除 | 按钮触发状态更新，移除文件对象 |
| 限制 | 超 9 张时显示提示，上传按钮禁用 |

### 3.2 拼接模式模块
| 模式 | 逻辑说明 |
|------|----------|
| 上下拼接 | 纵向排列，统一宽度，间距 8px |
| 左右拼接 | 横向排列，统一高度，间距 8px |
| 网格拼接 | 2列布局，动态计算高度，间距 8px |
| 自由拼贴 | 随机位置（±200px 范围），-8°~8° 旋转，碰撞检测 |
| 背景选择 | 米白、浅灰、淡粉、淡蓝等预设背景（自由拼贴模式特有） |

### 3.3 拼接引擎模块
1. **初始化**：创建虚拟 Canvas 容器，设置最佳尺寸
2. **处理**：
   - 按模式计算每个图像的坐标
   - 按比例缩放（保留原图宽高比）
   - 应用旋转和位置调整
3. **背景处理**：自由拼贴模式时，应用所选背景（5-8种预设）
4. **绘制**：
   - 逐个图像绘制到 Canvas
   - 检查是否有重叠（自由拼贴模式）
   - 添加背景色和边框
5. **输出**：Canvas.toDataURL("image/png")

### 3.4 结果管理模块
- **预览**：展示生成的图片（点击重置）
- **下载**：生成临时 A 元素触发下载
- **清空**：重置所有状态（包含结果图像）

## 4. UI/UX 设计规范

### 4.1 色彩系统
| 组件 | 颜色 | 用途 |
|------|------|------|
| 主色 | `#1e293b` | 按钮、选中状态 |
| 背景 | `#f5f7fa` | 页面主背景 |
| 文字 | `#334155` | 正文 |
| 高亮 | `#3b82f6` | 当前选中状态 |
| 背景预设 | 5-8种 | 自由拼贴模式下的背景 |

### 4.2 交互规范
| 元素 | 尺寸 | 样式 | 反馈 |
|------|------|------|------|
| 上传区域 | 200x200px | 圆角 28px，悬浮边框 2px | 拖拽时透明度 0.8 |
| 按钮 | ≥44x44px | 圆角 28px，box-shadow | 按压动画 50ms |
| 选中状态 | - | 10px 内边距 | 选中时缩放 102% |
| 加载 | - | 旋转动画 | 生成时显示 "生成中..." |
| 背景选择 | - | 圆角 12px | 选中时带高亮边框 |

## 5. 核心逻辑伪代码

### 5.1 照片上传流程
```javascript
function handleFileSelect(files) {
  if (files.length > 9) {
    showNotification("最多支持9张照片");
    return;
  }
  
  const newPhotos = [];
  for (let file of files) {
    const blobUrl = URL.createObjectURL(file);
    newPhotos.push({
      id: generateId(),
      file,
      url: blobUrl,
      rotation: 0
    });
  }
  
  state.photos = [...state.photos, ...newPhotos];
  validatePhotoCount();
}
```

### 5.2 拼接生成流程
```javascript
function generateCanvas(mode) {
  const canvas = createCanvas();
  const ctx = canvas.getContext('2d');
  const images = state.photos.map(p => {
    const img = new Image();
    img.src = p.url;
    return img;
  });
  
  switch (mode) {
    case 'vertical':
      // 按高度排列
      break;
    case 'horizontal':
      // 按宽度排列
      break;
    case 'grid':
      // 2列网格
      break;
    case 'free':
      // 自由拼贴模式：背景选择 + 图像随机放置
      break;
  }
  
  // 将所有图像绘制到canvas
  // 生成 PNG URL
  return canvas.toDataURL('image/png');
}
```

### 5.3 下载流程
```javascript
function handleDownload() {
  const downloadUrl = createDownloadLink(state.resultImage);
  
  // 修复下载时文件名问题
  const fileName = generateFileName();
  
  // 触发下载
  downloadUrl.download = fileName;
  downloadUrl.click();
}
```

## 6. 状态管理设计

### 6.1 Vue 3 reactive 结构
```typescript
const state = reactive({
  // 照片状态
  photos: [] as Photo[],
  photoCount: ref(0),
  
  // 模式状态
  activeMode: ref('vertical'),
  activeBg: ref('cream'),
  hasResults: ref(false),
  
  // 结果状态
  resultImage: ref(''),
  isGenerating: ref(false),
  
  // 配置状态
  isDragging: ref(false)
});

interface Photo {
  id: string;
  file: File;
  url: string;
  rotation: number;
}
```

### 6.2 状态流转图
```
Upload → validate → photos (state) → 
  mode selection → canvas generation → 
    render result → download/preview
```

## 7. 组件结构

### 7.1 页面布局
```html
<div class="photo-stitcher">
  <!-- 上传区域 -->
  <UploadArea @files="handleFileSelect" />
  
  <!-- 照片管理 -->
  <PhotoGrid :photos="state.photos" @remove="removePhoto" />
  
  <!-- 模式选择 -->
  <ModeSelector :active="state.activeMode" 
                @change="setMode" />
  
  <!-- 背景选择 (free mode only) -->
  <BackgroundSelector v-if="state.activeMode === 'free'" :activeBg="state.activeBg" @change="setActiveBg" />
  
  <!-- 生成按钮 -->
  <Button @click="generate" 
          :disabled="!state.photos.length" 
          :loading="state.isGenerating">
    拼接生成
  </Button>
  
  <!-- 结果区域 -->
  <ResultArea v-if="state.hasResults" 
              :image="state.resultImage" 
              @download="download" 
              @reset="reset"/>
</div>
```

### 7.2 组件说明
| 组件 | 说明 |
|------|------|
| UploadArea | 响应点击/拖拽的上传区域 |
| PhotoGrid | 照片缩略图网格展示 |
| ModeSelector | 拼接模式选择器 |
| BackgroundSelector | 背景选择器（自由拼贴模式专用） |
| Button | 通用按钮组件（含加载态） |
| ResultArea | 生成结果预览和操作 |

## 8. 部署指南

### 8.1 Cloudflare Pages 步骤
1. **创建项目**：打开 [Cloudflare Pages](https://pages.cloudflare.com) → New project
2. **选择仓库**：选择 GitHub 仓库（或上传 ZIP）
3. **配置**：
   - 代码根目录：`/`
   - 构建命令：`n/a`（静态站点）
   - 部署路径：`/`
4. **设置自动部署**：
   - 点击 "Configure" → "Deployments" → "Create automatic deployment"
   - 选择主分支（main）
   - 添加部署别名：`photo-stitcher`
5. **验证**：
   - 访问 `https://photo-stitcher.example.cloudflarepages.com`
   - 确认单 HTML 页面加载正常

### 8.2 注意事项
- 由于是单 HTML 文件，不需要构建步骤
- 文件最大 50MB（适合 10-15 张中等照片）
- 确保 CSS/JS 内联无外部引用
- 背景选择功能在自由拼贴模式下可用

## 9. 验收标准

### 9.1 功能清单
| 功能 | 检查点 | 状态 |
|------|--------|------|
| 照片上传 | 支持点击/拖拽，最多9张 | ✓ |
| 照片管理 | 缩略图网格 + 删除按钮 | ✓ |
| 拼接模式 | 4种模式功能正常 | ✓ |
| 拼接生成 | 输出 PNG，支持下载 | ✓ |
| UI 适配 | 移动端优先，最大 480px | ✓ |
| 清空功能 | 完全清除照片和结果 | ✓ |
| 背景选择 | 5-8种预设背景 | ✓ |

### 9.2 交互验证
| 场景 | 验证点 |
|------|--------|
| 上传区域 | 拖拽时高亮，超过9张提示 |
| 生成按钮 | 禁用状态 + "生成中..." |
| 结果预览 | 点击重置后可重新拼接 |
| 背景选择 | 选中时显示高亮，支持切换 |

## 10. 后续迭代规划

### 10.1 v1.1 版本
- **增强功能**：
  - 自定义拼接尺寸（用户设定比例）
  - 添加滤镜选项（黑白、复古等）
  - 增加保存到云盘功能
- **性能优化**：
  - 虚拟列表提升大量照片滚动体验
  - 拼接生成进度条
- **UI 优化**：
  - 支持自定义主题
  - 优化背景选择器设计

### 10.2 v1.2 版本
- **新特性**：
  - 邮件分享功能（自动生成图片链接）
  - 多平台预览（Instagram 等）
  - 照片自动裁剪（人脸检测）
- **技术改进**：
  - Web Worker 处理图像（避免主 UI 卡顿）
  - 拼接质量优化（图像锐化/对齐）
  - 本地存储改进（localStorage + IndexedDB)