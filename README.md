# 认知日报 · 部署与日常更新指南

本目录包含可直接部署到 **GitHub Pages** 或 **Cloudflare Pages** 的静态文件：

- `index.html`：纯原生 CSS/JS 网页（零外部 CDN 依赖）
- `issues.json`：所有文章数据（已内置第 001～006 期，含来源标签 `Gemini`）

## 一、部署上线（2 分钟完成）

### 方式 A：GitHub Pages（最省事）
1. 在 GitHub 新建一个仓库（例如 `cognitive-daily`），把 `index.html` 和 `issues.json` 上传到仓库根目录。
2. 进入仓库 **Settings → Pages**。
3. Source 选择 **Deploy from a branch**，分支选 `main` / `/ (root)`，点击 **Save**。
4. 等待约 1 分钟，打开 GitHub 提供的网址即可在手机和电脑同步阅读。

### 方式 B：Cloudflare Pages（国内访问更稳）
1. 登录 Cloudflare → **Workers & Pages → Create → Pages → Connect to Git**（也可选择 Direct Upload 直接拖入文件夹）。
2. 构建设置留空（无需 Build command，Output directory 填 `.`）。
3. 部署完成即可获得免费 `https://*.pages.dev` 网址。

## 二、以后每天怎么加新文章（多端同步）

1. **浏览器快速预览**：打开你的线上网址，点右上角 **`＋ 导入`**，直接粘贴 GPT / Gemini / WorkBuddy / 豆包生成的 JSON 代码块入库阅读。
2. **同步到所有设备**：在「＋ 导入」弹窗里点 **`导出 issues.json`**，下载合并后的完整文件，回到 GitHub 仓库覆盖上传 `issues.json`（提交 Commit）。
3. 等待约 30～60 秒，手机、平板、电脑刷新网址就能自动看到最新全部文章。

> 提示：请不要直接双击本地 `index.html` 打开（浏览器安全策略会阻止 `file://` 协议读取 `issues.json`）。如在本地调试，可在终端运行 `python3 -m http.server 8000` 后访问 `http://localhost:8000`。
