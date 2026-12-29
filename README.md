# Hi 👋, I'm Yongxv

企业内部的 AI FDE，全栈方向：需求梳理、方案设计、开发实现、部署运维由我独立完成。关注 Agent 与工作流编排、AI 应用全栈落地。

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Vue3](https://img.shields.io/badge/Vue3-4FC08D?logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?logo=selenium&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Starlette](https://img.shields.io/badge/Starlette-0D7EFF)
![Feishu OpenAPI](https://img.shields.io/badge/Feishu%20OpenAPI-3370FF)
![Skill](https://img.shields.io/badge/Skill-8B5CF6)
![MCP](https://img.shields.io/badge/MCP-0EA5E9)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C)
![LangGraph](https://img.shields.io/badge/LangGraph-0F766E)

## 🔧 技术栈

- 语言：Python、TypeScript
- AI 应用：Prompt 设计、输出解析与容错兜底、工具调用（Agent 循环）、Skill、MCP、LangChain、LangGraph
- 后端：FastAPI、SQLAlchemy、JWT 认证、APScheduler
- 前端：Vue3 + Vite + Element Plus + Pinia
- Web：Streamlit、Starlette / Uvicorn
- 文档处理：python-docx、python-pptx、openpyxl、PyMuPDF、lxml
- 自动化：Selenium、线程池并发、标准库 HTTP 客户端
- 存储：PostgreSQL、Redis、SQLite、YAML 配置
- 工程化：Docker / docker-compose、Nginx、unittest
- 集成：飞书 OpenAPI（OAuth 2.0、多维表格）

## 📦 公开仓库

- [sso-portal](https://github.com/Yongxv/sso-portal)
  企业统一门户：一次登录直达多套业务系统，含待办聚合与内嵌 AI 助手；系统接入做成配置驱动的适配层（官方免登 / token 跳转 / 表单代填 / 客户端说明卡），FastAPI + Vue3 + PostgreSQL + Redis，Docker Compose 四容器一键部署，全量操作审计。
- [doc-translator](https://github.com/Yongxv/doc-translator)
  外文文档批量翻译 Web 工具：Word / PPT / Excel / PDF 版式保留翻译、术语库注入、并发批量翻译与多级兜底，Docker 部署，含飞书登录与多维表同步。
- [bi-report-export](https://github.com/Yongxv/bi-report-export)
  BI 报表自动导出与飞书提醒工具：Selenium 定时批量导出报表，通过飞书 Webhook 推送结果。

> 以上仓库均为脱敏后的技术交流版本，不含内部地址、凭证与业务数据。

## 📝 说明

我在企业内部担任 AI FDE，全栈方向。工作从业务现场的需求梳理开始，经方案设计、后端与前端实现，到部署上线和后续迭代维护，整条链路由我独立负责。

主要面向企业内部流程，把 AI 能力接到既有的文档、系统与报表上，交付可长期运行的工具。

关注方向是 Agent 的工具调用与工作流编排、文档结构化处理，以及企业内部老系统的集成适配。

技术栈以 Python 与 TypeScript 为主，后端 FastAPI，前端 Vue3，存储 PostgreSQL 与 Redis，服务以 Docker 部署。

已上线并日常运行的三项：企业内专业术语翻译工具、企业统一门户 SSO 与 AI 助手、BI 报表自动导出与提醒机器人。

欢迎通过 Issue 或邮件交流 AI 应用在企业内部落地的相关问题。
