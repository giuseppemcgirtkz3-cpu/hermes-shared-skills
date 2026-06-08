---
name: graphiti
description: "Graphiti 时序知识图谱记忆引擎 — Hermes 集成方案与插件使用"
version: 2.0.0
tags: [hermes, plugin, graph-database, memory, knowledge-graph]
---

# Graphiti 时序知识图谱 — Hermes 集成

## 是什么

[Graphiti](https://github.com/getzep/graphiti)（26.8k⭐）是一个**时序知识图谱框架**，专为 AI Agent 设计：
- 追踪事实随时间的变化（不是静态 RAG）
- 维护数据来源和时效性（bi-temporal tracking）
- 增量更新，不需要批量重建
- 支持多种后端：Neo4j、FalkorDB（Redis-based）、**Kuzu**（嵌入式）

## 集成方案选择

| 方案 | 适用场景 | 依赖 |
|------|---------|------|
| **Hermes 原生插件**（推荐本机无 Docker 环境） | 个人 MacBook，无法跑 Docker | `graphiti_core` + `kuzu` + `sentence-transformers` — 全本地 |
| **MCP Server 对接**（Docker Compose） | 服务器上有 Docker | Docker + FalkorDB/Neo4j |
| **Zep Cloud**（托管） | 生产环境，需要 SLA | 无，纯 API 调用 |

## Hermes 插件方案（无 Docker）

### 文件结构

```
~/.hermes/plugins/graphiti/
├── plugin.yaml        # 清单（provides_tools, provides_hooks）
├── __init__.py        # register() 入口
├── schemas.py         # 6 个工具的 LLM Schema
└── tools.py           # 处理器实现
```

### 技术栈

| 组件 | 选择 | 理由 |
|------|------|------|
| 图数据库 | **Kuzu**（嵌入式的 C++ 图数据库，文件存储） | 零外部依赖，即插即用 |
| LLM | **DeepSeek**（OpenAI 兼容 API） | 用户指定，`api_url = https://api.deepseek.com/v1` |
| Embedder | **sentence-transformers** `all-MiniLM-L6-v2` | 本地运行，无需 API Key |
| Cross Encoder | **本地向量相似度排序** | 不依赖 HuggingFace 下载（被墙） |

### 暴露的工具

| 工具名 | 用途 |
|--------|------|
| `graphiti_add_episode` | 添加记忆，自动提取实体+关系 |
| `graphiti_search_facts` | 搜索事实（边） |
| `graphiti_search_nodes` | 搜索实体节点 |
| `graphiti_get_episodes` | 查看最近记录 |
| `graphiti_get_status` | 查看图谱状态 |
| `graphiti_clear_graph` | 清空图谱 |

### 初始化流程

见 `references/setup.md`。

## 关键踩坑（MUST 规则）

### 1. Pydantic 类型校验（最容易踩）

Graphiti 的 `GraphitiClients` 是 Pydantic 模型，`embedder` 和 `cross_encoder` 参数**必须**继承自抽象基类：

```python
# ❌ 错误：鸭式类型会被 Pydantic 拒绝
class MyEmbedder:           # 不继承 EmbedderClient
    async def create(self, ...): ...

# ✅ 正确：必须继承基类
from graphiti_core.embedder.client import EmbedderClient
class MyEmbedder(EmbedderClient):
    async def create(self, input_data): ...
```

同理 `CrossEncoderClient`。否则 Pydantic 报：
```
ValidationError: Input should be an instance of EmbedderClient
```

### 2. Kuzu 数据库路径是文件，不是目录

```python
# ❌ 错误
KuzuDriver(db="/path/to/dir/")    # RuntimeError: Database path cannot be a directory

# ✅ 正确
KuzuDriver(db="/path/to/dir/kuzu.db")
```

### 3. 避用 HuggingFace 下载的模型

`BAAI/bge-reranker-v2-m3` 等模型在中国/受限网络下不可达（Connection refused）。
替代方案：用 `all-MiniLM-L6-v2`（sentence-transformers 本地模型）做余弦相似度代替 cross-encoder 排序。

### 4. Graphiti 默认需要 OpenAI API Key

即使传了自定义 `llm_client`，Graphiti 构造器还会创建默认的 `OpenAIEmbedder` 和 `OpenAIRerankerClient`，都会读 `OPENAI_API_KEY` 环境变量。**必须同时传入三个**: `llm_client` + `embedder` + `cross_encoder`。

## 使用指南

### 添加记忆

```
graphiti_add_episode
  name: "2026-06-01 用户偏好"
  episode_body: "用户说：他喜欢用 Python 写后端，偏好异步框架 FastAPI。"
  source: "text"
  group_id: "preferences"
```

支持 `source: "json"` 导入结构化数据。

### 查询

```
graphiti_search_facts
  query: "用户喜欢什么编程语言？"
  group_id: "preferences"
```

### 分组管理

| group_id | 用途 |
|----------|------|
| `main` | 默认组 |
| `preferences` | 用户偏好 |
| `project-xyz` | 项目相关知识 |

## 依赖安装

```bash
cd ~/DevTools/graphiti
uv sync --extra kuzu --extra dev
```

插件本身在 `~/.hermes/plugins/graphiti/`，无需额外安装。

## 参考资料

- [references/setup.md](references/setup.md) — 安装与验证命令记录
- Graphiti 官方: https://github.com/getzep/graphiti
- Hermes 插件文档: https://hermes-agent.nousresearch.com/docs/guides/build-a-hermes-plugin
