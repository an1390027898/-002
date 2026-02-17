# 婚礼管家（离线可用 · PWA）

一个面向婚礼管家的轻量工作台：**档期 / 客户 / 清单 / 风俗导航**，支持手机卡片模式、离线使用、本地保存与导入导出备份。

## 在线访问（GitHub Pages）
Pages 地址示例：`https://你的用户名.github.io/仓库名/`

> 你当前地址是 `https://an1390027898.github.io/-/`（仓库名是 `-`）。  
> 建议把仓库名改成 `wedding-butler` 或 `hunli-guanjia`，链接会更好看、更专业。

### 开启 Pages
1. 仓库 → **Settings → Pages**
2. Source：`Deploy from a branch`
3. Branch：`main`
4. Folder：`/docs`
5. 保存后等待 1-3 分钟即可访问

## iPhone 像 App 一样安装（免费）
1. Safari 打开 Pages 地址
2. 分享 → **添加到主屏幕**
3. 以后从桌面图标打开（支持离线）

## 数据备份（强烈建议）
- 应用内：**导出 / 导入**
- 建议把备份 JSON 存到：**文件 App → iCloud Drive**（换手机也能导入）

## 目录结构
- `docs/`：GitHub Pages 站点目录（入口 `docs/index.html`）
- `docs/sw.js`：离线缓存（Service Worker）
- `docs/manifest.webmanifest`：PWA 配置
- `docs/assets/`：图标 & 分享预览图（PNG）
- `versions/`：历史单文件备份（可选）
