# 班级材料清点助手 (PWA 离线版)

## 文件清单
- `index.html`：应用主页面与全部交互逻辑（已关联 `manifest.json` 并自动注册 `sw.js`）
- `manifest.json`：PWA 应用清单文件（配置桌面图标、独立全屏窗口模式、应用名称与主题色）
- `sw.js`：Service Worker 离线缓存脚本（首次访问后自动缓存全部文件，无网络环境下也能秒开）
- `icon-192.png` / `icon-512.png`：手机桌面主屏幕应用图标

## 部署与手机安装步骤
1. **上传托管（任选其一，均免费）**：
   - **Netlify Drop**：打开 `https://app.netlify.com/drop`，直接将解压后的整个文件夹拖入网页，几秒内即可生成 HTTPS 网址。
   - **GitHub Pages**：将这 5 个文件上传至仓库根目录，在 `Settings -> Pages` 中开启部署。
2. **安装到手机桌面**：
   - 用手机浏览器（iOS 用 Safari，安卓用 Chrome/Edge/夸克等）打开生成的 HTTPS 链接。
   - 点击浏览器菜单中的 **「添加到主屏幕」**，即可像原生 App 一样独立全屏运行。
