# 奶蛙圣诞树 · 星夜圣诞树互动页

> 奶蛙星夜圣诞树互动页 · 金色开场 · 点击粒子扩散（纯前端单文件，离线可用，微信可直接打开）

许可证：MIT · 单文件 HTML · 零依赖 · 离线可用

## 项目简介

「奶蛙圣诞树」是一个**纯前端、单文件**的圣诞互动页面：极光与冰湖之上，圣诞树从湖面的一点金色星火开始，金色光带自上而下扫过、逐层点亮，最终化作冰蓝星夜里的粒子圣诞树，枝头挂满奶蛙与彩球。树成形后，点击（或轻触）画面任意位置，会触发金色流星与奶蛙粒子扩散，约 7 秒后自动回聚，可以反复互动。

整个页面只有一个 HTML 文件（约 491 KB）：奶蛙精灵图、Pinyon Script 字体轮廓、着色器与全部逻辑都内嵌其中，**零外部依赖、零网络请求、离线可用**。双击即可在桌面浏览器打开，也适合直接发到微信里点开。页面左下角还带有一个可点击的「✦ 开源地址」标注，点击会在新标签页打开本仓库，不会误触粒子扩散。

## 效果预览

### 金色开场 → 冰蓝星夜

![金色开场到冰蓝星夜的三段变化](assets/preview-golden-opening.png)

### 星夜横屏 / 竖屏

![星夜横屏与竖屏预览](assets/preview-starry-night.png)

## 在线体验

**直接打开：** <https://naiwa-christmas-tree-oz2p130u9gf.qoder.zone>

- 电脑：任意现代浏览器打开即可。
- 手机 / 微信：把链接发到聊天窗口直接点开；若微信提示「非微信官方网页」等安全提示，点「继续访问」即可，或点右上角「…」→「在默认浏览器打开」。

## 玩法

1. **金色开场（约 10 秒）**：夜色冰湖上，一颗金色星火从湖面升起、划出光轨，金色光带自上而下扫过，粒子圣诞树被逐层点亮，随后由暖金过渡为冰蓝星夜。
2. **点击扩散**：树成形后，页面提示「✦ 轻触画面，释放奶蛙星雨」。点击 / 轻触任意位置（键盘可聚焦后按回车），金色流星划过，奶蛙与星光粒子向四周扩散。
3. **自动回聚**：扩散约 7 秒（7.42 秒）后，粒子自动回聚成树，恢复为可再次点击的状态。
4. **开源地址链接**：页面左下角固定显示「✦ 开源地址：`https://github.com/NaIWaniubi/naiwa-christmas-tree`」（手机竖屏分两行显示），点击会在新标签页打开本仓库；链接已做事件隔离，点它不会触发奶蛙星雨扩散。
5. **小彩蛋**：在地址后加上 `?showcase=1`（如 `index.html?showcase=1`）会进入自动展示模式，无需点击、扩散特效按周期自动循环，适合录屏或大屏展示；系统开启「减少动态效果」时，页面会自动切换为静态观赏模式。

## 本地打开方式

**双击 `index.html`**，用 Chrome / Edge / Safari / Firefox 等现代浏览器打开即可。

- 不需要安装依赖、不需要构建、不需要联网，`file://` 直接可用。
- 也可以把 `index.html` 拖进浏览器窗口，或用任意静态服务器托管（见「部署方式」）。
- 可选音乐版同理：双击 `optional/music-toggle.html`，点左下角「♪ 音乐」手动开启配乐。

## 文件说明

| 路径 | 说明 |
| --- | --- |
| `index.html` | **主入口**，原版互动页 + 左下角开源地址链接。单文件、素材内嵌、零外链；502,455 字节，SHA256 `D62B91DEC2D22CFB85696716F293A951565D1E9E71C227A3F46101494BEAED31`。末尾 4,506 字节为开源地址标注块（样式 + 链接 + 事件隔离脚本），删掉该块即为未加链接的 497,949 字节原版（SHA256 `0679AFB5597E5B6057EFFA27AED442B2615FE718005E5E6452D22B8FF82D4B95`）。 |
| `optional/music-toggle.html` | **可选音乐开关版**（未上线）。在部署版基础上，于 `</body>` 前追加左下角「♪ 音乐」按钮、内嵌 19.06 秒循环 MP3 与一小段控制脚本，并同样带有开源地址链接（桌面 / 横屏位于音乐按钮正上方 8px）；原版动画逻辑未改动，默认静音，需手动点击开启。1,013,946 字节，SHA256 `B6950F7060EF5B80482ADFA2C4BFA3A512EA0916C6E5F0AF0829A36AC705A204`。 |
| `assets/preview-golden-opening.png` | 金色开场 → 冰蓝星夜三阶段预览图（1632×960）。 |
| `assets/preview-starry-night.png` | 星夜横屏 / 竖屏预览图（2030×864）。 |
| `LICENSE` | MIT 许可证。 |
| `README.md` | 项目说明。 |

> 横 / 竖屏成片视频体积较大（约 52–65 MB / 个），不进入 Git 历史，统一放在 [Releases v1.0.0](https://github.com/NaIWaniubi/naiwa-christmas-tree/releases/tag/v1.0.0) 下载（v1.1.0 仅更新网页文件，视频未改动）。

## 视频下载（Release v1.0.0）

| 视频 | 分辨率 | 时长 / 帧率 | 配乐 | 大小 |
| --- | --- | --- | --- | --- |
| [横屏 · 配乐版](https://github.com/NaIWaniubi/naiwa-christmas-tree/releases/download/v1.0.0/naiwa-christmas-tree-landscape-music.mp4) | 1920×1080 | 34s / 30fps | AAC 48kHz 立体声 | 约 65 MB |
| [竖屏 · 配乐版](https://github.com/NaIWaniubi/naiwa-christmas-tree/releases/download/v1.0.0/naiwa-christmas-tree-portrait-music.mp4) | 1080×1920 | 34s / 30fps | AAC 48kHz 立体声 | 约 53 MB |
| [横屏 · 无声版](https://github.com/NaIWaniubi/naiwa-christmas-tree/releases/download/v1.0.0/naiwa-christmas-tree-landscape-silent.mp4) | 1920×1080 | 34s / 30fps | 无 | 约 64 MB |
| [竖屏 · 无声版](https://github.com/NaIWaniubi/naiwa-christmas-tree/releases/download/v1.0.0/naiwa-christmas-tree-portrait-silent.mp4) | 1080×1920 | 34s / 30fps | 无 | 约 52 MB |

- 视频均为 H.264 High / yuv420p，MP4 封装；配乐版仅新增 AAC 音轨，画面未重编码。
- 配乐素材由项目作者提供，仅供演示，详见「版权与隐私」。

## 技术栈

- **纯 HTML + CSS + 原生 JavaScript**：零第三方库、零构建步骤、零外部请求；没有 `fetch` / XHR / WebSocket、没有 Cookie / 本地存储 / 统计埋点。
- **WebGL2 粒子渲染**：约 14 万粒子（树体 124,100、地面光环 14,600、花环 2,480，另有湖面粒子），自定义 GLSL 顶点 / 片元着色器，以及 Bloom 泛光后处理（提取 → 模糊 → 合成）。
- **Canvas 2D**：绘制极光夜空、光晕、雪花、标题与叠加光效；WebGL 初始化失败时自动降级到 Canvas 2D 渲染。
- **内嵌素材**：奶蛙精灵图（8 档分辨率 PNG，最大 560×434）、Pinyon Script 字体轮廓（SIL OFL 1.1，已转为路径，无需加载字体）全部以 data URI / 代码内嵌。
- **交互与无障碍**：全屏透明 `<button>` 承接点击、触摸与键盘回车，带 `aria-label` 状态说明与焦点样式；遵循 `prefers-reduced-motion`。左下角开源地址链接（`#repo-link`）带 `aria-label` 与焦点样式，`pointerdown` / `click` 阻止冒泡，不触发扩散。
- **可选版音频**：内嵌 19.06 秒循环 MP3（base64 data URI），通过 `<audio>` 播放，不依赖 Web Audio。

## 兼容性

| 环境 | 状态 | 说明 |
| --- | --- | --- |
| 桌面浏览器 | ✅ 已验证 | Chromium 内核（Chrome / Edge）离线实测 1920×1080、1280×720；Firefox / Safari 等支持 WebGL2 的现代浏览器均可运行。 |
| 手机竖屏 | ✅ 已验证 | 390×844、DPR=2、触屏模拟：满幅竖屏构图，无横向 / 纵向溢出。 |
| 微信内置浏览器 | ⚠️ 模拟验证 | 以微信 iOS UA + 触屏模拟测试通过（零外部请求、无控制台报错）；**未做真机微信测试**，见「已知限制」。 |
| 无 WebGL2 的旧环境 | ✅ 自动降级 | 自动切换到 Canvas 2D 渲染；系统开启「减少动态效果」时显示静态观赏画面。 |
| 开源地址链接布局 | ✅ 已验证 | 19 个视口 × 两版共 38 组离线几何审计全部通过：桌面单行、手机竖屏两行，无溢出、不遮挡提示 / 音乐按钮 / 右下角角标；点击不触发扩散。 |

## 已知限制

- **未做真机微信测试**：目前仅在桌面 Chromium 中以微信 UA + 触屏模拟验证，iOS / Android 真机微信尚未实测；部分微信版本可能弹出「非微信官方网页」提示，点「继续访问」即可。
- **配乐为 19–21 秒循环交叉淡化**：配乐素材是项目作者提供的 21 秒音频，成片把该片段循环一次（在 19.0–21.0 秒做 2 秒等功率交叉淡化）后裁到 34 秒并在结尾淡出；并非完整原创曲目，听感未经人工试听校对。
- **网页音乐默认关闭**：受浏览器自动播放策略限制，可选音乐版的配乐不会自动播放，需要手动点击左下角「♪ 音乐」；页面切到后台时音频不会自动暂停；可选音乐版未部署到线上，线上仍是原版（无配乐、无音乐按钮，带开源地址链接）。
- **配乐版权状态无法确认**：配乐素材由项目作者提供，仅供演示；如权利人认为不妥，请联系删除（见「版权与隐私」）。
- **性能**：粒子量较大，低端机或旧设备可能掉帧；渲染高度上限为 1080（`maxRenderHeight`），高分屏不会按物理分辨率全量渲染。
- **视频体积**：单个视频约 52–65 MB，因此只放在 GitHub Releases，不进入 Git 历史。
- **开源地址链接**：链接硬编码指向本仓库，若仓库改名或迁移需同步修改 HTML 中的链接块。

## 部署方式

页面是纯静态单文件，无需构建：

- **GitHub Pages**：仓库 `Settings → Pages → Deploy from a branch`，选择 `main` 分支根目录，保存后访问 `https://<你的用户名>.github.io/naiwa-christmas-tree/`。
- **任意静态托管**：把 `index.html` 放到站点根目录即可（Vercel / Netlify / Cloudflare Pages / 对象存储 / Nginx 均可）。
- **可选音乐版**：如需带音乐按钮的版本，用 `optional/music-toggle.html` 替换站点入口文件即可（注意：该文件内嵌配乐素材）。
- **微信分享**：直接分享 HTTPS 链接即可；当前线上示例：<https://naiwa-christmas-tree-oz2p130u9gf.qoder.zone>。

## 版本记录

- **v1.1.0**（2026-12-26）：`index.html` 与 `optional/music-toggle.html` 末尾新增左下角「✦ 开源地址」链接块（4,506 字节）——桌面 / 横屏单行显示标签与完整网址，手机竖屏（宽 ≤ 480px）分两行显示；点击在新标签页打开本仓库且不触发扩散。除末尾链接块外与原版逐字节一致，动画逻辑与视频未改动。
- **v1.0.0**（2026-12-25）：首个公开版本，含原版互动页（497,949 字节）、可选音乐开关版、预览图与 4 个视频（见 [v1.0.0 Release](https://github.com/NaIWaniubi/naiwa-christmas-tree/releases/tag/v1.0.0)）。

## 版权与隐私

- **代码许可**：本项目代码以 [MIT License](LICENSE) 开源。
- **字体**：内嵌的 Pinyon Script 字体轮廓版权归 The Pinyon Project Authors 所有，以 SIL Open Font License 1.1 授权，许可全文已保留在 `index.html` 中。
- **配乐**：配乐素材由项目作者提供，仅供演示；项目维护者无法确认其原始版权归属。如你是权利人并希望下架相关内容，请提 Issue 联系。
- **隐私**：页面不收集任何数据，无 Cookie、无统计埋点、无外部请求；所有素材内嵌，可完全离线运行。仓库中不含本机路径、用户名、Token 或站点内部 ID。

## License

[MIT](LICENSE)
