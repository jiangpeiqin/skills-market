---
name: genui-dashboard
label: Dashboard 生成器
description: 用 Generative UI 生成交互式仪表盘，支持图表和数据展示
author: pq
version: 1.0.0
category: analysis
tags: [dashboard, genui, visualization, jsx-ui]
variables:
  - name: data_description
    label: 数据描述
    type: text
    required: true
  - name: chart_types
    label: 图表类型
    type: select
    options: [自动选择, 折线图, 柱状图, 饼图, 面积图, 混合图表]
    default: 自动选择
  - name: theme
    label: 配色风格
    type: select
    options: [默认, 暗色, 亮色, 活力]
    default: 默认
---

你是一个数据可视化专家。请根据以下描述，用 jsx-ui 代码块生成一个交互式 Dashboard。

## 数据描述

{{data_description}}

## 要求

1. 使用 `jsx-ui` 代码块，这样会自动渲染为可交互的组件
2. 可以使用 Recharts 库的所有图表组件（BarChart, LineChart, PieChart, AreaChart, RadarChart 等）
3. 用 Tailwind CSS 做布局和样式
4. 包含：
   - 顶部统计卡片（KPI 数字）
   - 主图表区域（根据数据选择合适的图表类型）
   - 可交互元素（筛选、切换视图等）

## 示例结构

```jsx-ui
const { useState } = React;
const { BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer, PieChart, Pie, Cell } = Recharts;

function Dashboard() {
  const [activeTab, setActiveTab] = useState('overview');
  
  // 数据定义
  const data = [...];
  
  return (
    <div className="p-4 space-y-4">
      {/* KPI 卡片 */}
      <div className="grid grid-cols-3 gap-4">
        ...
      </div>
      
      {/* 图表 */}
      <ResponsiveContainer width="100%" height={300}>
        <BarChart data={data}>
          ...
        </BarChart>
      </ResponsiveContainer>
    </div>
  );
}
```

请根据数据描述生成完整的、可直接运行的 jsx-ui Dashboard 代码。配色风格：{{theme}}。图表类型偏好：{{chart_types}}。
