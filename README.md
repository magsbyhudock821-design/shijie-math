# 拾阶 · 数学帮手（手机 / 安卓平板 / iPad 离线 App 包）

内置全部 883 个纯数学知识点与 1,241 条硬先修边，支持直接贴题（文字或照片）调用 DeepSeek 自动拆步并挂接本地图谱，一路追到一年级最底层基石，并附带艾宾浩斯遗忘曲线错题复习与专属画作底布。

## 一、安卓平板 / 手机最简单安装方式（PWA，无需编译）
1. 把 `www/` 目录里的 4 个文件（`index.html`、`manifest.json`、`sw.js`、`icon.svg`）上传到 GitHub Pages 或任意 HTTPS 静态空间。
2. 在安卓平板 Chrome/Edge（或 iPad Safari）打开链接 → 点菜单里的「添加到主屏幕 / 安装应用」。
3. 打开后点右上角「DeepSeek 设置」填入你在 DeepSeek 开放平台申请的 API Key（仅存本机）。之后除“贴新题”那几秒需联网调用 DeepSeek 外，所有做题溯源、错题复习与专属底布全部离线运行。

## 二、打包为安卓原生安装包 (.apk) 或 iOS App（Capacitor）
在电脑终端进入本目录执行：
```bash
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap add android
npx cap sync
npx cap open android   # 用 Android Studio 直接生成 APK 安装到安卓平板/手机
```
