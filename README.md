# 站点部署说明（GitHub Pages）

这个目录本身就是一份可以直接推到 GitHub 的静态站点仓库，不需要任何构建步骤。

## 目录结构

```
qiban-sha-site/
├─ index.html          首页（介绍站正文，样式与脚本全部内联）
├─ app_icon.png        网站图标 / 分享图标
├─ qibansha-v2.0.5.apk 安卓安装包（下载按钮指向它）
├─ .nojekyll           关闭 GitHub 的 Jekyll 处理，保证资源按原样发布
└─ README.md           本说明
```

## 方式一：网页操作（不用命令行）

1. 在 GitHub 新建仓库，例如 `qiban-sha`，可见性选 **Public**（Pages 免费版要求公开仓库；私有仓库需 Pro/Team）。
2. 进入仓库 → **Add file → Upload files**，把本目录下所有文件拖进去（`.nojekyll` 也要上传），提交。
3. 仓库 → **Settings → Pages**：
   - Source 选 **Deploy from a branch**
   - Branch 选 `main`，目录选 `/ (root)` → Save
4. 等 1～2 分钟，访问 `https://<你的用户名>.github.io/qiban-sha/`。

如果想把仓库根目录留给源码、只发布站点，可以改为放在 `docs/` 目录：把文件移进 `docs/`，然后在 Pages 里把目录选成 `/docs`。

## 方式二：命令行推送

```powershell
cd "E:\项目\AI+项目\七班杀\七班杀APP安卓版\qiban-sha-v2.0.5-src\qiban-sha-site"
git init -b main
git add -A
git commit -m "七班杀介绍站 2.0.5"
git remote add origin https://github.com/<你的用户名>/qiban-sha.git
git push -u origin main
```

推送后在 **Settings → Pages** 里同样把分支设为 `main`、目录 `/ (root)`。

如果已经有仓库，只用 `git add -A && git commit -m "更新站点" && git push` 即可，Pages 会自动重新发布。

## 部署后要确认的三件事

- **安卓包能下载**：首页两个「下载安卓版」按钮指向 `qibansha-v2.0.5.apk`。APK 有 4.4 MB，远低于 GitHub 单文件 100 MB 上限；但超过 50 MB 会提示，这里不存在该问题。
- **图标正常**：`app_icon.png` 与 `index.html` 必须同目录，路径是相对引用。
- **首次访问 404**：Pages 首次发布会有几十秒到两分钟的延迟；确认 Pages 页面顶部显示 `Your site is live at ...` 后再刷新。

## 后续更新内容

- 换新版安装包：把新 APK 命名为 `qibansha-v2.0.5.apk` 覆盖同名文件（或改名后同步修改 `index.html` 中两处 `href` / `download`），再提交推送。
- 站点样式、文案、脚本都在 `index.html` 里，直接编辑这一个文件即可。

## 可选：自定义域名

仓库 **Settings → Pages → Custom domain** 填入域名，并在域名服务商处添加 CNAME 记录指向 `<你的用户名>.github.io`，勾选 Enforce HTTPS。仓库根目录会自动生成 `CNAME` 文件，不要删除。

## 说明

- 页面没有后端、没有数据库、没有外部依赖，纯静态，任何静态托管（Vercel / Netlify / Cloudflare Pages）都能直接部署。
- 原文件里指向 `miaoda.feishu.cn` 的字体样式表已不可用（返回 404），打包时已移除；页面改用系统中文字体栈，显示正常且加载更快。
- 访问统计、评论区等如需添加，建议用第三方静态服务（如 Google Analytics、Giscus），不要引入需要服务端的代码。
