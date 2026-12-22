# LoopForge-Demo

LoopForge 方法论的静态学习站 Demo。站点用五个内容页面介绍设计思想、核心能力、标准交付流程、工作方式和快速上手方式，面向希望理解“人与 AI 如何把想法变成可验收交付”的开发者。

## 目录结构

- `.nojekyll`：让 GitHub Pages 直接发布静态文件，不经过 Jekyll 处理。
- `assets/`：全站共用的 `site.css` 样式和 `site.js` 交互脚本。
- `index.html`：学习中心首页与五站式学习路线入口。
- `mindset.html`：工作方式与决策方式说明。
- `modules.html`：工作区、SOP、角色、技能、需求和 Git 交付等核心能力。
- `philosophy.html`：LoopForge 的设计思想与取舍。
- `sop.html`：八节点标准交付流程与三档审批权限。
- `start.html`：快速上手说明与实战案例。

## 用法 / 入口

- 直接用浏览器打开 `index.html`，通过顶部导航进入其余五个页面。
- 本地预览：仓库是纯静态站点，可在仓库根目录使用任意静态文件服务器；仓库本身没有构建脚本或依赖安装命令。
- 发布入口：仓库包含 `.nojekyll`，可作为 GitHub Pages 静态站点发布；是否已启用 Pages 需以仓库设置为准。

## 当前状态

- 最近一次 `main` 提交时间为 2026-11-23，内容为快速上手页新增个人工作台实战案例。
- GitHub 仓库体积约 154 KB；递归树中共有 9 个文件、约 76.1 KB 文件内容。
- 当前是纯 HTML、CSS、JavaScript 静态 Demo，没有构建流程和后端服务。
- 仓库为公开仓库，未归档。
