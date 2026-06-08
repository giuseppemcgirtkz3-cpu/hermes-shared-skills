# Graphiti Hermes 插件 — 安装与验证

## 一、环境准备

### 1.1 Clone 仓库

```bash
mkdir -p ~/DevTools && cd ~/DevTools
git clone https://github.com/getzep/graphiti.git
```

### 1.2 安装依赖

```bash
cd ~/DevTools/graphiti
uv sync --extra kuzu --extra dev
```

必装 extras：
- `kuzu` — 嵌入式图数据库
- `dev` — 含 sentence-transformers

如果 HuggingFace 被墙，模型文件会在首次运行时自动下载到 `~/.cache/huggingface/`。

### 1.3 创建插件目录

文件在 `~/.hermes/plugins/graphiti/`，包含：
- `plugin.yaml`
- `__init__.py`
- `schemas.py`
- `tools.py`

## 二、启用

```bash
hermes plugins enable graphiti
# 输出: ✓ Plugin graphiti enabled. Takes effect on next session.
```

重启 Hermes 会话后生效。

## 三、验证

### 3.1 快速验证（不依赖 Hermes）

```bash
cd ~/DevTools/graphiti
rm -f /tmp/graphiti_test_kuzu.db
uv run python -c "
import asyncio, os
os.environ['DEEPSEEK_API_KEY'] = '...'
# 跑 test_e2e.py 中的逻辑
"
```

### 3.2 确认插件加载

新会话中调用：
```
graphiti_get_status
```
返回 JSON 包含 `database: "Kuzu"`、实体数、episode 数即为成功。

### 3.3 确认 DeepSeek 连通性

```
graphiti_add_episode
  name: "连通性测试"
  episode_body: "这是一条测试数据。"
  source: "text"
  group_id: "test"
```
如返回 `error` 则检查 DEEPSEEK_API_KEY。

## 四、API Key 配置

在 `~/.hermes/.env` 中设置：
```env
DEEPSEEK_API_KEY=sk-xxxxxxxxxxxxxxxx
```

插件读取优先级：`DEEPSEEK_API_KEY` > `OPENAI_API_KEY`。

## 五、常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| `Database path cannot be a directory` | Kuzu 路径是目录 | 改成文件路径如 `kuzu.db` |
| `Input should be an instance of EmbedderClient` | 自定义 embedder 没继承基类 | `class MyEmbedder(EmbedderClient)` |
| `Cannot send a request, as the client has been closed` | HuggingFace 被墙 | 用本地 all-MiniLM-L6-v2 替代 |
| `OpenAIError: api_key must be set` | 没传 embedder 和 cross_encoder | 三个参数都要传 |
