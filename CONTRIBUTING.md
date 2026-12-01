# 贡献指南

感谢你对 Gravity Watch 3D 感兴趣！本项目包含两部分代码：仓库根目录的纯前端 Web 3D 演示器（JavaScript / ESM），以及 `apple/` 目录下的原生 iOS/watchOS 工程（Swift + XcodeGen）。请根据你要修改的部分选择对应的构建/测试方式。

## 本地运行与构建

### Web 3D 演示器（根目录）

由于页面使用原生 ES Module 与 WASM，必须通过本地 HTTP 服务器访问：

```bash
python -m http.server 8766
```

然后在浏览器打开 `http://localhost:8766/` 进行调试。该部分没有打包/编译步骤，直接编辑 `*.js` / `*.css` / `index.html` 后刷新浏览器即可看到效果。

### 原生 iOS/watchOS 工程（apple/）

```bash
cd apple
# 使用 XcodeGen 生成 .xcodeproj
xcodegen generate
# 使用 Xcode 打开工程进行编译/运行
open GravityWatchStudio.xcodeproj
```

CI 会在 `macos-15`（Xcode 16 + XcodeGen）runner 上自动编译 iOS 模拟器、watchOS 模拟器与 watchOS 真机 Target，提交前建议确认你的改动不会破坏 `apple/project.yml` 的工程生成逻辑。

## 提交前自查清单

- [ ] Web 部分改动后，已在本地通过 `python -m http.server` 实际打开页面验证渲染/交互无报错（检查浏览器控制台无异常）。
- [ ] 若修改了 `physics3d.js` / `scene3d.js` 等核心模块，确认不同主题（网球/钻石/篮球/金条/足球）切换后表现正常。
- [ ] 若修改了 `apple/` 下原生工程，确认可通过 `xcodegen generate` 正常生成工程并本地编译通过。
- [ ] 没有引入新的远程 CDN 依赖（本项目依赖均本地化在 `vendor/` 下）。
- [ ] 提交信息清晰描述改动内容和动机。

## 代码规范

项目目前没有发布独立的 Lint/Format 配置文件，建议：

- 遵循现有文件的代码风格（缩进、命名、模块组织方式）。
- 新增 JS 模块优先使用 ES Module 语法，与现有 `boot.js` / `app.js` 等文件保持一致。
- Swift 代码遵循 Xcode 默认格式化风格，与 `apple/Shared` 现有代码保持一致。

## 提交 Issue / PR

1. 提交 Issue 前请先搜索是否已有相同问题。
2. Bug 报告请使用仓库提供的 Issue 模板，并尽量提供复现步骤、运行环境（浏览器版本或 iOS/watchOS 版本）。
3. 提交 PR 请关联对应 Issue，并在描述中说明改动范围与测试方式，参考 PR 模板填写。
