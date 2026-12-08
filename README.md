# 云间藏星 · 独立部署版

## 文件

- `index.html`：完整网页源码，包含样式、Canvas 粒子动画、星链物理模拟和 Web Audio 音效。
- `README.md`：运行与部署说明。

## 直接预览

用 Chrome、Safari 或 Edge 打开 `index.html`。

也可以在本文件夹打开终端，运行：

```sh
python3 -m http.server 8080
```

然后访问 http://localhost:8080 。

## 部署到其他平台

这是纯静态网页，不需要 Node.js、npm、构建命令、数据库、API Key 或环境变量。

把 `index.html` 放在网站根目录；部署平台如果要求发布目录，选择包含 `index.html` 的文件夹。

- 支持文件夹上传的平台：上传本文件夹，或只上传 `index.html`。
- GitHub Pages：把 `index.html` 放入仓库，启用 Pages，并选择对应分支和根目录。
- Vercel、Netlify、Cloudflare Pages 等：选择静态站点，不设置构建命令，发布目录设为 `.`（或按平台要求选择本文件夹）。
- 自有服务器：把 `index.html` 上传到 Web 服务的静态目录。

## 交互与声音

- 鼠标经过星链：链子摆动，并触发水晶风铃声。
- 点击画面：启动手碟背景旋律，并播放点击音效。
- 键盘：聚焦画面后，按回车或空格也能启动声音。
- 浏览器限制自动播放，因此首次打开时需要点击画面才能播放声音。
- 系统开启“减少动态效果”时，页面会尊重该设置，默认显示静止画面。

## 修改源码

所有代码都在 `index.html` 中，可直接用文本编辑器修改：

- 背景颜色：`render()` 中的 `bg.addColorStop(...)`。
- 云朵颜色：`palettes` 和 `fogSprites`。
- 星链摆动：`simulate()` 和 `pointermove` 事件。
- 手碟背景：`scheduleBackground()`、`chime()`。
- 链子铃声：`crystalBell()`。
- 总音量：`ensureAudio()` 中的 `master.gain.value`（当前为 0.45）。

图形与音效均由代码生成，没有外部图片、音频文件或 CDN 依赖。此打包版本不包含原托管平台的账号、凭据、Git 历史或专属部署配置。
