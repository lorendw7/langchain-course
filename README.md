# LangChain 学习笔记

这是我学习 LangChain / LangGraph 的练习仓库，代码跟着 Eden Marco 的课程
[LangChain - Develop AI Agents with LangChain & LangGraph](https://github.com/emarco177/langchain-course) 一步步写。
原课程仓库：<https://github.com/emarco177/langchain-course>

简单的练习用 **Ollama 本地模型**（`qwen3:8b`），免费；需要稳定工具调用和结构化输出的 agent 练习用 OpenAI 的便宜模型 `gpt-6-luna`。

## 项目分支

每个练习放在单独的分支上，`main` 只放这份说明。

| 项目 | 分支 | 内容 |
|------|------|------|
| 👋 Hello World | [`project/hello-world`](https://github.com/lorendw7/langchain-course/tree/project/hello-world) | `PromptTemplate` + `ChatOllama` 组成一条链，给一段人物介绍生成摘要和两个有趣事实 |
| 🔎 Search Agent | [`project/search-agent`](https://github.com/lorendw7/langchain-course/tree/project/search-agent) | 用 `create_agent` + `TavilySearch` 联网搜索，按 `AgentResponse` 结构返回答案和来源网址（模型：`gpt-6-luna`） |

后续练习会继续按 `project/<名称>` 的方式新建分支。

## 环境准备

- Python 3.13+
- [uv](https://docs.astral.sh/uv/) 包管理器
- [Ollama](https://ollama.com/)，并下载好模型：

  ```bash
  ollama pull qwen3:8b
  ollama list   # 确认模型已下载
  ```

用到云端服务的分支需要在项目根目录建一个 `.env` 文件写入 API Key（`.env` 已在 `.gitignore` 中，不会被提交）：

```
OPENAI_API_KEY=...    # search-agent 需要
TAVILY_API_KEY=...    # search-agent 需要，在 tavily.com 免费注册
```

## 运行

```bash
git clone https://github.com/lorendw7/langchain-course
cd langchain-course
git checkout project/hello-world   # 或 project/search-agent
uv sync
uv run main.py
```

每个分支的依赖不同，切换分支后先运行一次 `uv sync`。

`chain.invoke()` 会等模型生成完整回答后才打印。`qwen3:8b` 会先在后台思考，第一次运行还要把模型加载进内存，所以可能要等几十秒才有输出。

## 主要依赖

- `langchain` / `langchain-core`
- `langchain-ollama`：调用本地 Ollama 模型
- `langchain-openai`：调用 OpenAI 模型
- `langchain-tavily`：Tavily 联网搜索工具
- `python-dotenv`：读取 `.env`

## 致谢与许可

课程内容和原始代码来自 [Eden Marco](https://github.com/emarco177) 的 LangChain 课程，按 [Apache License 2.0](LICENSE) 授权，本仓库沿用同一许可。
