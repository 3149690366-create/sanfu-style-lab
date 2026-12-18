# 三福穿搭DNA实验室（SANFU STYLE LAB）

第 18 届全国大学生广告艺术大赛 · 天津师范大学校赛 **三等奖**
作者编号 F06 系列中的互动类作品 Da09-02-013-0003（作品名《三福穿搭DNA实验室》）
小组成员：陈立佳、李世煜、许金璐

## 是什么

一个纯前端的互动测试网页：场景 → 色彩雷达 → 风格偏好 → 衣橱拖拽 → 输出「穿搭人格」并生成分享海报。
面向三福（SANFU）品牌的年轻人群，把「今天穿什么」翻译成一次可玩的人格测试。

## 技术说明

- 单文件 `index.html`（约 96 KB），HTML + CSS + 原生 JS 全内联，无构建步骤、无 npm 依赖
- 唯一外链是 Google Fonts 的 Noto Sans SC；字体加载失败时自动回退系统字体，玩法与布局不受影响
- 无图片资源依赖，视觉元素由 CSS 渐变、几何与 emoji 构成，因此整站可直接静态托管

## 怎么部署（GitHub Pages）

方式 A · 网页上传（最省事）
1. GitHub 新建公开仓库 `sanfu-style-lab`，不要勾选任何初始化文件
2. 仓库页 Add file → Upload files，把本目录里的 `index.html` 拖进去 → Commit changes
3. Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main` / `(root)` → Save
4. 等 1 分钟左右，地址为：https://3149690366-create.github.io/sanfu-style-lab/

方式 B · GitHub Desktop（本地已装，推荐日常更新用）
1. GitHub Desktop → File → Add local repository → 选本目录（已初始化好 git 仓库并完成首次提交）
2. 顶部 Publish repository → 名称填 `sanfu-style-lab` → 取消勾选 Keep this code private → Publish
3. 网页端 Settings → Pages 按上面第 3 步开启

## 部署后

把作品集 `C:\Users\陈立佳\Downloads\portfolio-optimize\enhance2.js` 里的
`https://dkfile.net/Cheyu/sanfu-style-lab-share.html`
替换成新的 GitHub Pages 地址，再依次执行 `node enhance2.js`、`node build.js`，并覆盖桌面 `index.html`。