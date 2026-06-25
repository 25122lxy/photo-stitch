# Changelog

All notable changes to this project will be documented in this file.

## [0.1.2] - 2026-06-25

### Added
- 自由拼贴模式新增5-8种背景预设：米白、浅灰、淡粉、淡蓝、薄荷、暖黄、纯白、点状纹理
- 状态管理新增activeBg和backgrounds数据结构
- UI新增背景选择组件
- 文档更新：Claude.md增加了背景选择模块的详细说明

### Fixed
- 修复自由拼贴模式图像渲染问题（调整了Canvas尺寸和碰撞检测)

## [0.1.1] - 2026-06-25

### Fixed
- 修复自由拼贴模式变量名冲突（`placed` 变量遮蔽）导致的生成失败