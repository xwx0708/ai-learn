# AI 原理教室（ai-learn）

面向零基础读者的**纯前端 AI 原理中文图解教学网站**，用通俗语言和手绘风格 SVG 图解讲清神经网络、模型训练、主流深度学习架构与大语言模型内部运作机制。

- **在线访问**：https://xwx0708.github.io/ai-learn/

---

## 这是什么 / 解决什么问题

市面上多数 AI 资料要么停留在泛泛科普（只讲故事不讲机制），要么一上来就堆砌线性代数和代码公式，初学者很难建立直觉。本项目以权威教材为准确性基准，将核心原理拆解为循序渐进的 6 个图文模块，全部图解均由代码绘制为清晰可缩放的 SVG 组件：

| 页面 / 路由 | 内容概览 |
|---|---|
| **首页全景（`Home.tsx`）** | 用一张全景图对比“推理（使用时）”与“训练（学成时）”两条主线，建立全局心智模型 |
| **基础概念（`Basics.tsx`）** | 什么是神经网络、神经元、权重/偏置、激活函数与多层表示 |
| **模型如何学习（`Learning.tsx`）** | 前向预测、损失函数、反向传播与梯度下降的直觉图解与手算示例（`WorkedExample`） |
| **主流架构（`Architectures.tsx`）** | CNN、RNN、Transformer、扩散模型（Diffusion）与混合专家（MoE）的核心结构与适用场景 |
| **大模型内部（`Inside.tsx`）** | 分词（Tokenization）、词嵌入、自注意力机制（Q/K/V）分步拆解与自回归生成 |
| **学习路径（`Path.tsx`）** | 给零基础读者的进阶路线与延伸资料建议 |
| **名词词典（`Glossary.tsx`）** | 收录 **58 个 AI 核心术语**（`src/data/glossary.ts`），每个术语附通俗类比与精准释义 |

---

## 内容准确性基准

文字与图解逻辑参考以下公开权威教材与经典可视化资料，并改写为零基础可读的中文表达：
- 《动手学深度学习》（[d2l.ai](https://d2l.ai)）
- *Understanding Deep Learning*（Simon J. D. Prince）
- 3Blue1Brown 神经网络与 Transformer 系列
- *The Illustrated Transformer*（Jay Alammar）

---

## 技术栈与本地运行

- **技术栈**：React 19 + TypeScript + Vite + Tailwind CSS + React Router（纯静态前端，无后端服务，部署于 GitHub Pages）。

```bash
npm install
npm run dev      # 启动本地开发预览
npm run build    # TypeScript 类型检查 + 生产构建
npm run preview  # 预览构建产物
```

---

## 客观说明与当前定位

- 本项目定位为**概念建立与可视化入门教材**，不包含在线代码运行沙箱或 PyTorch 实战训练代码；适合作为阅读论文或动手写代码前的原理导读。
