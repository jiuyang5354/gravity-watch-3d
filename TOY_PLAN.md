# Gravity Watch 3D — Bilibili Toy 上架版开发与交付计划 (`TOY_PLAN.md`)

> 本文档面向云端 Remote Agent / 协作者编写，包含完整的代码基线、Bilibili Toy 平台硬性规范、分模块功能规格、工程瘦身打包方案与验收清单，可直接作为独立开发任务的执行契约。

---

## 0. 项目现状与硬约束（开工必读）

### 现有代码基线（仓库根目录）
- 仓库地址：`https://github.com/jiuyang5354/gravity-watch-3d`
- 现有 Web 端为**零打包器纯前端静态架构**（Three.js r187 ESM + Rapier3D 0.21.0 WASM + Classic Scripts）：
  - `index.html`：海报式布局（Sweet Tape 荧光绿 `#b2ff00` 海报卡 + `#053b06` 桌面 + 牛皮纸胶带 + `Tweaks` 面板）与 `importmap`
  - `styles.css`：桌面海报排版与控件样式
  - `boot.js`：加载 Three.js r187、Addons（`EffectComposer`/`UnrealBloomPass`/`N8AOPass`/`HDRLoader`/`GLTFLoader`/`three-mesh-bvh`）与 `vendor/rapier.es.js`，按序挂载 `textures3d.js` → `physics3d.js` → `watchHardware3d.js` → `scene3d.js` → `app.js`
  - `textures3d.js`：`WATCH_THEMES`、`THEME_ORDER`、`loadPhotographicMaps()`、程序/扫描 PBR 贴图与 `SoundFX`
  - `physics3d.js`：`PhysicsWorld3D`（Rapier3D WASM + Analytic 3D 双求解器、材质档案 `MATERIAL_PROFILES`）
  - `watchHardware3d.js`：Apple Watch 3D 表壳（Series 10 / Ultra 2 / Titanium Gold / Frameless）、数字表冠、蓝宝石玻璃
  - `scene3d.js`：离轴视差空间投影、5 套 3D 物体几何与材质、BVH 钻石光追、交互草坪、N8AO 与 Bloom 合成
  - `app.js`：状态管理 `appState`、交互事件、陀螺仪、时钟 HUD 与 `Tweaks` 面板
- 当前体量瓶颈（实测）：根目录 Web 资源总计 **46.33 MB**（其中 `assets/textures/*/*.jpg` 与 2 个 `.hdr` 占大头），且 `index.html` 含 `fonts.googleapis.com` 外链导致国内环境首次 `load` 超过 10 秒。

### 不可违背的工程红线
1. **严禁修改 `apple/` 目录与 `.github/workflows/apple-ci.yml`**，保持原生 iOS / watchOS 工程与 CI 100% 完好。
2. **保留原有 5 大影棚主题质感不降级**：`01 网球`、`02 钻石`、`03 篮球`、`04 金条`、`05 足球` 的 PBR 材质、BVH 钻石色散、N8AO、物理参数与 `Tweaks` 面板全部保持可用。
3. **保持原有视觉品牌识别**：桌面端延续 Sweet Tape 荧光绿海报设计语言；移动端（`≤ 640px` / `375px` 竖屏）重构为以 3D 表盘为绝对 C 位的简洁单屏交互布局。禁止引入廉价 AI 模板味（禁止紫色渐变、霓虹呼吸灯边框、大框套小框、冗余营销套话）。
4. **反降级红线**：严禁为了消除报错而注释功能、删除校验或提交 `TODO` 空壳桩代码；新增脚本保持清晰模块化（如 `toySdk.js`、`mergeGame.js`、`posterExport.js`，由 `boot.js` 按序挂载）。

---

## 1. Bilibili Toy 平台硬性规范（严格对齐官方 `bilibili/toy` 预检规则）

所有代码与最终产物 `dist-toy/` **必须满足以下全部平台契约**：

1. **子路径相对引用（最高频白屏坑）**：
   - Toy 实际部署在 `https://www.bilibili.com/toy/<slug>/` 子路径下。
   - HTML、CSS、JS、`importmap` 中的所有本地资源路径一律使用相对路径（`./assets/...` 或 `assets/...`），**严禁**以 `/` 开头的根绝对路径（如 `/assets/...`）与根绝对跳转（`location.href = "/..."`）。
2. **入口文档与整包体积**：
   - 入口 `index.html` 解压后体积必须 **< 1 MB**（平台硬上限，超限报 `307000`）。
   - `dist-toy/` 整包体积目标压缩至 **≤ 16 MB**（远低于 50 MB 上限，确保 B 站 App 移动端秒开）。
   - 严禁把 `.git`、`.github`、`apple/`、`node_modules`、`TOY_PLAN.md`、`scripts/`、`toy.yaml` 打进 `dist-toy/`。
3. **无外部被墙 CDN 依赖**：
   - 彻底删除 `index.html` 中的 `fonts.googleapis.com` / `fonts.gstatic.com` 外链，改用国内零延迟系统/本地字体栈，数字/分数/遥测统一启用 `font-variant-numeric: tabular-nums`。
4. **不污染 URL 路由**：
   - 严禁使用 `history.pushState` / `history.replaceState` 或写入 `location.hash` 做内部模式切换。
5. **Bilibili Toy JS SDK (`window.toy`) 适配与限流纪律**：
   - 封装独立模块 `toySdk.js`，运行期自动检测 `window.toy`；在本地浏览器或 GitHub Pages 环境（无 `window.toy`）下自动无缝降级至 `localStorage` + 本地演示榜单，确保单机和 B 站端内体验均完整无报错。
   - **容器适配**：若存在 `window.toy.getContainerState` / `onContainerChange` / `setContainerMode`，读取安全区与尺寸并在沉浸/竖屏模式平滑响应（全部包裹在能力检测与 `try/catch` 中）。
   - **云存档 (`getCloudStorage` / `setCloudStorage`) 与排行榜 (`submitScore` / `getRankList` / `getMyRank`) 5 条限流硬约束**：
     1. **云存储当存档不当内存**：游玩中只改内存状态，仅在回合结算、新表壳解锁、`visibilitychange(hidden)` / `pagehide` 等关键节点批量落盘一次；**严禁**在 `requestAnimationFrame`、`pointermove`、`touchmove`、`setInterval` 或任何 `for`/`while`/`forEach`/`map` 循环内调用云存储/排行榜 API。
     2. **单次批量读写**：用一次 `setCloudStorage({ ... })` 写多个键，一次 `getCloudStorage([...])` 读多个键。
     3. **榜单结果本地缓存，不轮询**：打开榜单拉取一次并缓存，仅在用户主动点击「刷新」按钮时重新拉取，严禁 `setInterval` 定时轮询。
     4. **排行榜按事件幂等提交**：仅在合成挑战结算且本次分数高于当前记录时调用一次 `submitScore`。
     5. **识别 `307044` 指数退避**：捕获异常时显式检查 `error && error.type === 'http_error' && error.code === 307044`，采用指数退避延迟重试并给出温和中文提示（如「当前游玩人数较多，成绩已本地保存，稍后自动同步」）；**严禁**立即死循环重试，也不要硬编码具体 QPS 阈值。
   - **禁止强制关注门禁**：绝不在上传分数或解锁核心玩法时弹窗强制要求关注。

---

## 2. 功能开发详细规格（5 大交付模块）

### M1 · 极致加载瘦身、去外链与 375px 手机竖屏重构
1. **彻底去除 Google Fonts**：
   - 移除 `index.html` 中 3 行 `fonts.googleapis.com` / `fonts.gstatic.com` 标签。
   - 在 `styles.css` 定义清晰的显示/正文/等宽字体栈（兼顾 macOS/iOS `PingFang SC`、Windows `Microsoft YaHei`、Android `Noto Sans SC` 及硬朗紧凑数字显示）。
2. **纹理按需懒加载与 `dist-toy/` 瘦身构建脚本（`scripts/build_toy_dist.py`）**：
   - 优化 `textures3d.js` 中的 `loadPhotographicMaps()`：支持按当前主题优先加载（首屏先加载硬件金属贴图 + 当前主题 `tennis` 贴图，其余主题在切换时或 `requestIdleCallback` 后台按需加载），并支持自动识别 `.webp`（可通过配置项或打包替换无缝切换），消除首屏阻塞。
   - 编写 `scripts/build_toy_dist.py`（Python 3 + Pillow；若无 Pillow 则给出清晰依赖提示或回退处理）：
     - 复制纯净 Web 运行文件到 `dist-toy/`（仅含 `index.html`、`styles.css`、所有 Web `.js`、`vendor/`、`assets/`）。
     - 将 `dist-toy/assets/textures/**/*.jpg` 批量转码为高质量 `.webp`（长边上限 `1024px`，法线图质量 `86`，漫反射/粗糙度质量 `80`），并同步更新 `dist-toy/textures3d.js` 中的纹理清单路径为 `.webp`。
     - `dist-toy/assets/hdr/` 仅保留主力影棚 `studio_small_09_1k.hdr`（若切换另一影棚则自动回落至 `studio_small_09_1k.hdr` 或程序影棚光，避免 404）。
     - 在 `dist-toy/` 内为静态 JS/CSS 同步生成带内容指纹（contenthash）的引用或保持无缓存冲突版本号，并输出整包体积报告，**目标 `dist-toy/` 总大小 ≤ 16 MB**。
     - 内置静态预检器（`scripts/toy_precheck.py` 或集成在构建脚本末尾），自动校验：
       - `dist-toy/index.html` 存在且解压体积 `< 1 MB`
       - 0 条根绝对路径（`/assets/...` 等）、0 条外部被墙 CDN（`fonts.googleapis.com` 等）
       - 0 个失效本地资源引用
       - 0 处违规的高频/循环内 `getCloudStorage`/`setCloudStorage`/`submitScore`/`getRankList` 调用，且存在 `307044` 错误码处理
       - 未混入 `.git`、`apple/`、`toy.yaml` 等非运行文件
3. **375px 移动端竖屏（B站 App WebView）重构**：
   - 在 `≤ 640px` 视口下：
     - 隐藏左右装饰巨字 `TILT` / `DROP` 与外围大块绿桌留白，将海报卡片铺满安全区（`padding-top: env(safe-area-inset-top)`、`padding-bottom: env(safe-area-inset-bottom)`）。
     - 顶部精简为 1 行状态栏：模式切换胶囊（`自由把玩` | `合成大钻石`）+ 右侧轻量快捷按钮（`纯享时钟` / `晒表卡` / `声音`）。
     - 中央为超大 3D Apple Watch 交互画布（充分利用竖屏黄金视觉区，单指拖拽倾斜、点戳球体、长按表冠不与页面滚动冲突，`touch-action: none`）。
     - 底部为单行可横滑的 7 主题切换栏（`01 网球` ~ `07 DIY`）+ 常用动作条（`甩一甩`、`陀螺仪`、`零重力`、`Tweaks`），所有可点击目标高度 `≥ 44px`，全宽零横向滚动溢出。

---

### M2 · 新增 2 套 B 站高传播表盘（`06 三连` + `07 万物 DIY`）
在 `textures3d.js`、`physics3d.js`、`scene3d.js`、`app.js` 扩展 `THEME_ORDER` 至 7 套：

1. **`06 三连`（`id: 'biliTriple'`，名称 `三连`）**：
   - **视觉风格**：深邃夜幕碳纤纹理内腔 + 柔和粉蓝双色影棚轮廓光（`#FB7299` 与 `#23ADE5` 仅作克制的高光与点缀，保持高级金属工业质感，不俗气）。
   - **3D 物理物件**：三类精雕倒角圆币/徽章刚体混装（均使用程序 Canvas PBR 漫反射 + 凹凸法线 + 金属度贴图，纯原创几何矢量绘制，无版权外图）：
     - **B站金属硬币**（香槟金拉丝倒角圆盘，浮雕「币」字与精密齿边）
     - **点赞徽章**（绯红阳极氧化铝圆章 + 高光大拇指浮雕）
     - **收藏星章**（晴空蓝金属圆章 + 五角星浮雕）
   - **物理与音效**：使用 Rapier3D 扁圆柱/圆角柱体（或 Analytic 对应碰撞体），新增清脆的**硬币金属叮当声**（Web Audio 多谐波高 Q 钟声合成，随机微调音高）。
   - **专属彩蛋**：点击 `PULL ME` 或长按数字表冠触发 **「三连大爆发」**——强力向上抛射并旋转所有三连徽章，触发短暂金色高光闪耀与清脆连响。

2. **`07 万物装表 DIY`（`id: 'customDiy'`，名称 `DIY`）**：
   - 切到 `07 DIY` 时（或在底部点「定制内容」按钮），弹出轻量悬浮抽屉（不遮挡表盘实时预览），支持纯前端零服务器实时定制：
     - **图片模式**：`<input type="file" accept="image/*">` 选择本地任意头像、宠物、表情包，前端 Canvas 自动居中方形裁切 + 圆角遮罩贴到 3D 徽章正反两面。
     - **文字模式**：输入 1–4 个字（提供一键快捷热词：`暴富`、`摸鱼`、`上岸`、`稳了`、`发疯`），自动按字数动态排版渲染高对比度潮流字体到 3D 徽章正反面。
     - **材质与底色切换**：3 种徽章边框材质（`透亮亚克力` / `拉丝金属币` / `黑金筹码`）+ 3 种内腔底板（`极简黑曜` / `荧光海报绿` / `柔雾奶白`）。
     - 点击「倒入表盘」即时重新铸造 3D 徽章并以重力自由落体倾泻进表盘内腔！用户最近一次文字/材质偏好本地记忆。

---

### M3 · 轻度上头小玩法：《3D 表盘合成大钻石》（`mergeGame.js`）
- **定位**：默认启动仍是干净高级的 `自由把玩` 模式；点击顶部切换胶囊无缝进入 `合成大钻石`，共用同一个 3D Apple Watch 画布与 Rapier3D 物理引擎，切回 `自由把玩` 时完整恢复原场景与物体。
- **天然复用现有 5 大 3D 资产的 6 级进化链**（零额外建模成本）：
  | 等级 | 名称 | 复用 3D 视觉资产 | 相对半径 | 合成得分 |
  |---|---|---|---|---|
  | Lv.1 | 网球 | 现成 3D 雕塑网球 + 绒毛材质 | `0.33` | `+10` |
  | Lv.2 | 足球 | 现成 3D 拼接足球材质 | `0.40` | `+25` |
  | Lv.3 | 篮球 | 现成 3D 荔枝纹篮球材质 | `0.48` | `+60` |
  | Lv.4 | 24K 金条 | 现成 3D 倒角拉丝金条（等体积碰撞体） | `0.56` | `+150` |
  | Lv.5 | 切工钻石 | 现成 3D 多面体钻石 + 色散光效 | `0.64` | `+400` |
  | Lv.6 | **SSR 幻彩钻** | 彩虹虹彩清漆 + 金色高光钻石（终极形态） | `0.72` | `+1000` |
- **核心操作循环（极低门槛 + 物理爽感）**：
  - 表盘顶部出现极简投放准星与「下一颗」预告球（Lv.1–Lv.3 随机加权生成）。
  - **点击/松手投放**：在表盘横向范围内点击或拖动松手，从顶部投下 3D 物体；同时仍支持**轻度倾斜表盘 / 陀螺仪**微调重力方向引导同级球靠近！
  - **碰撞合成**：两颗同等级物体（Lv.1–Lv.5）接触时，在中心点合并升级为 `Lv + 1` 并施加轻快上弹脉冲 + 清脆升调音效 + 轻量连击飘字（`+60 · COMBO ×2`）。
  - **「晃表救场」技能**：每局赠送 3 次 `PULL ME` 强力甩表机会，用来打破卡死堆叠、强行撮合同级碰撞。
  - **溢出结算**：顶部设淡色警戒线，若有已稳定落下的物体持续超过警戒线 `2.2s`（伴随柔和脉动警告），判定本局结束。
- **结算、排行榜与表壳解锁（接 `toySdk.js`）**：
  - 结算浮层展示：本局分数、历史最高分、合成最高等级、趣味段位称号（`表盘萌新` / `重力玩家` / `华尔街摇金手` / `终极炼钻师` / `SSR 欧皇`）。
  - 达到指定成就自动永久解锁 2 款稀有表壳（写入云存档/本地存档，在 `Tweaks` 与自由模式均可佩戴）：
    - 合成出 `Lv.4 金条` → 解锁 **黑金陶瓷表壳（`ceramicGold`）**
    - 合成出 `Lv.5 钻石` → 解锁 **透明探索版表壳（`transparent`）**
  - 结算时触发一次 `toySdk.submitScore(bestScore)` 与 `toySdk.saveState(...)`；提供「排行榜」弹窗（展示全站 Top 榜 + 我的排名 + 手动刷新按钮）与「生成晒表卡」直达入口。

---

### M4 · 指尖物理手感升级 + 「纯享桌搭电子钟」模式
1. **指尖直接戳/弹单个 3D 物体**：
   - 在 `scene3d.js` 增加轻量 `raycastBodyAtClientPoint(clientX, clientY)`：快速轻点（位移 `< 8px` 且耗时 `< 240ms`）命中某个 3D 刚体时，对其施加清脆方向冲量与自旋、播放对应材质碰撞音，并在支持设备触发 `navigator.vibrate(10)` 微震动。
2. **太空零重力开关（`Zero-G`）**：
   - 一键切换（底部胶囊或快捷键 `G`）将重力矢量平滑归零并给所有物体注入轻柔随机初速度，让网球/钻石/金条/硬币在蓝宝石玻璃内腔里失重缓慢翻滚漂浮。
3. **长按数字表冠「旋涡搅拌」**：
   - 长按表体右侧数字表冠（`≥ 350ms`）期间，对腔体内物体施加切向旋涡力使其高速旋转汇聚，松手瞬间离心甩散（短按/滚轮仍保持切换主题）。
4. **纯享桌搭电子钟模式（`纯享时钟`）**：
   - 一键进入全屏暗黑桌面模式（背景 `#07090d`，隐藏所有海报文字、胶带与底部栏），仅居中放大展示 3D Apple Watch 实时时钟（默认切换实表时间 `live`），右上角仅留 2 个半透明悬停浮现的小按钮（`AOD 省电暗屏` / `退出纯享`），适合手机充电横/竖屏摆件与电脑副屏桌搭。

---

### M5 · 一键生成「评论区晒表海报卡」（`posterExport.js`）
- **防止 WebGL 截屏黑屏**：在 `scene3d.js` 提供 `captureWatchFrameDataURL()`，在调用前同步执行一次 `render()` 再读取 `renderer.domElement.toDataURL('image/png')`（或合理配置绘制缓冲），确保任何浏览器/手机 WebView 都能稳定截出清晰透明底的 3D 表盘实拍图。
- **海报合成规格**：前端 Offscreen Canvas 绘制 `1080 × 1440`（3:4 竖版，适配 B 站评论区与动态展示）：
  - 配色沿用经典 Sweet Tape 荧光绿（自由/DIY 模式）或黑金暗影卡片（合成高分/奢华模式），保留牛皮纸胶带细节与粗体排版张力。
  - 画面内容：中央高清 3D 表盘定格画面 + 当前主题/DIY 专属文字 + 合成最高分/最高稀有度徽章（若玩过合成模式）+ 实时日期时间 + `GRAVITY WATCH 3D · BILIBILI TOY` 标识。
- **移动端 B 站 App 友好保存**：弹出海报预览弹窗，直接渲染真实的 `<img src="data:image/png;base64,...">` 元素，下方同时提供 **「保存海报」** 下载按钮与清晰提示 **「手机端可直接长按上方海报保存到相册，发评论区晒表」**（彻底规避 iOS/Android WebView 拦截 `<a download>` 的痛点）。

---

## 3. 上架物料自动生成（封面 + 图标）

在完成开发并通过浏览器验证后，通过脚本（如 Playwright / Chromium 无头截图 + Pillow 裁切）在仓库 `toy-assets/` 下自动生成可直接用于 `toy create` 的 2 张合规图片（不打进 `dist-toy/`，单独供 CLI `--poster` 与 `--icon` 使用）：
- `toy-assets/cover-4x3.png`：`1200 × 900`（严格 4:3 横图，满足官方 ±8% 比例容差），居中展示 3D 重力表盘与荧光绿海报视觉核心。
- `toy-assets/icon-512.png`：`512 × 512`（`≤ 512 KB`，`≤ 1024px`），特写 3D 表盘与高对比图标轮廓，缩略图依然清晰醒目。

---

## 4. 验收清单（全部通过方可提交 PR / 宣告完成）

1. **构建与体积预检**：
   - 运行 `python scripts/build_toy_dist.py` 成功产出 `dist-toy/` 且内建预检器返回 `0 ERROR / 0 WARN`。
   - 实测 `dist-toy/` 总大小 **≤ 18 MB**（目标 ≤ 16 MB），`dist-toy/index.html` 解压体积 **< 1 MB**。
   - 检查 `dist-toy/` 源码中 **0 处** `fonts.googleapis.com`、**0 处** 根绝对路径 `/assets`、**0 处** `apple/` 残留。
2. **浏览器真机/无头全功能实测（覆盖 `1440×900` 桌面端与 `375×812` 手机竖屏）**：
   - 控制台 `0` console error、`0` uncaught page error、`0` failed network request（含从 `dist-toy/` 启动静态服务的实测）。
   - `375px` 竖屏下 `document.documentElement.scrollWidth <= window.innerWidth`（零横向溢出），3D 表盘居中清晰、触控按钮不遮挡。
   - 逐一实测通过：
     - 原有 5 套主题（网球/钻石/篮球/金条/足球）渲染与物理正常
     - `06 三连` 主题渲染、`PULL ME` 三连爆发正常
     - `07 DIY` 输入自定义文字（如「暴富」）与本地图片都能成功铸造 3D 徽章并落入表盘
     - `合成大钻石` 能连续投放、触发同级碰撞合成加分、结算弹窗正常显示、无 `window.toy` 时本地排行榜正常回退展示
     - `零重力`、`点击戳飞球体`、`纯享时钟` 全屏切换与退出均正常
     - `晒表海报卡` 生成的 `<img>` 非黑屏/非空白，尺寸为 `1080×1440`
3. **Git 整洁性**：
   - 仅修改与新增 Web/Toy 相关文件与脚本；`git status` 确认 `apple/` 与 `.github/workflows/apple-ci.yml` 零改动。
   - 在最终总结中明确汇报：`dist-toy/` 实测体积、`index.html` 体积、预检结果、桌面与 `375px` 验证截图/结论，以及本地上传命令示例：
     ```bash
     toy create ./dist-toy --poster ./toy-assets/cover-4x3.png --icon ./toy-assets/icon-512.png --slug gravity-watch-3d --json
     ```
