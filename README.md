<div align="center">

# CinemaAgent · LocalVideo

多云盘流媒体智能影院与多智能体协同研创平台：聚合云盘直连点播，叠加多模态 RAG 剧情伴读与多智能体协同。

[![Top Language](https://img.shields.io/github/languages/top/Mortal0428/LocalVideo)](https://github.com/Mortal0428/LocalVideo)
[![Stars](https://img.shields.io/github/stars/Mortal0428/LocalVideo)](https://github.com/Mortal0428/LocalVideo/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/Mortal0428/LocalVideo)](https://github.com/Mortal0428/LocalVideo/commits)
[![Repo Size](https://img.shields.io/github/repo-size/Mortal0428/LocalVideo)](https://github.com/Mortal0428/LocalVideo)

</div>

**CinemaAgent** 基于 **OpenList / AList 多云存储网关**打通夸克、阿里云盘、百度网盘、联通云盘（沃盘）、天翼云盘、移动云盘、115、OneDrive、WebDAV 与本地 NAS 等存储源，以 HTTP 206 字节范围切片实现流式直连点播；上层提供双模态播放、互动社区与金币 / VIP 经济、多模态时间轴 RAG 伴读，以及基于 LangGraph 的多智能体协同与 BI 管控中台。适用于私人影院、民宿 / 农家乐等线下观影场所、微短剧制作与审片、垂直流媒体社区等场景。

![沉浸式剧场大厅与多云盘剧集展架](docs/screenshots/01_portal_hall_and_carousel.png)

![双模态播放器与时间轴 RAG 剧情伴读](docs/screenshots/02_player_dual_mode_and_rag.png)

## 功能特性

- **多云盘聚合与双模态播放**：OpenList 统一挂载多家云盘，后台增量 / 全量同步与目录自动扫描成集；HTTP 206 流式代理支持拖拽 Seek，FFmpeg 探测媒资并抽帧生成封面；16:9 宽屏影院与 9:16 竖屏胶囊两种播放形态，含四轨道弹幕、倍速记忆与连播提示。
- **多模态时间轴 RAG 伴读**：关键帧 OCR 与字幕解析构建带时间戳的知识切片，向量 + BM25 + 时间轴邻域三路混合检索，经 RRF 融合与重排后生成可点击的镜头跳转胶囊，并以 Self-RAG 自省约束回答依据。
- **社区与金币经济**：二级嵌套评论、`@用户` 提及、通知中心；金币钱包（签到、投币打赏、热度榜）、VIP 会员与 `COIN-XXXX` / `VIP-XXXX` 卡密核销；Codex 观影灵宠陪伴互动。
- **多智能体协同**：10 大垂直智能体（编剧、伴读灵宠、BI 分析、合规审片、宣发统筹、多模态深析、全链管家、分镜、主控议长与外部网关），基于 LangGraph 与共享黑板协同，含战术大屏与协同圆桌。
- **管控与风控**：BI 驾驶舱（含 Holt-Winters 流量预测与 Bass 扩散潜力榜）、RAG 知识中台与 RAGAS 评测、DFA 敏感词机审与人机协同仲裁、RBAC 角色权限。
- **技术栈**：前端 Vue 3 + TypeScript + Vite + Pinia + Element Plus + ECharts；后端 Python 3.12+ / FastAPI / SQLAlchemy 2.0 / Alembic，MySQL 8.0（SQLite 兜底）；LangChain / LangGraph、MCP、RapidOCR；Docker Compose 五容器编排。

## 快速开始

### Docker Compose（推荐）

默认分支为 `dev`。

```bash
git clone https://github.com/Mortal0428/LocalVideo.git
cd LocalVideo
git checkout dev
cp .env.production.example .env   # 按需编辑生产环境变量
docker compose build
docker compose up -d
```

五容器编排：`cinema-frontend`（端口 80）、`cinema-backend`（8000）、`cinema-mysql`（MySQL 8.0）、`cinema-openlist`（5244）、`cinema-ollama`（11434）。使用本地 Ollama 模式时再拉取模型：

```bash
docker exec -it cinema-ollama ollama pull deepseek-r1:1.5b
docker exec -it cinema-ollama ollama pull qwen3-embedding:0.6b
```

### Windows 本地开发

双击根目录 `start_all_services.bat` 一键启动，`stop_all_services.bat` 停止；或分步启动：

```powershell
.\start_openlist.bat        # OpenList 网关，5244
cd backend; python main.py  # FastAPI 后端，8000
cd frontend; npm install; npm run dev   # 前端，5173
```

访问：前端 `http://127.0.0.1:5173`，后端 API 文档 `http://127.0.0.1:8000/docs`，OpenList 后台 `http://127.0.0.1:5244`。本地体验账号与快捷通道见[原始 README 全文](docs/ORIGINAL-README.md)。

### 测试

```powershell
python tests/e2e/capture_readme_live_screenshots.py
python tests/integration/test_phase2_closed_loop_e2e.py
python tests/integration/test_rag_advanced_pipeline.py
cd frontend; npx vue-tsc --noEmit
```

## 项目结构

```text
LocalVideo/
├── frontend/               # Vue 3 + TypeScript 前端（大厅 / 播放器 / 用户中心 / 管控中台）
├── backend/                # FastAPI 后端（api、models、services、agent、mcp、rag）
├── docs/                   # 架构与部署文档、截图
├── plans/                  # 研发迭代规划归档
├── tests/                  # E2E 与集成测试、截图归档
├── storage/                # 本地存储目录
├── docker-compose.yml      # 五容器生产编排
├── .env.production.example # 生产环境变量模板
└── start_all_services.bat  # Windows 一键启动（stop_all_services.bat 停止）
```

## 相关文档

- [原始 README 全文](docs/ORIGINAL-README.md)：立项背景、适用场景、功能全景、技术栈矩阵、架构、截图与部署细节
- [PROJECT.md](PROJECT.md)：二期闭环架构契约
- [Docker 部署手册（简洁版）](docs/DOCKER_DEPLOYMENT_MANUAL_QUICK.md)
- [Docker 部署手册（完整版）](docs/DOCKER_DEPLOYMENT_MANUAL_FULL.md)
- [测试基础设施规范](TEST_INFRA.md)
- [项目架构解析与答辩逐字稿](docs/PROJECT_PRESENTATION_SCRIPT.md)

## 协议

本仓库未包含 LICENSE 文件，协议未声明。
