# 语言猫 English Step

面向零基础学习者的安卓友好型深色简约英语学习应用（React + TypeScript + Vite + Tailwind CSS v4）。

## 核心功能

- **首页**：猫咪吉祥物陪伴、连续打卡天数、今日目标进度、下一课快速继续与最近 7 天轨迹。
- **课程**：5 大渐进单元共 16 节互动课程（从 **26 个英文字母**与**零基础问候**开始），内置交互式 A–Z 字母发音速查板、Web Speech API 朗读（支持美音/英音与慢速跟读）及随堂小测验。
- **个人单词本**：支持收藏/取消收藏、自定义添加单词、搜索与按状态筛选，并内置 **3D 翻卡复习**与轻量化间隔重复调度。
- **打卡**：月度日历打卡记录、今日状态与心得日志、近 7 天词量统计图。
- **个人中心**：学习目标与发音设置、成就系统、学习记录 JSON 导出/恢复、完整源码 ZIP 下载与重置功能。

## 本地开发与构建

```bash
npm install
npm run dev      # 启动开发服务器（端口 3000）
npm run lint     # TypeScript 类型检查
npm run build    # 生成生产静态文件 dist/
```

## 部署为独立网页

执行 `npm run build` 后，将生成的 `dist/` 目录直接上传至任意静态托管服务即可（如 Cloudflare Pages、Vercel、Netlify、Nginx 或 GitHub Pages），无需后端数据库。

## 打包为 Android APK（Capacitor）

```bash
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init "语言猫 English Step" com.englishstep.app --web-dir=dist
npm run build
npx cap add android
npx cap sync
npx cap open android
```

在 Android Studio 中点击 `Build -> Build Bundle(s) / APK(s) -> Build APK(s)` 即可导出安装包。
