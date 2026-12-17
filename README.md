<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:0D1117,50:1B1F27,100:0D1117&text=Daksha%20Mehta&fontColor=E7E2D6&fontSize=40&fontAlignY=34&animation=fadeIn&desc=Agentic%20AI%20%2F%20MLOps&descAlignY=58&descSize=16&descColor=C99A5B" alt="Daksha Mehta" />
  <br />
  <a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&pause=1500&color=8A9BA8&center=true&vCenter=true&width=520&height=32&lines=Agentic+AI+systems%2C+end+to+end.;Multi-agent+orchestration.;FastAPI+backends.+MLOps+that+ships." alt="Typing SVG" /></a>
</p>

## About

<img align="left" width="190" src="assets/ice-bear.png" alt="Ice Bear resting his chin on his paws, content and unbothered" />

B.Tech Information Technology at **ABV-IIITM Gwalior**, class of 2029. I build **agentic AI systems** — the kind where several specialized agents have to agree on an answer — and the **MLOps** around them, because a model that never leaves a notebook hasn't done anything yet.

Most of what I work on sits at the seam between the two: an agent that calls five external services and still has to return something trustworthy, a classifier that has to notice when the data underneath it has quietly shifted. The interesting problems are rarely the model. They're the schema, the retry, the drift test that fires at 3am.

Outside the code, I was the **Vice Chair of the IEEE Student Branch** at ABV-IIITM Gwalior, where I ran logistics for hackathons that pull 1,000+ participants and mentored juniors through their first GenAI projects.

---

## Open Source

**[30 merged PRs across 10 repositories](https://github.com/search?q=author%3ADaksha1611+is%3Apr+is%3Amerged+-user%3ADaksha1611+-repo%3ASK8-infi%2FICGST-2026&type=pullrequests)** since September 2026, with 31 more open (krkn, Harbor, kthena, ScanCode and others).

- **OpenVINO Model Server, OpenVINO and OpenVINO GenAI** (20 merged) — C++ and Python fixes in LLM serving (tool-call arguments, rerank and request validation, tokenizer output, generation limits), plus converter, Python API, benchmark_app, frontend-test and GenAI KV-cache issues.
- **Flyte (5), Feast, kgateway, PipeCD, OpenLineage, Podman** — a Go concurrency leak in Flyte's event-watcher cache (with `-race` tests), GPU/TPU resource mapping, retry-backoff overflow and UDF serialization, plus Go and Java bugs in kgateway, PipeCD and OpenLineage.

---

## Experience

**Software Engineer Intern (AI Systems), Ryse Technologies** · June – August 2026, remote

Built the central orchestration service routing **10,000+ tasks a day**, then optimized its routing and dispatch path to cut misrouted payloads by **33%** and dispatch latency by **24%**. Also developed backend microservices with persistent data layers that keep task state intact across long-running distributed jobs.

---

## Selected Work

### [Themis — AI Pull-Request Reviewer & Eval Harness](https://github.com/Daksha1611/Themis)

A GitHub App that reviews Python PRs for logic and security bugs: HMAC-verified webhooks, a Redis/ARQ job queue, a **LiteLLM** provider-fallback cascade with schema-validated output, and Langfuse tracing.

It is measured on a **238-case benchmark** built from five open-source repos. On the 121-case dev split it reaches **66.9% precision** (95% CI 58–75%) against 38.7% for a chance baseline. Repo-context retrieval (tree-sitter plus Qdrant hybrid search) raised definition recall from 25% to 63.5% at 4k tokens.

![Python](https://img.shields.io/badge/Python-14161B?style=flat-square&logo=python&logoColor=C7C0AE) ![FastAPI](https://img.shields.io/badge/FastAPI-14161B?style=flat-square&logo=fastapi&logoColor=C7C0AE) ![Redis](https://img.shields.io/badge/Redis-14161B?style=flat-square&logo=redis&logoColor=C7C0AE) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14161B?style=flat-square&logo=postgresql&logoColor=C7C0AE) ![Qdrant](https://img.shields.io/badge/Qdrant-14161B?style=flat-square&logo=qdrant&logoColor=C7C0AE) ![LiteLLM](https://img.shields.io/badge/LiteLLM-14161B?style=flat-square&logoColor=C7C0AE)

### [Pocket Change — Spending Limits for AI Agents](https://github.com/Daksha1611/Pocket-Change) · [AWS port](https://github.com/Daksha1611/AWS_) · [Demo](https://pocket-change-590042703212.asia-south1.run.app/)

A fail-closed payment gateway for AI agents: attenuable **Biscuit** capability tokens under one signed ceiling, a cumulative-spend ledger with two-phase reservations, idempotency keys and a hash-linked audit log, on Razorpay test mode.

An INR 6,00,000 task decomposed into a **121-node agent tree** could not exceed its ceiling, at 0.18 ms per check in memory (~190 ms Firestore-backed). Deployed on Cloud Run and ported to AWS.

![Python](https://img.shields.io/badge/Python-14161B?style=flat-square&logo=python&logoColor=C7C0AE) ![FastAPI](https://img.shields.io/badge/FastAPI-14161B?style=flat-square&logo=fastapi&logoColor=C7C0AE) ![Biscuit](https://img.shields.io/badge/Biscuit-14161B?style=flat-square&logoColor=C7C0AE) ![Firestore](https://img.shields.io/badge/Firestore-14161B?style=flat-square&logo=firebase&logoColor=C7C0AE) ![DynamoDB](https://img.shields.io/badge/DynamoDB-14161B?style=flat-square&logoColor=C7C0AE) ![Razorpay](https://img.shields.io/badge/Razorpay-14161B?style=flat-square&logo=razorpay&logoColor=C7C0AE)

### [Interlock — Guarded Payment-Recovery Agent](https://github.com/Daksha1611/Interlock) · [Explorer](https://daksha1611.github.io/Interlock/)

An LLM agent proposes payment-recovery actions, and a deterministic gate of 13 invariants alone can move money. Every decision is replayable offline.

On 150 held-out orders (simulated outcome model) it recovered **46.0%** against 27.3% for scheduled retry with zero policy violations, and blocked all 31 dangerous proposals in a 100-decision adversarial suite while denying none of the 69 safe ones.

![Python](https://img.shields.io/badge/Python-14161B?style=flat-square&logo=python&logoColor=C7C0AE) ![FastAPI](https://img.shields.io/badge/FastAPI-14161B?style=flat-square&logo=fastapi&logoColor=C7C0AE) ![LLM Agents](https://img.shields.io/badge/LLM_Agents-14161B?style=flat-square&logoColor=C7C0AE) ![YAML Policy Engine](https://img.shields.io/badge/YAML_Policy_Engine-14161B?style=flat-square&logoColor=C7C0AE)

### [PaperSynth — Multi-Paper Implementation-Spec Synthesizer](https://github.com/Daksha1611/papersynth)

An 8-stage LLM pipeline that turns related ML papers into one provenance-traced, conflict-annotated implementation spec. Claims absent from their cited span are rejected, and unresolved conflicts go to a human. 632 tests.

![Python](https://img.shields.io/badge/Python-14161B?style=flat-square&logo=python&logoColor=C7C0AE) ![Pydantic](https://img.shields.io/badge/Pydantic-14161B?style=flat-square&logo=pydantic&logoColor=C7C0AE) ![Typer](https://img.shields.io/badge/Typer-14161B?style=flat-square&logoColor=C7C0AE) ![NetworkX](https://img.shields.io/badge/NetworkX-14161B?style=flat-square&logoColor=C7C0AE) ![JSON Schema](https://img.shields.io/badge/JSON_Schema-14161B?style=flat-square&logoColor=C7C0AE)

<details>
<summary><strong>Also on the shelf</strong> — hackathon builds and earlier work</summary>
<br />

- [**AAFA**](https://github.com/Daksha1611/AI-Agent-Financial-Analyst) — multi-agent financial analysis on CrewAI and FastAPI.
- [**Network Security**](https://github.com/Daksha1611/NetworkSecurity) — phishing-detection MLOps pipeline with drift tests, MLflow and AWS deployment.
- [**InterVue**](https://github.com/Daksha1611/InterVue) — AI-powered interview coach with hybrid resume scoring and voice interaction.
- [**pharos**](https://github.com/Daksha1611/pharos) — disaster resource orchestration, turning multilingual distress signals into something dispatchable.
- [**In-Depth EDA**](https://github.com/Daksha1611/In-Depth-Exploratory-Data-Analysis-EDA-) — kept around because it's where the statistics habits started.

</details>

---

## Stack

**Languages**

![Python](https://img.shields.io/badge/Python-14161B?style=for-the-badge&logo=python&logoColor=C7C0AE)
![C++](https://img.shields.io/badge/C++-14161B?style=for-the-badge&logo=cplusplus&logoColor=C7C0AE)
![JavaScript](https://img.shields.io/badge/JavaScript-14161B?style=for-the-badge&logo=javascript&logoColor=C7C0AE)
![TypeScript](https://img.shields.io/badge/TypeScript-14161B?style=for-the-badge&logo=typescript&logoColor=C7C0AE)
![Go](https://img.shields.io/badge/Go-14161B?style=for-the-badge&logo=go&logoColor=C7C0AE)
![SQL](https://img.shields.io/badge/SQL-14161B?style=for-the-badge&logo=postgresql&logoColor=C7C0AE)
![Java](https://img.shields.io/badge/Java-14161B?style=for-the-badge&logo=openjdk&logoColor=C7C0AE)
![Verilog](https://img.shields.io/badge/Verilog-14161B?style=for-the-badge&logoColor=C7C0AE)

**AI / ML**

![Generative AI](https://img.shields.io/badge/Generative_AI-1E1812?style=for-the-badge&logo=openai&logoColor=C99A5B)
![Agentic AI](https://img.shields.io/badge/Agentic_AI-1E1812?style=for-the-badge&logoColor=C99A5B)
![CrewAI](https://img.shields.io/badge/CrewAI-1E1812?style=for-the-badge&logoColor=C99A5B)
![LiteLLM](https://img.shields.io/badge/LiteLLM-1E1812?style=for-the-badge&logoColor=C99A5B)
![RAG](https://img.shields.io/badge/RAG-1E1812?style=for-the-badge&logoColor=C99A5B)
![Qdrant](https://img.shields.io/badge/Qdrant-1E1812?style=for-the-badge&logo=qdrant&logoColor=C99A5B)
![Google ADK](https://img.shields.io/badge/Google_ADK-1E1812?style=for-the-badge&logo=google&logoColor=C99A5B)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1E1812?style=for-the-badge&logo=scikitlearn&logoColor=C99A5B)
![TensorFlow](https://img.shields.io/badge/TensorFlow-1E1812?style=for-the-badge&logo=tensorflow&logoColor=C99A5B)
![Keras](https://img.shields.io/badge/Keras-1E1812?style=for-the-badge&logo=keras&logoColor=C99A5B)
![MLflow](https://img.shields.io/badge/MLflow-1E1812?style=for-the-badge&logo=mlflow&logoColor=C99A5B)
![PyTorch](https://img.shields.io/badge/PyTorch-1E1812?style=for-the-badge&logo=pytorch&logoColor=C99A5B)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-1E1812?style=for-the-badge&logo=huggingface&logoColor=C99A5B)
![Sentence Transformers](https://img.shields.io/badge/Sentence_Transformers-1E1812?style=for-the-badge&logoColor=C99A5B)
![LangChain](https://img.shields.io/badge/LangChain-1E1812?style=for-the-badge&logo=langchain&logoColor=C99A5B)
![ChromaDB](https://img.shields.io/badge/ChromaDB-1E1812?style=for-the-badge&logoColor=C99A5B)
![Langfuse](https://img.shields.io/badge/Langfuse-1E1812?style=for-the-badge&logoColor=C99A5B)
![AWS Bedrock](https://img.shields.io/badge/AWS_Bedrock-1E1812?style=for-the-badge&logoColor=C99A5B)
![Strands Agents](https://img.shields.io/badge/Strands_Agents-1E1812?style=for-the-badge&logoColor=C99A5B)

**Backend / APIs**

![FastAPI](https://img.shields.io/badge/FastAPI-14161B?style=for-the-badge&logo=fastapi&logoColor=C7C0AE)
![Pydantic](https://img.shields.io/badge/Pydantic-14161B?style=for-the-badge&logo=pydantic&logoColor=C7C0AE)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-14161B?style=for-the-badge&logo=sqlalchemy&logoColor=C7C0AE)
![Node.js](https://img.shields.io/badge/Node.js-14161B?style=for-the-badge&logo=nodedotjs&logoColor=C7C0AE)
![Express](https://img.shields.io/badge/Express-14161B?style=for-the-badge&logo=express&logoColor=C7C0AE)
![WebSockets](https://img.shields.io/badge/WebSockets-14161B?style=for-the-badge&logoColor=C7C0AE)
![JWT](https://img.shields.io/badge/JWT-14161B?style=for-the-badge&logo=jsonwebtokens&logoColor=C7C0AE)
![Alembic](https://img.shields.io/badge/Alembic-14161B?style=for-the-badge&logoColor=C7C0AE)

**Cloud / DevOps**

![AWS](https://img.shields.io/badge/AWS-14161B?style=for-the-badge&logo=amazonwebservices&logoColor=C7C0AE)
![Azure](https://img.shields.io/badge/Azure-14161B?style=for-the-badge&logo=microsoftazure&logoColor=C7C0AE)
![Docker](https://img.shields.io/badge/Docker-14161B?style=for-the-badge&logo=docker&logoColor=C7C0AE)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-14161B?style=for-the-badge&logo=githubactions&logoColor=C7C0AE)
![GCP Cloud Run](https://img.shields.io/badge/GCP_Cloud_Run-14161B?style=for-the-badge&logo=googlecloud&logoColor=C7C0AE)
![pytest](https://img.shields.io/badge/pytest-14161B?style=for-the-badge&logo=pytest&logoColor=C7C0AE)
![Vitest](https://img.shields.io/badge/Vitest-14161B?style=for-the-badge&logo=vitest&logoColor=C7C0AE)
![Playwright](https://img.shields.io/badge/Playwright-14161B?style=for-the-badge&logoColor=C7C0AE)
![Linux](https://img.shields.io/badge/Linux-14161B?style=for-the-badge&logo=linux&logoColor=C7C0AE)
![Git](https://img.shields.io/badge/Git-14161B?style=for-the-badge&logo=git&logoColor=C7C0AE)

**Data / Frontend**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14161B?style=for-the-badge&logo=postgresql&logoColor=C7C0AE)
![MongoDB](https://img.shields.io/badge/MongoDB-14161B?style=for-the-badge&logo=mongodb&logoColor=C7C0AE)
![Redis](https://img.shields.io/badge/Redis-14161B?style=for-the-badge&logo=redis&logoColor=C7C0AE)
![DynamoDB](https://img.shields.io/badge/DynamoDB-14161B?style=for-the-badge&logoColor=C7C0AE)
![pandas](https://img.shields.io/badge/pandas-14161B?style=for-the-badge&logo=pandas&logoColor=C7C0AE)
![NumPy](https://img.shields.io/badge/NumPy-14161B?style=for-the-badge&logo=numpy&logoColor=C7C0AE)
![Streamlit](https://img.shields.io/badge/Streamlit-14161B?style=for-the-badge&logo=streamlit&logoColor=C7C0AE)
![React](https://img.shields.io/badge/React-14161B?style=for-the-badge&logo=react&logoColor=C7C0AE)
![Next.js](https://img.shields.io/badge/Next.js-14161B?style=for-the-badge&logo=nextdotjs&logoColor=C7C0AE)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-14161B?style=for-the-badge&logo=tailwindcss&logoColor=C7C0AE)
![Vite](https://img.shields.io/badge/Vite-14161B?style=for-the-badge&logo=vite&logoColor=C7C0AE)
![Redux](https://img.shields.io/badge/Redux-14161B?style=for-the-badge&logo=redux&logoColor=C7C0AE)
![Firebase](https://img.shields.io/badge/Firebase-14161B?style=for-the-badge&logo=firebase&logoColor=C7C0AE)
![SciPy](https://img.shields.io/badge/SciPy-14161B?style=for-the-badge&logo=scipy&logoColor=C7C0AE)

---

## Beyond The Code

- **AWS Certified AI Practitioner** ([AIF-C01](https://www.credly.com/badges/4590d291-96a6-40f2-b3e1-ae48346b0d4d/public_url)), plus a Complete Data Science & ML Bootcamp.
- **Ex Vice Chair, IEEE Student Branch, ABV-IIITM Gwalior** — led sponsorship, logistics, and operations for Hacksagon 2026 and Hackagon, supporting 1,000+ on-site participants and 5,000+ registrations, and coordinated the IEEE IATMSI international conference.
- **Technical mentorship** — mentoring 200+ juniors, running sessions on Generative AI and ML fundamentals, walking students through designing and shipping their first AI projects.

---

## GitHub Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Daksha1611&hide_border=true&background=00000000&stroke=8A9BA8&ring=C99A5B&fire=C99A5B&currStreakLabel=C99A5B&sideLabels=8A9BA8&dates=8A9BA8&currStreakNum=E7E2D6&sideNums=E7E2D6&titleColor=E7E2D6" alt="GitHub streak" width="430" />
  &nbsp;
  <img src="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=Daksha1611&layout=compact&langs_count=8&hide_border=true&bg_color=00000000&title_color=E7E2D6&text_color=8A9BA8" alt="Top languages" width="340" />
</p>

---

<p align="center">
  <a href="https://www.linkedin.com/in/daksha1611">
    <img src="https://img.shields.io/badge/linkedin-14161B?style=for-the-badge&logo=linkedin&logoColor=C7C0AE" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="mailto:mehtadaksha1611@gmail.com">
    <img src="https://img.shields.io/badge/email-14161B?style=for-the-badge&logo=gmail&logoColor=C7C0AE" alt="Email" />
  </a>
  &nbsp;
  <a href="https://github.com/Daksha1611">
    <img src="https://img.shields.io/badge/github-14161B?style=for-the-badge&logo=github&logoColor=C7C0AE" alt="GitHub" />
  </a>
</p>

<p align="center">
  <i>Still building. Still shipping. Still learning what breaks in production.</i>
</p>

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=90&color=0:0D1117,50:1B1F27,100:0D1117&section=footer" alt="" />
</p>
