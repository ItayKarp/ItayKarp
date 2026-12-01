<div align="center">
  <img src="assets/header.svg" width="100%" alt="Itay Karpov: AI engineer"/>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/AI_engineer-LLM_agents_·_RAG_·_MCP-ff7a45?style=flat-square&labelColor=0d1117" alt="AI engineer: LLM agents, RAG, MCP"/>
  <a href="https://github.com/zed-industries/zed/pulls?q=is%3Apr+author%3AItayKarp"><img src="https://img.shields.io/badge/contributing-zed--industries%2Fzed-7aa2f7?style=flat-square&labelColor=0d1117" alt="contributing to Zed"/></a>
  <img src="https://img.shields.io/badge/based_in-Israel-f7c948?style=flat-square&labelColor=0d1117" alt="based in Israel"/>
</p>

<div align="center">
  <img src="assets/terminal.svg" width="100%" alt="Terminal: whoami, now.toml, my AI projects"/>
</div>

<br/>

## 🤖 Asi <sub><sup>`private`</sup></sub>

A WhatsApp assistant that works in your Google Workspace and on the web. You message it the way you'd message a person, and it reads your mail, books meetings, searches, takes screenshots and replies with voice notes.

<img src="assets/asi.svg" width="100%" alt="Asi architecture: webhook, worker, GraphRAG tool retrieval, LangGraph agent"/>

- **GraphRAG tool retrieval**: tools aren't all crammed into the prompt. The query is embedded, matched against example queries in a **Neo4j** vector index, and followed along `(:Example)-[:TRIGGERS]->(:Tool)` edges. An LLM reranker then keeps the tools that score ≥ 0.7.
- **A self-expanding agent**: if the agent is missing a tool, it calls `add_tool` and an `inject_tools` node binds more mid-run.
- **Durable and async**: Twilio webhooks enqueue work on a **taskiq/Redis** worker, and graph state is checkpointed in **MongoDB**, so runs can pause and resume.
- **Production plumbing**: per-user Google OAuth through Composio, mem0 long-term memory, Docker, CI/CD to Fly.io, and unit, integration and e2e test suites. About 12k lines over 300+ commits.

## 🔎 Karpov's Agent

A full-stack RAG chat agent that decides how hard each question is before answering it.

<img src="assets/karpov-agent.svg" width="100%" alt="Karpov's Agent: LangGraph with intent routing, Qdrant retrieval, two agents and MCP tools"/>

- A LangGraph `setup` step runs three things in parallel: an **intent classifier**, an **LLM tool selector** and **mem0** memory lookup.
- **Retrieval only when it's needed**: questions go to **Qdrant** only if the classifier says so. Ingestion is idempotent, with hash-keyed upserts.
- **Cost-aware routing**: easy questions go to `gpt-5.4-nano` and hard ones to `gpt-5.4`. Each agent has its own tool loop with Tavily, plus **MCP** fetch and arXiv servers loaded through `MultiServerMCPClient`.
- **Streams over SSE**: tokens and custom "thought" events arrive live in a React 19 UI. The backend is FastAPI with RS256 JWT, and chats are stored in MongoDB with a Redis cache.

→ [**ItayKarp/Karpov-s-Agent**](https://github.com/ItayKarp/Karpov-s-Agent)

## 🎓 ReichmanMCP + SDK <sub><sup>`private`</sup></sub>

An MCP server that lets an AI agent answer "what are my grades?" or "when's my next exam?" from the student's own university account.

<img src="assets/reichman-mcp.svg" width="100%" alt="ReichmanMCP: SDK, FastMCP server with encrypted sessions, three university sites"/>

- **FastMCP 3** mounts three domain servers (portal, Moodle, Yedion) under one `reichman` namespace.
- **Sessions never travel in plain text**: per-domain middleware decrypts them with AES-256-GCM, using versioned keys in GCP Secret Manager.
- Each domain is a use case, an httpx service and a BeautifulSoup parser that returns lean JSON, so tool results stay small in the agent's context.
- **reichman-mcp-sdk** is a typed Python client with mTLS support, an error taxonomy, a CI matrix (Python 3.11 and 3.12) and wheels released from tags.

## 🛠️ Upstream: Zed

Two open PRs to [zed-industries/zed](https://github.com/zed-industries/zed), both measured before and after.

### [zed#67345](https://github.com/zed-industries/zed/pull/67345) · Smooth scrolling for long Markdown previews

<img src="assets/zed-culling.svg" width="100%" alt="Only blocks near the viewport are laid out; frame time drops from 68.75 ms to 1.08 ms"/>

The preview laid out the entire document on every scroll frame, so frame cost grew with file length. Now root blocks more than one screen away are swapped for spacers that keep their measured heights and collapsed margins, so the scroll height and text positions don't change. Five tests check this against a full layout through scroll jumps, resizes and images that load late. A new benchmark shows up to a **64× faster** frame time.

### [zed#67294](https://github.com/zed-industries/zed/pull/67294) · Correct video colors in GPUI on macOS

<img src="assets/zed-ycbcr.svg" width="100%" alt="Video range and BT.709 are now read from each frame; worst color error drops from 26 to 2 levels"/>

GPUI's `surface()` decoded every frame as full-range BT.601, so normal video came out washed out and HD colors shifted. Now range comes from the pixel format and the matrix from the buffer's attachment (BT.601, BT.709 or BT.2020). That builds a 4×4 matrix the Metal shader receives, and the worst color error drops from **26 to 2 levels**.

## 🧰 Toolbox

<p align="center">
  <img src="https://img.shields.io/badge/OpenAI-161b22?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyBmaWxsPSJ3aGl0ZSIgZmlsbC1ydWxlPSJldmVub2RkIiBoZWlnaHQ9IjFlbSIgdmlld0JveD0iMCAwIDI0IDI0IiB3aWR0aD0iMWVtIiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPjx0aXRsZT5PcGVuQUk8L3RpdGxlPjxwYXRoIGQ9Ik05LjIwNSA4LjY1OHYtMi4yNmMwLS4xOS4wNzItLjMzMy4yMzgtLjQyOGw0LjU0My0yLjYxNmMuNjE5LS4zNTcgMS4zNTYtLjUyMyAyLjExNy0uNTIzIDIuODU0IDAgNC42NjIgMi4yMTIgNC42NjIgNC41NjYgMCAuMTY3IDAgLjM1Ny0uMDI0LjU0N2wtNC43MS0yLjc1OWEuNzk3Ljc5NyAwIDAwLS44NTYgMGwtNS45NyAzLjQ3M3ptMTAuNjA5IDguOFYxMi4wNmMwLS4zMzMtLjE0My0uNTctLjQyOS0uNzM3bC01Ljk3LTMuNDczIDEuOTUtMS4xMThhLjQzMy40MzMgMCAwMS40NzYgMGw0LjU0MyAyLjYxN2MxLjMwOS43NiAyLjE4OSAyLjM3OCAyLjE4OSAzLjk0OCAwIDEuODA4LTEuMDcgMy40NzMtMi43NiA0LjE2M3pNNy44MDIgMTIuNzAzbC0xLjk1LTEuMTQyYy0uMTY3LS4wOTUtLjIzOS0uMjM4LS4yMzktLjQyOFY1Ljg5OWMwLTIuNTQ1IDEuOTUtNC40NzIgNC41OTEtNC40NzIgMSAwIDEuOTI3LjMzMyAyLjcxMi45MjhMOC4yMyA1LjA2N2MtLjI4NS4xNjYtLjQyOC40MDQtLjQyOC43Mzd2Ni44OTh6TTEyIDE1LjEyOGwtMi43OTUtMS41N3YtMy4zM0wxMiA4LjY1OGwyLjc5NSAxLjU3djMuMzNMMTIgMTUuMTI4em0xLjc5NiA3LjIzYy0xIDAtMS45MjctLjMzMi0yLjcxMi0uOTI3bDQuNjg2LTIuNzEyYy4yODUtLjE2Ni40MjgtLjQwNC40MjgtLjczN3YtNi44OThsMS45NzQgMS4xNDJjLjE2Ny4wOTUuMjM4LjIzOC4yMzguNDI4djUuMjMzYzAgMi41NDUtMS45NzQgNC40NzItNC42MTQgNC40NzJ6bS01LjYzNy01LjMwM2wtNC41NDQtMi42MTdjLTEuMzA4LS43NjEtMi4xODgtMi4zNzgtMi4xODgtMy45NDhBNC40ODIgNC40ODIgMCAwMTQuMjEgNi4zMjd2NS40MjNjMCAuMzMzLjE0My41NzEuNDI4LjczOGw1Ljk0NyAzLjQ0OS0xLjk1IDEuMTE4YS40MzIuNDMyIDAgMDEtLjQ3NiAwem0tLjI2MiAzLjljLTIuNjg4IDAtNC42NjItMi4wMjEtNC42NjItNC41MTkgMC0uMTkuMDI0LS4zOC4wNDctLjU3bDQuNjg2IDIuNzFjLjI4Ni4xNjcuNTcxLjE2Ny44NTYgMGw1Ljk3LTMuNDQ4djIuMjZjMCAuMTktLjA3LjMzMy0uMjM3LjQyOGwtNC41NDMgMi42MTZjLS42MTkuMzU3LTEuMzU2LjUyMy0yLjExNy41MjN6bTUuODk5IDIuODNhNS45NDcgNS45NDcgMCAwMDUuODI3LTQuNzU2QzIyLjI4NyAxOC4zMzkgMjQgMTUuODQgMjQgMTMuMjk2YzAtMS42NjUtLjcxMy0zLjI4Mi0xLjk5OC00LjQ0OC4xMTktLjUuMTktLjk5OS4xOS0xLjQ5OCAwLTMuNDAxLTIuNzU5LTUuOTQ3LTUuOTQ2LTUuOTQ3LS42NDIgMC0xLjI2LjA5NS0xLjg4LjMxQTUuOTYyIDUuOTYyIDAgMDAxMC4yMDUgMGE1Ljk0NyA1Ljk0NyAwIDAwLTUuODI3IDQuNzU3QzEuNzEzIDUuNDQ3IDAgNy45NDUgMCAxMC40OWMwIDEuNjY2LjcxMyAzLjI4MyAxLjk5OCA0LjQ0OC0uMTE5LjUtLjE5IDEtLjE5IDEuNDk5IDAgMy40MDEgMi43NTkgNS45NDYgNS45NDYgNS45NDYuNjQyIDAgMS4yNi0uMDk1IDEuODgtLjMwOWE1Ljk2IDUuOTYgMCAwMDQuMTYyIDEuNzEzeiI%2BPC9wYXRoPjwvc3ZnPg%3D%3D&logoColor=white" alt="OpenAI"/>
  <img src="https://img.shields.io/badge/Claude-161b22?style=for-the-badge&logo=claude&logoColor=D97757" alt="Claude"/>
  <img src="https://img.shields.io/badge/Gemini-161b22?style=for-the-badge&logo=googlegemini&logoColor=8E75B2" alt="Gemini"/>
  <img src="https://img.shields.io/badge/Ollama-161b22?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama"/>
  <br/>
  <img src="https://img.shields.io/badge/LangChain-161b22?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain"/>
  <img src="https://img.shields.io/badge/LangGraph-161b22?style=for-the-badge&logo=langgraph&logoColor=white" alt="LangGraph"/>
  <img src="https://img.shields.io/badge/CrewAI-161b22?style=for-the-badge&logo=crewai&logoColor=white" alt="CrewAI"/>
  <img src="https://img.shields.io/badge/MCP-161b22?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol"/>
  <img src="https://img.shields.io/badge/Neo4j-161b22?style=for-the-badge&logo=neo4j&logoColor=4581C3" alt="Neo4j"/>
  <img src="https://img.shields.io/badge/Qdrant-161b22?style=for-the-badge&logo=qdrant&logoColor=DC244C" alt="Qdrant"/>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,js,rust,go,swift&theme=dark" alt="Languages"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=fastapi,react,nextjs,postgres,supabase,mongodb,redis&theme=dark" alt="Backend and data"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,aws,gcp,cloudflare,terraform,ansible,jenkins,git,linux&theme=dark" alt="Infra"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Bazel-161b22?style=for-the-badge&logo=bazel&logoColor=43A047" alt="Bazel"/>
  <img src="https://img.shields.io/badge/SonarQube-161b22?style=for-the-badge&logo=sonarqubeserver&logoColor=4E9BCD" alt="SonarQube"/>
  <img src="https://img.shields.io/badge/Airflow-161b22?style=for-the-badge&logo=apacheairflow&logoColor=017CEE" alt="Apache Airflow"/>
</p>

## 📦 More

- [**pituahAI**](https://github.com/ItayKarp/pituahAI-project): a LangGraph graph wrapped around a **CrewAI** crew (researcher → writer → editor) running on local **Ollama**. A review node sends drafts scoring under 7 back for another pass, and progress streams over SSE.
- **Hebrew OCR** <sub>(hackathon team)</sub>: images go to a vision model with structured output, which returns RTL Markdown with a confidence score for each line. Results are stored in MongoDB and exported to `.docx` through Pandoc, with CI/CD to AWS ECS.
- [**AICampusAssistant**](https://github.com/ItayKarp/AICampusAssistant): routes natural-language questions to structured SQL queries over campus data, with a red-team test suite for prompt robustness and user isolation.
