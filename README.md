# ProductOS PromptLab

PromptLab is a production-grade AI platform designed to generate Product Requirement Documents (PRDs) using LLMs and continuously evaluate prompt quality through automated benchmarking, LLM-as-a-Judge scoring, and metrics analytics.

The primary goal is prompt experimentation, evaluation, benchmarking, and continuous improvement, answering the question: **"Is Prompt Version B objectively better than Prompt Version A?"**

---

## High-Level Architecture

```
                       +-------------------+
                       |  React Dashboard  | <----------+
                       +-------------------+            |
                                 |                      |
                            REST | HTTP                 | WebSockets / SSE
                                 v                      | (or Polling)
                       +-------------------+            |
                       |  FastAPI Backend  | -----------+
                       +-------------------+
                                 |
                                 v
                       +-------------------+
                       |    LangGraph      |
                       +-------------------+
                                 |
        +------------------------+------------------------+
        |                        |                        |
        v                        v                        v
+---------------+        +---------------+        +---------------+
|  PostgreSQL   |        |  Redis Cache  |        |  Ollama LLM   |
| (Metric Logs) |        | (Leaderboards)|        | (Judge/Gen)   |
+---------------+        +---------------+        +---------------+
```

### LangGraph Node Workflow
1. **Input Node**: Receives user inputs (`problem`, `solution`, `goals`, `template`, `prompt_version`).
2. **Prompt Loader**: Retrieves active prompt content from Redis Cache, PostgreSQL, or Filesystem fallback.
3. **PRD Generator**: Runs local generation using Ollama and Qwen 3.5 and logs latency and token usage.
4. **Evaluator**: Runs an LLM-as-a-Judge evaluation across 8 core metrics.
5. **Metrics Collector**: Synthesizes and groups the generated text and execution metrics.
6. **Database Writer**: Stores the compiled `MetricRun` in PostgreSQL.
7. **Dashboard API**: Invalidates cached leaderboard statistics in Redis and yields final responses.

---

## Technical Stack

* **Frontend**: React, TypeScript, Tailwind CSS, Recharts
* **Backend**: FastAPI, LangGraph, LangChain, SQLAlchemy (PostgreSQL ORM)
* **Database**: PostgreSQL (metric tracking and case storage)
* **Caching**: Redis (prompt registry caching and leaderboard speedup)
* **Offline Runner**: Node.js package scripts running Python CLI engines
* **Containerization**: Docker & Docker Compose

---

## Getting Started

### Prerequisites
- Docker & Docker Compose for the database, cache, backend, and frontend.
- [Ollama](https://ollama.com/download) running on your computer.

Both PRD generation and judge scoring use the local `qwen3.5` model by default.
[Qwen 3.5](https://ollama.com/library/qwen3.5) is an open-source model family.
No hosted AI API key is required. Ollama must be running and the selected model
must be downloaded; connection errors are reported instead of generating demo content.

### 1. Download the model and configure the project

```bash
ollama pull qwen3.5
cp .env.example .env
```

On PowerShell, use `Copy-Item .env.example .env`. If you already have a `.env`,
keep your database settings and add the Ollama settings from `.env.example`.
If `backend/.env` also exists, its values override the root `.env`; keep the
Ollama settings consistent in both files.

### 2. Launch with Docker Compose

Keep the Ollama desktop app/server running, then:

```bash
docker compose up --build
```

The backend container connects to the host Ollama server at
`http://host.docker.internal:11434`. If the container cannot connect, configure
Ollama to listen on `0.0.0.0:11434` using `OLLAMA_HOST` and restart Ollama.
The Compose file includes a host-gateway mapping for Linux.

### Local development

With PostgreSQL and Redis running at the addresses in `.env`:

```bash
python -m pip install -r backend/requirements.txt
npm --prefix frontend install
npm run backend:start
# In another terminal:
npm run frontend:start
```

Local runs use `OLLAMA_BASE_URL=http://localhost:11434`.
`OLLAMA_MODEL` controls generation and `OLLAMA_JUDGE_MODEL` controls scoring;
pull each selected model before using it. `OLLAMA_MAX_TOKENS`,
`JUDGE_MAX_TOKENS`, and `OLLAMA_TIMEOUT_SECONDS` control generation limits and
timeouts. The API root reports the configured provider and models.

Gemini remains an explicit opt-in for local runs: set `LLM_PROVIDER=gemini`,
`GOOGLE_API_KEY`, `GEMINI_MODEL`, and `JUDGE_MODEL`. Docker Compose uses Ollama.

Access the React dashboard at: **[http://localhost:5173](http://localhost:5173)**
Access the backend API documentation at: **[http://localhost:8000/docs](http://localhost:8000/docs)**

---

## Running Offline Benchmarks

You can execute prompt benchmarking offline directly in your CLI using:

```bash
npm run benchmark
```

This script:
1. Loads the seeded benchmark cases.
2. Runs the prompt versions (`V1`, `V2`, `V3`) against those test cases.
3. Scores each generated PRD across coverage, factuality, design, engineering, QA, prototype, repetition, and format compliance.
4. Records all evaluations in the database.
5. Prints a clean comparative report comparing averages directly to the terminal.

---

## Score Weights (LLM-as-a-Judge)

The final quality score is computed using the following weights:
- **Requirement Coverage**: 20%
- **Hallucination Resistance**: 20%
- **Design Readiness**: 15%
- **Engineering Readiness**: 15%
- **QA Readiness**: 10%
- **Prototype Readiness**: 10%
- **Non-Repetition**: 5%
- **Format Compliance**: 5%

<!-- about-the-author:start -->

<br />

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=header&text=About%20the%20Author&fontSize=30&fontColor=ffffff&fontAlignY=65&animation=fadeIn" width="100%" alt="About the Author" />

<a href="https://github.com/ravindran-dev">
  <img src="https://avatars.githubusercontent.com/ravindran-dev?size=220" width="110" alt="Ravindran S" />
</a>

<h3>Ravindran S</h3>

<a href="https://github.com/ravindran-dev">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=16&duration=2800&pause=900&color=7F3FF2&center=true&vCenter=true&width=520&height=32&lines=AI+%26+ML+Engineer;Linux+%26+Systems+Builder;Full-Stack+Developer;Edge+AI+%C2%B7+Wayland+%C2%B7+Rust" alt="AI & ML Engineer · Linux & Systems Builder · Full-Stack Developer" />
</a>

<p>
  <img src="https://img.shields.io/badge/B.E.%20CSE%20(AI%20%26%20ML)-Chennai%20Institute%20of%20Technology-7F3FF2?style=flat-square" alt="B.E. CSE (AI & ML), Chennai Institute of Technology" />
  <img src="https://img.shields.io/badge/Based%20in-Chennai%2C%20India-1f2937?style=flat-square" alt="Chennai, India" />
</p>

<sub>I build keyboard-first Linux desktops, small and fast edge-AI models, and full-stack products that run where people need them.</sub>

<br /><br />

<table>
  <tr>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Animals/Penguin.png" width="36" alt="" /><br /><b>Linux &amp; Systems</b><br /><sub>Wayland desktops, Arch tooling, kernel-level security</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Brain.png" width="36" alt="" /><br /><b>Edge AI &amp; ML</b><br /><sub>Sub-1 GFLOP vision models, local LLM agents</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Laptop.png" width="36" alt="" /><br /><b>Full-Stack</b><br /><sub>FastAPI, TypeScript and Next.js, native Kotlin</sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Objects/Keyboard.png" width="36" alt="" /><br /><b>R NVIM</b><br /><sub>A fast, keyboard-first Neovim setup</sub></td>
  </tr>
</table>

<br />

<img src="https://skillicons.dev/icons?i=py,cpp,rust,go,ts,react,fastapi,pytorch,linux,arch,docker,aws&theme=dark" alt="Python, C++, Rust, Go, TypeScript, React, FastAPI, PyTorch, Linux, Arch, Docker, AWS" />

<br /><br />

<a href="https://ravindran-dev.github.io"><img src="https://img.shields.io/badge/Portfolio-ravindran--dev.github.io-7F3FF2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://github.com/ravindran-dev"><img src="https://img.shields.io/badge/GitHub-ravindran--dev-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="https://www.linkedin.com/in/ravindran-s-982702327"><img src="https://img.shields.io/badge/LinkedIn-Ravindran%20S-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<br />
<a href="https://leetcode.com/u/ravindrans_dev/"><img src="https://img.shields.io/badge/LeetCode-ravindrans__dev-FFA116?style=for-the-badge&logo=leetcode&logoColor=111111" alt="LeetCode" /></a>
<a href="https://stackoverflow.com/users/32134462/ravindran-s"><img src="https://img.shields.io/badge/Stack%20Overflow-Ravindran%20S-F58025?style=for-the-badge&logo=stackoverflow&logoColor=white" alt="Stack Overflow" /></a>
<a href="mailto:ravindrans.dev@gmail.com"><img src="https://img.shields.io/badge/Email-ravindrans.dev%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

<br /><br />

<a href="https://github.com/ravindran-dev"><img src="https://img.shields.io/github/followers/ravindran-dev?label=Follow%20%40ravindran-dev&style=social" alt="Follow @ravindran-dev" /></a>

<sub>If this project helped you, a star on the repo means a lot.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=90&section=footer" width="100%" alt="" />

</div>

<!-- about-the-author:end -->
