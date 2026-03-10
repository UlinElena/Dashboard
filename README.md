# 具身智能 Benchmark 调研 Dashboard

Embodied AI Benchmark Research Dashboard - 用于展示具身智能 benchmark 论文的结构化信息及 task-level 数据，适合组会汇报与调研总结。

## 技术栈

- React 19 + TypeScript + Vite
- Tailwind CSS v4
- Recharts
- Lucide React Icons

## 快速开始

```bash
cd dashboard
npm install
npm run dev
```

访问 http://localhost:5173 查看 dashboard。

## 数据结构

### Paper-level JSON (`src/data/alfred.json`)

记录 benchmark 论文整体信息：title、summary、design philosophy、environment、tasks、evaluation、insights 等。

### Task-level JSON

- **ALFRED**：`src/data/alfred_tasks.json`，从 `alfred_unique_goals.csv` 转换
- **BEHAVIOR-1K**：`src/data/behavior1k_tasks.json`，从 `behavior1k_activities.json` 转换

### 更新 Task 数据

**ALFRED**：当 `../alfred/alfred_unique_goals.csv` 更新后：

```bash
npm run convert-csv
```

**BEHAVIOR-1K**：当 `../BEHAVIOR-1K/behavior1k_activities.json` 更新后：

```bash
npm run convert-behavior1k
```

## 扩展新 Benchmark

1. 在 `src/data/` 下新增 `{id}.json`（paper 信息）和 `{id}_tasks.json`（task 数据）
2. 在 `src/hooks/useBenchmarkData.ts` 中增加静态导入和 PAPERS/TASKS 映射
3. 在 `App.tsx` 的 `AVAILABLE_BENCHMARKS` 中增加新项

## 页面模块

- **Header**：标题、作者、KPI 卡片（场景数、任务数、轨迹数、标注数）
- **Benchmark Overview**：一句话摘要、设计哲学、benchmark 目标
- **Environment & Scenes**：环境类型、场景类别（Kitchen/Bathroom/Bedroom/Living Room）
- **Tasks & Capability Coverage**：任务分类、task_type 分布图、split 分布图
- **Task Explorer**：可筛选表格，支持 goal 搜索、split/task_type/scene_num 筛选，点击行查看详情
- **Insights for Our Benchmark**：优势、局限、可借鉴设计、与自研的差距
- **Raw Data Viewer**：可折叠查看 paper JSON 与 task JSON 原文
