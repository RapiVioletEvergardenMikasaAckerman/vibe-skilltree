# 技能树可视化 · 技术设计（TECH_DESIGN）

> 5 步流程第 3 步。定技术栈、数据模型、关键技术点。
> 日期：2026-12-15

## 技术栈
- **单文件 HTML**：HTML + CSS + JavaScript 全写在 `v1/index.html`，不拆文件。
- **零依赖**：不用框架、不用 CDN、不用 npm、不引外部库（连线用原生 SVG，不用 D3）。
- **存档**：浏览器 `localStorage`，key 前缀 `vibe-skilltree-`。
- **部署**：GitHub Pages。

## 目录结构
```
技能树可视化/
├── RESEARCH.md         第1步 需求研究
├── PRD.md              第2步 产品需求
├── TECH_DESIGN.md      第3步 技术设计（本文件）
├── AGENTS.md           第4步 AI 战术手册
└── v1/index.html       第5步 MVP：技能树 + 点击解锁 + 存档
```

> 版本惯例沿用番茄钟：每完成一组功能复制一份快照到 `vN/`，最新版最高编号，旧版留作回退。改代码只改最新版。

## 数据模型（核心）

用一个数组描述所有节点，每个节点：
```js
{
  id: 's1-a',            // 唯一 ID
  name: 'Vibe Coding 概念',
  stage: 1,              // 属于第几阶段（1-6）
  requires: [],          // 前置节点 ID 数组，空=无前置
  desc: '...'            // 简短说明（v1 可只用 title 属性显示）
}
```

**状态由纯函数推导**（不存状态，只存"已点亮 ID 集合"）：
```js
// completed: Set<string>，从 localStorage 读出
function getNodeState(node, completed) {
  if (completed.has(node.id)) return 'done';        // 已点亮
  const prereqMet = node.requires.every(r => completed.has(r));
  return prereqMet ? 'available' : 'locked';        // 可点亮 / 未解锁
}
```
> 这样设计的好处：存档只存一个 ID 列表，状态实时算，不会出现"状态和前置不一致"的 Bug。

## 关键技术点

1. **布局**：六个阶段分组，每组用 flex/grid 排节点；阶段之间、节点之间用 `<svg>` 画连线。
   - v1 用**固定坐标 + 绝对定位**，连线用 `<line>` 或 `<path>`，`x1/y1/x2/y2` 按节点中心算。别上自动布局算法（那是 D3 的活，零依赖做起来费劲）。
2. **三态样式**：用 CSS 变量定义主题色；`.done` 实心+发光（box-shadow），`.available` 描边+呼吸动画，`.locked` 灰+`opacity: 0.4`（≥0.4，踩过番茄钟的坑）。
3. **点击解锁**：事件委托绑在树容器上，点击时判断 `state === 'available'` 才允许点亮，防止跳级。
4. **进度条**：`completed.size / nodes.length`，更新宽度百分比和数字。
5. **存档**：点亮后 `completed.add(id)` → `localStorage.setItem('vibe-skilltree-progress', JSON.stringify([...completed]))`；页面加载时读出。
6. **Windows / Git Bash**：本地预览直接双击 `index.html`（file:// 下 localStorage 也能用），或用 Git Bash 起静态服务器；命令行提示一律给 Windows 兼容写法。

## 防 AI 失控（抄 20 章原文的技巧）
- **限定修改范围**：每轮提示词写"仅修改 `vN/index.html` 的 XX 部分，保持其余不变"。
- **模块化**：数据和渲染分开——`NODES` 数组是数据，`render()` 函数负责画，改数据时不动渲染逻辑。
- **小步迭代**：v1 只做 MVP 五项功能，做完验证再进 v2。
- **版本控制**：每版一个快照目录，等于存档点。

## 验收标准（v1）
- [ ] 20 个节点全部渲染，连线正确显示前置关系
- [ ] 初始状态：只有阶段一第一个节点可点亮，其余锁定
- [ ] 点击可点亮节点 → 变已完成 + 后继解锁 + 有视觉反馈
- [ ] 点击未解锁节点无反应（不能跳级）
- [ ] 刷新页面进度不丢
- [ ] 总进度 X / 20 正确更新
- [ ] 手机上不横向溢出
- [ ] 控制台无报错
