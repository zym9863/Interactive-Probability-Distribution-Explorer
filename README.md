# 概率分布交互式探索器 | Interactive Probability Distribution Explorer

[English](./README_EN.md) | 简体中文

一个基于 Vue 3、TypeScript 和 Chart.js 构建的交互式概率分布可视化工具，帮助用户直观地理解和探索各种概率分布的特性。

## 功能特点

- **多种概率分布支持**：目前支持正态分布和泊松分布，可扩展更多分布类型
- **参数实时调整**：通过滑块直观地调整分布参数，实时查看分布变化
- **概率计算**：计算指定区间内的概率值
- **可视化图表**：使用 Chart.js 绘制高质量的分布图表
- **响应式设计**：适配不同屏幕尺寸的设备

## 技术栈

- **前端框架**：Vue 3
- **开发语言**：TypeScript
- **构建工具**：Vite
- **图表库**：Chart.js
- **样式**：CSS 变量与自定义设计系统

## 快速开始

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

### 构建生产版本

```bash
npm run build
```

### 预览生产版本

```bash
npm run preview
```

## 项目结构

```
src/
├── components/              # 组件目录
│   ├── DistributionSelector.vue  # 分布选择器
│   ├── ParameterAdjuster.vue     # 参数调整器
│   ├── DistributionChart.vue     # 分布图表
│   └── ProbabilityCalculator.vue # 概率计算器
├── App.vue                  # 主应用组件
├── main.ts                  # 应用入口
└── style.css                # 全局样式
```

## 支持的概率分布

1. **正态分布 (Normal Distribution)**
   - 参数：均值 (μ)、标准差 (σ)
   - 特点：钟形曲线，对称分布

2. **泊松分布 (Poisson Distribution)**
   - 参数：λ (单位时间/空间内的平均事件数)
   - 特点：描述单位时间内随机事件发生次数的概率分布

## 未来计划

- 添加更多概率分布类型（如二项分布、指数分布等）
- 增加分布特性的详细说明
- 支持分布参数的数值输入
- 添加多分布对比功能
- 增加数据导出功能

## 许可证

MIT
