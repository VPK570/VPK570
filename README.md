```console
$ whoami
krishna-vp · backend + AI engineer · B.Tech ECE (Biomedical) @ VIT Vellore

$ cat stack.txt
Go · Python · FastAPI · PostgreSQL · Redis · Celery · Docker · RAG · LLM agents

$ ls ~/building
claude-code-by-hand/   adaptive_learning/   circuitlens/
```

<p>
  <a href="https://www.linkedin.com/in/vp-krishna/"><img src="https://img.shields.io/badge/LinkedIn-vp--krishna-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://krishnavp.medium.com/"><img src="https://img.shields.io/badge/Medium-krishnavp-000000?style=flat-square&logo=medium&logoColor=white" alt="Medium" /></a>
  <a href="mailto:krishnavp230907@gmail.com"><img src="https://img.shields.io/badge/Email-krishnavp230907-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

I build backends and the AI that runs on them: Go and Python services, job queues, retrieval pipelines, and the checks that stop a model from being confidently wrong.

> **Now:** rebuilding Claude Code by hand, one feature a week (agent loop, tools, permissions, context), with no AI-written code.
> Episode 1: [*The model can't do anything*](https://krishnavp.medium.com/building-a-mini-claude-code-with-me-1-the-model-cant-do-anything-e70f30975ca8) →

---

### 🛠️ Production work

<table>
<tr>
<td width="50%" valign="top">

**[CodeChef-VIT recruitment portal](https://github.com/CodeChefVIT/recuitment-portal-backend)**
<br/><sub>Go · PostgreSQL · Redis · Docker · EC2</sub>

16 merged PRs. Atomic slot booking with row-locking queries, cancel/move without losing a slot, schema-enforced vacancy rules, Redis-driven evaluation rounds, and the production image + CI deploy to EC2.

</td>
<td width="50%" valign="top">

**[CodeChef-VIT Cookoff 11.0](https://github.com/CodeChefVIT/cookoff-11.0-be)**
<br/><sub>Go · TypeScript · OAuth</sub>

Contest platform used live during the event. VIT-only Google OAuth across backend and portal, admin question APIs, a nil-slice fix in visual solutions, and rate-limit handling. Plus a [k6 load-test kit](https://github.com/VPK570/judge0test) for the Judge0 runner.

</td>
</tr>
</table>

### 🔬 Building

<table>
<tr>
<td width="50%" valign="top">

**[Adaptive Learning Platform](https://github.com/VPK570/adaptive_learning)**
<br/><sub>FastAPI · SurrealDB · Celery · Redis · Next.js · vLLM</sub>

RAG tutor for VIT courses. Gatekeeper → retrieval → generation → verification → citation, hybrid BM25 + vector search with RRF, Bloom-level exam generation, and a self-hostable LLM stack.

</td>
<td width="50%" valign="top">

**[CircuitLens](https://github.com/VPK570/circuitlens)**
<br/><sub>FastAPI · Celery · Pydantic · ngspice · YOLOv8</sub>

Breadboard photo → SPICE netlist → simulation → RAG debugging chat. Models can only *suggest* ground and power; a human review gate, enforced in the schema, decides.

</td>
</tr>
</table>

### 📦 Projects

<table>
<tr>
<td width="50%" valign="top">

**[DisasterTriageNet](https://github.com/VPK570/DisasterTriageNet)**
<br/><sub>LightGBM · SHAP · Flask · Socket.IO · React</sub>

Triage that re-dispatches ambulances the moment a patient gets worse. 12.5% faster assignment for critical victims across 30 benchmark runs.

</td>
<td width="50%" valign="top">

**[SonicPay](https://github.com/VPK570/SonicPay)** 🏆
<br/><sub>C · ESP-IDF · Goertzel DSP · Ed25519 · React Native</sub>

Offline UPI payment proof over sound, verified on an ESP32. Top 8 of 200+ teams at Code2Create, Best Project Without AI.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[TerraSense](https://github.com/VPK570/TerraSense-SDG)** · [live](https://terrasense-wehack.vercel.app)
<br/><sub>Flask · Earth Engine · Twilio · React · Leaflet</sub>

Urban flood digital twin: cloudburst rainfall → ward-level flood maps, evacuation routes, and phone-call emergency dispatch.

</td>
<td width="50%" valign="top">

**[RxScanner](https://github.com/VPK570/OCR)**
<br/><sub>PyTorch · CRAFT · TrOCR · OpenCV · Streamlit</sub>

Handwritten prescription → structured JSON. Per-line confidence with human-review flags and 137 tests.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[PyTorrent](https://github.com/VPK570/CS50X_Final_Project)**
<br/><sub>Python · asyncio · SSE</sub>

BitTorrent client from scratch: BEP 0003, real peers over asyncio, SHA-1 piece checks, live web dashboard.

</td>
<td width="50%" valign="top">

**[SecondBrain](https://github.com/VPK570/SecondBrain)** · [live](https://krishnasecondbrain.vercel.app)
<br/><sub>Next.js · Supabase · Postgres RLS · Playwright</sub>

Offline-first personal OS PWA: tasks, Kanban, block editor, habits, study tracker. Vitest + Playwright CI.

</td>
</tr>
</table>

<details>
<summary><b>More</b>: ML, research tools, hardware, open source</summary>
<br/>

- **Open source:** 2 merged PRs in [brainglobe/brainrender](https://github.com/brainglobe/brainrender) ([#443](https://github.com/brainglobe/brainrender/pull/443), [#444](https://github.com/brainglobe/brainrender/pull/444)), plus [brainglobe-doctor](https://github.com/VPK570/brainglobe-doctor), a stdlib-only install health-check CLI
- [**Gridlock**](https://github.com/VPK570/gridlock): traffic demand forecasting, 89 features, 5-model stacked ensemble, 91.29/100
- [**ResearchRadar**](https://github.com/VPK570/ResearchRadar): finds unexplored links between papers and proposes hypotheses (FastAPI, Gemini, D3)
- [**DevArena**](https://github.com/VPK570/DevArena): competitive frontend arena with in-browser sandbox and AI grading
- [**SerenAI**](https://github.com/VPK570/SerenAI): multi-agent wellness companion (Gemini, Whisper, vocal sentiment)
- [**Syrup quality monitor**](https://github.com/VPK570/new_chem): ESP32 sensor nodes, FastAPI, Next.js, LOF + OCSVM anomaly detection
- [**gsoc-issue-finder**](https://github.com/VPK570/gsoc-issue-finder): finds open, unassigned issues across GSoC orgs (React, Flask, SQLite)
- Verilog: [PWM generator with UART](https://github.com/VPK570/PWM) · [code-lock system](https://github.com/VPK570/dld)

</details>

---

### 🧰 Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,go,fastapi,flask,postgres,redis,docker,aws,pytorch,sklearn,ts,nextjs,react,c,linux,git&perline=16" alt="Python, Go, FastAPI, Flask, PostgreSQL, Redis, Docker, AWS, PyTorch, scikit-learn, TypeScript, Next.js, React, C, Linux, Git" />
</p>
