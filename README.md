# 三福穿搭DNA实验室（SANFU STYLE LAB）

**线上地址：https://3149690366-create.github.io/sanfu-style-lab/**

第 18 届全国大学生广告艺术大赛 · 天津师范大学校赛 **三等奖**
作品编号 Da09-02-013-0003 ｜ 小组成员：陈立佳、李世煜、许金璐

## 是什么

一个纯前端的互动测试网页：场景 → 色彩雷达 → 风格偏好 → 衣橱拖拽 → 输出「穿搭人格」并生成分享海报。
面向三福（SANFU）品牌的年轻人群，把「今天穿什么」翻译成一次可玩的人格测试。

## 技术说明

- 单文件 `index.html`（约 96 KB），HTML + CSS + 原生 JS 全内联，无构建步骤、无 npm 依赖
- 唯一外链是 Google Fonts 的 Noto Sans SC；字体加载失败时自动回退系统字体，玩法与布局不受影响
- 无图片资源依赖，视觉元素由 CSS 渐变、几何与 emoji 构成，整站可直接静态托管

## 更新流程

本站挂在 GitHub Pages（`main` 分支根目录），改完 `index.html` 直接提交并推送，GitHub 自动重新发布，约 1 分钟生效：

    git add -A
    git commit -m "更新说明"
    git push

本机未装独立 Git，使用 GitHub Desktop 自带的 git：
`C:\Users\陈立佳\AppData\Local\GitHubDesktop\app-4.0.0\resources\app\git\cmd\git.exe`

也可以直接用 GitHub Desktop 打开本目录（Add local repository），提交后按 Push origin。

## 与作品集的关系

作品集 `C:\Users\陈立佳\Downloads\portfolio-optimize\enhance2.js` 的案例索引第 05 行指向本地址；
更换域名或仓库名时，同步改那一行，再执行 `node enhance2.js` → `node build.js`，并覆盖桌面 `index.html`。