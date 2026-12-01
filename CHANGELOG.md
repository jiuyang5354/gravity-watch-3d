# 更新日志

本文档格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。

## [未发布]

### 新增
-

### 变更
-

### 修复
-

## [0.1.0] - {YYYY-MM-DD}

### 新增
- 新增基于 `Three.js r187` + `Rapier3D 0.21.0` WASM 的浏览器端 3D 物理重力交互演示器，支持网球、钻石、篮球、金条、足球五大主题切换。
- 新增原生 `GravityWatchStudio`（iOS 17+ 伴侣工坊）与 `GravityWatchFaceWatch`（watchOS 10+ 表盘应用）双端工程，支持 `WatchConnectivity` 同步与 `SCNRenderer` 离屏渲染导出壁纸。
- 新增 GitHub Actions CI（`apple-ci.yml`），在 `macos-15` runner 上自动编译 iOS/watchOS 模拟器与真机 Target。
