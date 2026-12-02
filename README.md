<div align="center">

<img src="./assets/ohmy-header.svg" alt="ohmy." width="260">

<h3>Own my life. Oh my life.</h3>
<p>理性规划，感性生活。</p>
</div>

## 开发与交付

### Agent 协作流程

Agent 根据项目规范、个人 Skills 和项目文档开展开发。人工验收通过后，将结果更新到项目文档。

<p align="center">
  <img src="./assets/ohmy-diagram-agent.svg" alt="ohmy. Agent 协作流程" width="720">
</p>

### CI/CD 发布流程

代码推送后，GitHub Actions 负责检查和构建，前后端分别发布到 Vercel 和 Render。

<p align="center">
  <img src="./assets/ohmy-diagram-cicd.svg" alt="ohmy. CI/CD 发布流程" width="720">
</p>

## 项目架构

### 工程架构

ohmy. 采用 Monorepo 统一管理前后端工程。前端采用模块化架构，后端采用模块化单体架构，统一构建与部署。

<p align="center">
  <img src="./assets/ohmy-diagram-engineering.svg" alt="ohmy. 工程架构" width="720">
</p>

### 前端技术底座

前端使用 React 和 TypeScript 编写界面，Vite 负责开发和构建，pnpm 管理依赖。

<p align="center">
  <img src="./assets/ohmy-diagram-frontend.svg" alt="ohmy. 前端技术底座" width="720">
</p>

### 部署架构

本地与云端均采用前后端分离的运行方式，共享同一个 Neon PostgreSQL 数据库。

<p align="center">
  <img src="./assets/ohmy-diagram-deployment.svg" alt="ohmy. 部署架构" width="720">
</p>
