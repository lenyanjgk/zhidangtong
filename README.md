# 智档通 · 知识库 RAG 系统

> 基于 LangGraph + FastAPI 构建的企业级知识库问答平台。上传 PDF / Markdown 文档，系统自动完成解析、图片理解、语义切分、向量化入库；提问时并行检索 + RRF 融合 + 重排序，大模型流式生成精准答案。

<p align="center">
  <img src="https://www.helloimg.com/i/2026/08/06/6a746c862f7f8.png" width="45%" alt="文档进料界面" />
  <img src="https://www.helloimg.com/i/2026/08/06/6a746c8123993.png" width="45%" alt="智能问答界面" />
</p>

<p align="center">
  <img src="https://www.helloimg.com/i/2026/08/06/6a746c8ab56a9.png" width="45%" alt="文档上传成功" />
<img src="https://www.helloimg.com/i/2026/08/06/6a746c9394c70.png" width="45%" alt="文档上传处理中" />

</p>

## 核心特性

- **双工作流架构**：文档导入（PDF → MD → 切分 → 向量化 → Milvus）与智能问答（多路检索 → RRF 融合 → 重排序 → 流式生成）解耦独立运行
- **多模态理解**：PDF 解析（MinerU）+ 图片 VLM 摘要，图文混合检索
- **混合检索**：BGE-M3 稠密 + 稀疏双向量，向量检索 + HyDE 假设性检索 + 联网搜索三路并行
- **两级排序**：RRF 倒数排名融合粗排 → Qwen3-Rerank 精排，断崖截断动态取 Top-K
- **流式输出**：SSE 实时推送，打字机效果
- **幂等入库**：按商品名去重，重复导入不堆积数据

## 技术栈

| 层级 | 技术 |
|------|------|
| 工作流编排 | LangGraph + LangChain |
| 后端框架 | FastAPI + Uvicorn |
| 向量数据库 | Milvus（密/稀疏双向量 + COSINE 检索） |
| 对象存储 | MinIO |
| 对话历史 | MongoDB |
| 向量模型 | BGE-M3（FlagEmbedding / ModelScope） |
| LLM / VLM | 通义千问 Qwen-Flash / Qwen3-VL-Flash（DashScope） |
| 重排序 | Qwen3-Rerank |
| PDF 解析 | MinerU API |
| 前端 | 原生 HTML + CSS + JavaScript（无框架依赖） |
| 包管理 | uv（Python 3.11+） |

## 架构总览

```mermaid
flowchart TD
    subgraph FE["前端页面"]
        IMP["import.html 文档进料"]
        CHAT["chat.html 智能问答"]
    end

    subgraph API["FastAPI 服务"]
        IMP_SVC["file_import_service :8000"]
        QRY_SVC["query_service :8001"]
    end

    subgraph WF["LangGraph 工作流"]
        IMP_WF["KBImportWorkflow 7 节点"]
        QRY_WF["KBQueryWorkflow 7 节点"]
    end

    subgraph STORAGE["外部存储"]
        MILVUS["Milvus 向量库"]
        MINIO["MinIO 对象存储"]
        MONGO["MongoDB 对话历史"]
    end

    IMP --> IMP_SVC --> IMP_WF
    CHAT --> QRY_SVC --> QRY_WF
    IMP_WF --> STORAGE
    QRY_WF --> STORAGE
```

## 导入流程

```
上传 PDF/MD → 入口校验 → PDF 转 MD（MinerU）→ 图片理解（VLM）
→ 语义切分 → 商品名识别 → BGE-M3 双向量化 → Milvus 入库
```

上传多文档时，系统并行处理，实时显示每份文件的解析进度：

<p align="center">
  <img src="https://www.helloimg.com/i/2026/08/06/6a746c89cc4a8.png" width="70%" alt="多文档上传处理" />
</p>


## 问答流程

```
用户提问 → 商品主体确认 → 三路并行检索（向量 / HyDE / 联网）
→ RRF 融合 → Rerank 精排 → LLM 流式生成 → SSE 推送前端
```

- 主体确认阶段：识别用户问的是哪个商品，库中没有则放行全库检索
- 三路检索：向量检索（精准匹配）+ HyDE 假设性检索（短问题召回优化）+ 联网搜索（实时信息）
- RRF 融合 + Rerank 精排：经典召回 → 粗排 → 精排漏斗
- 流式输出：逐 token 推送，带阶段进度和打字机效果

<p align="center">
  <img src="https://www.helloimg.com/i/2026/08/06/6a746c9394c70.png" width="70%" alt="多文档上传处理" />
</p>


## 快速开始

### 环境要求

- Python >= 3.11
- NVIDIA GPU（可选，BGE-M3 可用 CPU 模式）
- Milvus、MinIO、MongoDB 服务
- 阿里云百炼 DashScope API Key

### 安装

```bash
# 克隆项目
git clone https://github.com/lenyanjgk/knowledge-base.git
cd knowledge-base

# 安装依赖
uv sync

# 下载 BGE-M3 本地模型（首次）
uv run python app/tool/download_bgem3.py
```

### 配置

```bash
# 复制环境变量模板
cp .env.example .env
```

编辑 `.env`，填写以下关键配置：

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `OPENAI_API_KEY` | DashScope API Key | - |
| `OPENAI_BASE_URL` | OpenAI 兼容接口地址 | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| `LLM_DEFAULT_MODEL` | 大模型名称 | `qwen-flash` |
| `VL_MODEL` | 多模态模型 | `qwen3-vl-flash` |
| `MILVUS_URL` | Milvus 地址 | `http://<ip>:19530` |
| `MINIO_ENDPOINT` | MinIO 地址 | `<ip>:9000` |
| `MONGO_URL` | MongoDB 地址 | `mongodb://<ip>:27017` |
| `MINERU_API_TOKEN` | MinerU PDF 解析 Token | - |
| `BGE_M3_PATH` | BGE-M3 本地模型路径 | - |

### 启动

```bash
# 终端 1：启动文档导入服务（端口 8000）
uv run python -m app.import_process.api.file_import_service
# 前端：http://127.0.0.1:8000/import.html

# 终端 2：启动智能问答服务（端口 8001）
uv run python -m app.query_process.api.query_service
# 前端：http://127.0.0.1:8001/chat.html
```

## 项目结构

```
app/
├── import_process/          # 文档导入工作流
│   ├── api/                 # FastAPI 上传服务
│   ├── agent/               # LangGraph 图 + 7 个处理节点
│   └── page/                # import.html 前端页
├── query_process/           # 智能问答工作流
│   ├── api/                 # FastAPI 查询 + SSE 服务
│   ├── agent/               # LangGraph 图 + 7 个处理节点
│   └── page/                # chat.html 前端页
├── clients/                 # MinIO / Milvus / MongoDB 客户端
├── conf/                    # 配置层（.env → dataclass）
├── lm/                      # LLM / Embedding / Rerank 封装
├── core/                    # 日志（loguru）+ Prompt 加载
└── utils/                   # 任务状态 / SSE 队列 / 限流

prompts/                     # 外部化提示词模板
test/                        # 学习 / 验证脚本
file/                        # 项目文档与架构图
```

## 关键设计

| 设计点 | 说明 |
|--------|------|
| 双向量检索 | BGE-M3 同时产出稠密向量（语义匹配）和稀疏向量（关键词匹配），混合权重 0.8:0.2 |
| 商品主体确认 | 先识别用户问的是哪个商品，按 `item_name` 过滤检索范围，避免跨产品串味 |
| 幂等入库 | 导入前按商品名删除旧切片再插入，重复导入结果一致 |
| 短路路由 | 主体歧义时反问用户、库中无商品时直接回答，跳过检索节省调用 |
| 断崖截断 | Rerank 后按相邻分差动态决定返回条数，相关多留、不相关果断砍 |

## 路线图

- [ ] 支持更多文档格式（Word、Excel）
- [ ] 用户管理 + 多租户隔离
- [ ] 知识库管理面板（增删改查商品分类）
- [ ] 检索效果可视化（展示检索路径和证据来源）

## License

MIT
