# Hi 👋, I'm Yongxv

AI 应用开发方向，关注 Agent 与工作流编排、AI 全栈落地，习惯用 Vibe Coding 开发一些提效智能小工具。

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

## 🔧 技术栈

- 语言：Python、TypeScript
- AI 应用：Prompt 设计、输出解析与容错兜底、工具调用（Agent 循环）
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

- 大模型应用：文档翻译场景的 Prompt 设计、术语约束、输出解析与异常兜底；门户助手场景的受控工具调用（只查与跳转，写操作走接口鉴权）。
- 门户工程：六个系统接入适配器做成插件，新增系统只改一份 YAML 配置、不动代码；认证走 JWT + Redis 会话白名单（可即时踢下线）；打开系统、绑定账号、读取凭据全部落审计，可追溯。
- 工程取舍：内网系统多为 SPA + 图形验证码，服务端代填走不通，免登只做「能拿官方接口的系统（NC / token 跳转）」，其余退回直链 + 浏览器密码管理器，不托管账密。
- 扫描件走本地 OCR；欢迎交流 Python 自动化、Agent 工作流与 AI 应用落地相关问题。

> sso-portal 是内网工具的通用实现，配置里的系统地址均为占位示例，替换成自己企业的地址即可使用。
