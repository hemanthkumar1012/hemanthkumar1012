<p align="center">
  <img src="assets/hero.png" width="100%" alt="Hemanth Kumar, AI and backend engineer. I build AI systems that keep working when something breaks.">
</p>

<p align="center">
  <a href="https://hemanthkumar1012.github.io/Hemanth-kumar-portfolio/portfolio-v3.html"><b>Portfolio</b></a> &nbsp;|&nbsp;
  <a href="https://www.linkedin.com/in/v-hemanth-kumar-yadav/"><b>LinkedIn</b></a> &nbsp;|&nbsp;
  <a href="https://leetcode.com/u/hemanthkumar1012/"><b>LeetCode</b></a> &nbsp;|&nbsp;
  <a href="mailto:hemanthkumaryadav13@gmail.com"><b>Email</b></a>
</p>

Final-year B.Tech Computer Science student in Tirupati, India. I build LLM applications and the backends behind them.

**Open to AI engineer, backend and SDE roles.** Write to me at [hemanthkumaryadav13@gmail.com](mailto:hemanthkumaryadav13@gmail.com).

## Projects

<a href="https://github.com/hemanthkumar1012/LLM-Gateway"><img src="assets/llm-gateway.png" width="100%" alt="LLM Gateway: one address for every AI model. 100% of requests answered during a simulated outage, 3.8 ms added to a typical request."></a>

**LLM Gateway** moves each request to a backup when a provider fails or is slow. It also gives every team a budget and a rate limit, and hides personal data before a prompt leaves.<br>
Python, FastAPI, Redis, LangGraph, React.js, Docker<br>
[**Live demo**](https://llm-gateway-lac.vercel.app) &nbsp;|&nbsp; [**Code**](https://github.com/hemanthkumar1012/LLM-Gateway)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/hemanthkumar1012/retrieval-lab"><img src="assets/retrieval-lab.png" width="100%" alt="Retrieval Lab: RAG with hybrid search. Keyword search nDCG@10 is 0.69, up from 0.42."></a>

Answers questions over your own documents, cites the page, and says so when the answer is not there.

Python, FastAPI, pgvector, BM25, ONNX Runtime

[**Live demo**](https://retrieval-lab1.vercel.app) &nbsp;|&nbsp; [**Code**](https://github.com/hemanthkumar1012/retrieval-lab)
</td>
<td width="50%" valign="top">
<a href="https://github.com/hemanthkumar1012/LedgerCrew"><img src="assets/ledgercrew.png" width="100%" alt="LedgerCrew: multi-agent workflow system. No wrong payments in 4,254 stress-test runs."></a>

Agents check supplier invoices against orders and past decisions. Anything doubtful goes to a person.

LangGraph, MCP, PostgreSQL, Celery, React.js

[**Live demo**](https://ledgercrew.vercel.app) &nbsp;|&nbsp; [**Code**](https://github.com/hemanthkumar1012/LedgerCrew)
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/hemanthkumar1012/agentguard"><img src="assets/agentguard.png" width="100%" alt="AgentGuard: runtime security for AI agents. 4 of 4 published attacks, rebuilt as tests, were stopped."></a>

A firewall between AI agents and their tools. It tracks where data came from and blocks leaks.

Python, FastAPI, Redis, OPA, Next.js

[**Live demo**](https://agentguard-lv3q.vercel.app) &nbsp;|&nbsp; [**Code**](https://github.com/hemanthkumar1012/agentguard)
</td>
<td width="50%" valign="top">
<a href="https://github.com/hemanthkumar1012/AI-Research-Agent"><img src="assets/nyna.png" width="100%" alt="Nyna: AI research agent. Every cited sentence is checked against its source."></a>

Plans a question, searches the web and arXiv, writes a cited report, then corrects its own citations.

Python, Gemini API, BM25, embeddings, SQLite

[**Live demo**](https://ai-research-agent-two-rouge.vercel.app) &nbsp;|&nbsp; [**Code**](https://github.com/hemanthkumar1012/AI-Research-Agent)
</td>
</tr>
</table>

<a href="https://github.com/hemanthkumar1012/concall-pulse"><img src="assets/concall-pulse.png" width="100%" alt="Concall Pulse: summaries of NSE and BSE earnings calls, with the source sentence behind every line."></a>

**Concall Pulse** watches both exchanges for new earnings-call transcripts. Code checks every quote and number in the AI summary against the transcript.<br>
Python, Gemini API, WebSocket, SQLite<br>
[**Code**](https://github.com/hemanthkumar1012/concall-pulse)

<sub>Screens show sample or demo data.</sub>

## Measured results

<img src="assets/results.png" width="100%" alt="Requests answered while a provider is down: 0.2% without the gateway, 100% with it. Keyword search nDCG@10: 0.42 with Postgres ranking, 0.69 with BM25. Test attacks stopped: 6 of 10 in the first version, 9 of 10 in AgentGuard now.">

<sub>The outage test uses simulated providers. The LedgerCrew stress test damages scripted model answers on purpose; it does not use a real AI model. Search is measured on 300 BEIR SciFact queries. The first AgentGuard version stopped those six only by asking for approval on every request with an email address. Methods and limits: <a href="https://github.com/hemanthkumar1012/LLM-Gateway#measured-results">LLM Gateway</a>, <a href="https://github.com/hemanthkumar1012/retrieval-lab#benchmarks">Retrieval Lab</a>, <a href="https://github.com/hemanthkumar1012/agentguard#results">AgentGuard</a>.</sub>

## Tech stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.png">
  <img src="assets/stack-light.png" width="100%" alt="AI: LangGraph, LangChain, Gemini API, MCP, ONNX Runtime. Languages: Python, TypeScript, JavaScript, Java. Backend: FastAPI, Node.js, Express.js, Spring Boot. Frontend: React.js, Next.js. Data: PostgreSQL, Redis, MongoDB, MySQL, Supabase. Delivery: Docker, GitHub Actions, Vercel, Prometheus, Grafana.">
</picture>

## Experience and education

**Backend Developer Intern**, Twwios Technologies Private Limited<br>
Sep 2026 to Dec 2026

**Machine Learning Intern** (virtual), Cognifyz Technologies<br>
Aug 2026 to Sep 2026

**B.Tech, Computer Science Engineering**, Sri Venkateswara University College of Engineering<br>
2024 to 2027
