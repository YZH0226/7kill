# 站点部署说明（GitHub Pages）

这个目录本身就是一份可以直接推到 GitHub 的静态站点仓库：本地已 `git init`，分支 `main`，已有 2 次提交，不需要任何构建步骤。

## 当前状态

| 项目 | 状态 |
| --- | --- |
| 站点内容 | 已包含 2.0.5 全部改动，含「适配常规直屏手机」那次调整（消除横向溢出、竖屏样机比例、角色卡技能两行、触屏 hover、开发者卡换行） |
| 与源页面同步 | 已同步，`index.html` 由 `..\website\七班杀介绍站.html` 生成，一致 |
| 工作区 | 干净，没有未提交改动 |
| 远程仓库 | **尚未配置**，只差这一步 |

## 目录结构

```
qiban-sha-site/
├─ index.html          首页（介绍站正文，样式与脚本全部内联）
├─ app_icon.png        网站图标 / 分享图标
├─ qibansha-v2.0.5.apk 安卓安装包（下载按钮指向它）
├─ .nojekyll           关闭 GitHub 的 Jekyll 处理，保证资源按原样发布
├─ .gitattributes      PNG / APK 按二进制处理，文本统一 LF
├─ .gitignore          忽略系统杂项
└─ README.md           本说明
```

## 发布：三步

### 第 1 步：在 GitHub 建仓库

新建仓库，名字建议 `qiban-sha`，可见性选 **Public**（Pages 免费版只支持公开仓库）。**不要**勾选自动生成 README，保持空仓库。

### 第 2 步：配置远程并推送

```powershell
cd "E:\项目\AI+项目\七班杀\七班杀APP安卓版\qiban-sha-v2.0.5-src\qiban-sha-site"
git remote add origin https://github.com/<你的用户名>/qiban-sha.git
git push -u origin main
```

首次推送会弹出浏览器登录 GitHub（本机已有 Git 凭据管理器），授权后即可。

### 第 3 步：打开 Pages

仓库 **Settings → Pages** → Source 选 **Deploy from a branch** → Branch 选 `main`、目录 `/ (root)` → Save。

等页面顶部出现 `Your site is live at ...`，访问：

```
https://<你的用户名>.github.io/qiban-sha/
```

## 推送失败怎么办

本机实测：`git` 访问 github.com 时 TLS 握手失败（`schannel: failed to receive handshake`），但浏览器和 `curl` 能正常访问。原因是本机把 github.com 解析到了 `20.247.166.64`（不是 GitHub 的真实 IP，属于 DNS 被污染），所以命令行 git 连不上，网页却能打开。

三个可选做法，任选其一：

1. **用网页上传（最省事）**：仓库页 → **Add file → Upload files**，把本目录 6 个文件（含 `.nojekyll`）拖进去提交即可，效果和 push 完全一样。
2. **开代理/VPN 后再 push**：
   ```powershell
   git config --global http.proxy http://127.0.0.1:7890   # 换成你自己代理的端口
   git push -u origin main
   ```
3. **改 hosts 指向真实 IP**：把 `20.205.243.166 github.com` 加进 `C:\Windows\System32\drivers\etc\hosts`（需要管理员权限），GitHub 会不定期换 IP，失效时要更新。

## 后续更新内容

改动源页面后，用同步脚本重新生成部署页，再提交推送：

```powershell
cd "E:\项目\AI+项目\七班杀\七班杀APP安卓版\qiban-sha-v2.0.5-src"
pwsh -File .\sync_site.ps1
cd .\qiban-sha-site
git add -A
git commit -m "更新站点"
git push
```

`sync_site.ps1` 做三件上线必需的事：安装包链接改成 ASCII 文件名、移除已失效的外部字体、修正失效的 CSS 变量名。不要再手动把 `七班杀介绍站.html` 复制成 `index.html`，否则这三处会被还原。

换新版安装包：把新 APK 命名成 `qibansha-v2.0.5.apk` 覆盖同名文件，连同 `index.html` 一起提交推送即可。

## 部署后要确认的三件事

- **安卓包能下载**：首页两个「下载安卓版」按钮指向 `qibansha-v2.0.5.apk`（4.4 MB，远低于 GitHub 单文件 100 MB 上限）。按钮上显示的名字仍是中文 `七班杀-v2.0.5.apk`。
- **图标正常**：`app_icon.png` 与 `index.html` 必须同目录，路径是相对引用。
- **首次访问 404**：Pages 首次发布有几十秒到两分钟延迟，确认显示 `Your site is live at ...` 后再刷新，别急着判断失败。

## 可选：自定义域名

仓库 **Settings → Pages → Custom domain** 填入域名，在域名服务商处添加 CNAME 记录指向 `<你的用户名>.github.io`，勾选 Enforce HTTPS。仓库根目录会自动生成 `CNAME` 文件，不要删除。

## 说明

- 纯静态、无后端、无外部依赖，Vercel / Netlify / Cloudflare Pages 也能直接部署。
- 页面自检结果：桌面 1280px 与手机 390px 视口下均无横向溢出，首屏、数据条、样机、导航、汉堡菜单正常。
- 访问统计、评论区如需添加，建议用 Google Analytics、Giscus 等静态服务，不要引入需要服务端的代码。
