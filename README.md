<h1 align="center">Rui Neves</h1>
<h3 align="center">Software Developer · Systems Programming · AI & Agentic Systems</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/ruiferna/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <img src="https://img.shields.io/badge/42_Porto-000000?style=for-the-badge&logo=42&logoColor=white" />
  <img src="https://img.shields.io/badge/Location-Porto%2C_PT-lightgrey?style=for-the-badge&logo=googlemaps&logoColor=white" />
</p>

---

## 👨‍💻 About Me

Software Developer with a strong foundation in **systems programming (C/C++/Unix)** and modern **AI automation (Python/Agentic Stack)**. Currently advancing through the **42 Porto** curriculum — a rigorous, peer-to-peer learning environment focused on C, algorithms, and Unix architecture.

Passionate about **Linux systems**, **network security**, and building **production-grade AI pipelines**. Recently completed certifications in RAG, Generative AI, Agentic AI, and Vector Databases (Qdrant), and shipped a full-stack AI-powered documentation search engine as a capstone project.

> *"First, solve the problem. Then, write the code."*

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top"><a href="https://ruiribeiro04.github.io/sinewkit/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/etch.webp"><img width="100%" src="assets/etch.gif" alt="SinewKit — Native UI for Blood"></picture></a><br><strong>SinewKit</strong> · <a href="https://ruiribeiro04.github.io/sinewkit/components.html#motion">Motion lab</a> · <a href="https://github.com/ruiribeiro04/sinewkit">Code</a><br>Move native Android views without rebuilding the screen on every frame.</td>
<td width="50%" valign="top"><a href="https://github.com/ruiribeiro04/minilibx-qdrant-search-engine"><img width="100%" src="assets/minilibx.webp" alt="MiniLibX — Hybrid documentation search"></a><br><strong>MiniLibX Search</strong> · <a href="https://github.com/ruiribeiro04/minilibx-qdrant-search-engine">Code</a><br>Find a graphics function by keyword or ask a question about the MiniLibX docs.</td>
</tr>
<tr>
<td width="50%" valign="top"><img width="100%" src="assets/kariomi-brief.webp" alt="Kariomi — Private interview research project"><br><strong>Kariomi</strong> · Private project<br>Six agents research a company and turn their findings into an interview brief.</td>
<td width="50%" valign="top"><a href="https://github.com/ruiribeiro04/Kariomi-Mini"><img width="100%" src="assets/kariomi-mini.webp" alt="Kariomi-Mini — Résumé and cover letter editor"></a><br><strong>Kariomi-Mini</strong> · <a href="https://github.com/ruiribeiro04/Kariomi-Mini">Code</a><br>Match a résumé to a job description and export a tailored application as a PDF.</td>
</tr>
</table>

<details>
<summary><strong>SinewKit — Native mobile UI in Blood</strong></summary>
<br/>

I maintain an Android-first extension of <a href="https://github.com/tuancookiez-hub/bone-native">Bone Native</a>. My work focuses on per-frame transforms, native input, private documents and HTTP streaming.

- [Try the interactive tilt demo](https://ruiribeiro04.github.io/sinewkit/components.html#motion) with pointer or keyboard controls.
- [Explore the Android host and frame protocol](https://github.com/ruiribeiro04/sinewkit/blob/main/docs/architecture.md).
- [Read the regression tests](https://github.com/ruiribeiro04/sinewkit/blob/main/bone/pose_tests.blood) that check whether a fast frame agrees with the next full draw.

</details>

<details>
<summary><strong>🔍 MiniLibX Qdrant Search Engine</strong> — AI-powered hybrid search engine for MiniLibX docs &nbsp;·&nbsp; <a href="https://github.com/ruiribeiro04/minilibx-qdrant-search-engine">GitHub</a></summary>
<br/>

- **Hybrid Search** — Qdrant with dense (BGE-small-en-v1.5), sparse (BM25) & reranking (ColBERT v2)
- **Dual-mode UI** — Google-style Search Assist + full conversational AI Agent mode
- **Two LangGraph agents** — lightweight `gpt-4o-mini` Assist Agent + full ReAct Agent with 5 RAG tools
- **AG-UI protocol** — real-time generative UI cards streamed via `ag-ui-langgraph`
- **Full-stack** — FastAPI · Next.js 16 / React 19 · Zustand · shadcn/ui
- **Data pipeline** — Jupyter notebook → LLM-structured docs → Qdrant ingestion

</details>

<details>
<summary><strong>🏢 Kariomi — Company Deep Research Agent</strong> — Agentic pipeline for interview intelligence reports</summary>
<br/>

- **6-agent team** (Agno) — tech stack, job patterns, sector context, pain points, pitch strategy, report generation
- **Personalized output** — STAR stories, interviewer-type mapping (HR / Tech Lead / PM / CFO), 3 elevator pitch variants
- **Staged MD/PDF report** with human-confirmation checkpoint before finalization

</details>

<details>
<summary><strong>📄 Kariomi-Mini — AI Resume & Cover Letter Tailor</strong> &nbsp;·&nbsp; <a href="https://github.com/ruiribeiro04/Kariomi-Mini/">GitHub</a></summary>
<br/>

- **Multi-agent pipeline** — Profile Extractor · Job Analyzer · Fit Analyzer · Resume Tailor · Cover Letter Crafter · Reviewer
- **LangGraph orchestration** — state-managed workflows with Pydantic validation
- **Privacy by Design** — all data processed in-memory, never persisted to disk
- **PDF export** — polished resumes and cover letters ready to send

</details>

---

## 🎓 42 Porto — Common Core

<p>
  <img src="https://profile.intra.42.fr/assets/42_logo-7dfc9110a5319a308863b96bda33cea995046d1731cebb735e41b16255106c12.svg" alt="42 Logo" width="30px" align="left" />
  &nbsp; Currently at <strong>Milestone 5 — C++ (CPP Modules)</strong>
</p>

<br/>

| Milestone | Project | Status |
|:---------:|---------|:------:|
| 5 | CPP Modules (42-cpp) | 🚧 |
| 4 | Cub3d | ✅ |
| 3 | [Minishell](https://github.com/ruiribeiro04/42-minishell) | ✅ |
| 3 | [Philosophers](https://github.com/ruiribeiro04/42_philosophers) | ✅ |
| 3 | Exam Rank 03 | ✅ |
| 2 | [So Long](https://github.com/ruiribeiro04/42_so_long) | ✅ |
| 2 | [Push_swap](https://github.com/ruiribeiro04/42_push_swap) | ✅ |
| 2 | Exam Rank 02 | ✅ |
| 1 | Born2beRoot | ✅ |
| 1 | [Get Next Line](https://github.com/ruiribeiro04/42_get_next_line) | ✅ |
| 1 | [ft_printf](https://github.com/ruiribeiro04/42_ft_printf) | ✅ |
| 0 | Libft | ✅ |

---

## 🛠️ Tech Stack

### Systems & Low-Level
![C](https://img.shields.io/badge/C-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Shell Script](https://img.shields.io/badge/Bash-%23121011.svg?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

### Backend & APIs
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Django](https://img.shields.io/badge/Django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white)
![Django REST](https://img.shields.io/badge/Django_REST-ff1709?style=for-the-badge&logo=django&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white)

### AI & Agentic Frameworks
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-7C3AED?style=for-the-badge&logo=llama&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![CrewAI](https://img.shields.io/badge/CrewAI-FF6B6B?style=for-the-badge)
![AutoGen](https://img.shields.io/badge/AutoGen-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

### Vector & Graph Databases
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-F97316?style=for-the-badge)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)

### Frontend
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)

### DevOps & Infrastructure
![Docker](https://img.shields.io/badge/Docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![Git](https://img.shields.io/badge/Git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white)

### Debugging & Tools
![GDB](https://img.shields.io/badge/GDB-A8B9CC?style=for-the-badge&logo=gnu&logoColor=black)
![Valgrind](https://img.shields.io/badge/Valgrind-6D00CC?style=for-the-badge)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)

### Web Scraping & Automation
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-3776AB?style=for-the-badge&logo=python&logoColor=white)

---

## 📜 Certifications

| Year | Certificate | Issuer |
|------|-------------|--------|
| 2026 | Qdrant Essentials Course | Qdrant Academy |
| 2026 | IBM RAG and Agentic AI | IBM / Coursera |
| 2026 | Retrieval Augmented Generation Specialization | Packt / Coursera |
| 2026 | Hugging Face Agents Course | Hugging Face |
| 2025 | n8n Course Level 2 | n8n |
| 2018 | Introduction to Hacking and Pentesting (Python) | Solyd Offensive Security |

---

## 📫 Let's Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Rui_Neves-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ruiferna/)

---

<p align="center">
  <i>Open to Software Developer · Backend · AI Engineering opportunities — feel free to reach out!</i>
</p>
