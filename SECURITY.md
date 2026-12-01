# 安全策略

## 项目形态与威胁模型简述

本仓库包含两部分，攻击面需分别评估：

1. **Web 3D 演示器（仓库根目录）**：纯前端静态页面，使用原生 ES Module（`importmap`）加载本地化的 `Three.js r187`、`Rapier3D WASM`、`N8AO`、`three-mesh-bvh` 等依赖，所有渲染和物理计算均在浏览器本地完成。README 中明确说明需要通过本地 HTTP 服务器（如 `python -m http.server`）而非 `file://` 直接打开，这纯粹是出于 ES Module / WASM 加载机制的限制，并非服务端处理用户数据。该部分**不包含任何已知的网络请求回传用户数据的逻辑**，也没有用户输入表单、登录或鉴权环节。
2. **原生 iOS/watchOS 工程（`apple/` 目录）**：`GravityWatchStudio`（iOS 伴侣应用）与 `GravityWatchFaceWatch`（watchOS 表盘应用），通过 `WatchConnectivity` 在手机与手表之间同步数据，使用 `CoreMotion` 读取重力传感器数据用于物理模拟，并通过 `SCNRenderer` 离屏渲染导出静态壁纸图片。

**结论：本项目的整体攻击面非常有限**，原因是：
- Web 部分没有服务端组件、没有用户账户体系、没有持久化存储用户数据的逻辑；
- 原生部分的传感器数据（CoreMotion 重力数据）仅用于本地物理渲染，README 未提及任何网络上传行为；
- 依赖的第三方库（Three.js、Rapier3D、N8AO、three-mesh-bvh）均以 `vendor/` 本地化方式引入，而非运行时从 CDN 动态拉取，降低了供应链被篡改后在运行期注入恶意代码的风险。

## 已实现的安全措施（基于 README 描述）

- 原生应用内置 `PrivacyInfo.xcprivacy` 隐私清单，并提供 [apple/APP_STORE_CHECKLIST.md](apple/APP_STORE_CHECKLIST.md)，用于满足 App Store 4.2.4 审核合规要求。
- CI 流程（`.github/workflows/apple-ci.yml`）在官方 GitHub 托管的 `macos-15` runner 上自动编译，降低了本地手工打包环境被污染的风险。
- 第三方资源（HDRI、PBR 贴图）来自 Poly Haven 并以 CC0 许可本地化打包，不存在运行期从不受信任来源拉取素材的行为。

## 已知限制

- 本仓库目前没有独立的安全测试或静态分析流程（如 `npm audit`、依赖扫描 CI 任务），这些是潜在的改进项。
- `vendor/` 中本地化的第三方库版本更新依赖人工同步，若上游出现已披露漏洞，需要维护者手动跟进升级，暂无自动化提醒机制。
- watchOS/iOS 原生工程的权限使用范围（如 `WatchConnectivity`、`CoreMotion`）未见到详细的权限最小化说明文档，建议后续补充。
- 本文档基于公开 README 及仓库元数据分析撰写，并未对源码做逐行安全审计，具体实现细节以源码为准。

## 报告安全问题

如果你发现了安全问题，请通过以下方式私下联系维护者，而不要直接在公开 Issue 中披露细节：

- 邮箱：{请填写联系邮箱}
- 或通过 GitHub 私信 / Security Advisory 功能联系仓库所有者 [jiuyang5354](https://github.com/jiuyang5354)

我们会尽力在合理时间内响应并评估影响范围。
