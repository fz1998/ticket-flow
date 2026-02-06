# Ticket Flow

视频SDK技术支持在线表单系统

## 项目简介

这是一个轻量级的技术支持工单系统，主要用于视频SDK的技术支持管理。系统支持客户通过微信链接提交支持申请，支持团队通过管理端处理工单，并通过钉钉机器人接收新工单通知。

## 功能特性

- ✅ 在线表单提交（支持快速通道和标准流程）
- ✅ 工单管理和搜索
- ✅ 钉钉机器人通知
- ✅ 文件上传（日志、截图）
- ✅ 工单状态跟踪
- ✅ 数据统计分析（v2.0）

## 技术栈

### 前端
- Vue.js 3
- Element Plus
- Vite
- Pinia
- Vue Router

### 后端
- FastAPI
- SQLAlchemy
- Uvicorn
- Pydantic

### 数据库
- SQLite (MVP)
- PostgreSQL (生产环境)

## 项目状态

🚧 开发中

## 文档

- [技术方案](./spec/视频SDK技术支持在线表单技术方案-2026-02-06.md)
- [支持申请表模板](./spec/支持申请表模板-2026-02-06.md)

## 快速开始

### 环境要求

- Node.js 18+
- Python 3.10+
- SQLite 3 / PostgreSQL 14+

### 安装

```bash
# 前端
cd frontend
npm install

# 后端
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 运行

```bash
# 前端开发服务器
cd frontend
npm run dev

# 后端API服务器
cd backend
uvicorn main:app --reload
```

## 部署

详见 [技术方案文档](./spec/视频SDK技术支持在线表单技术方案-2026-02-06.md)

## License

MIT
