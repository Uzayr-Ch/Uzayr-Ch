<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=800&size=36&duration=3200&pause=900&color=00FFE0&center=true&vCenter=true&width=1000&height=70&lines=Muhammad+Uzair+Warraich;AI+%26+LLM+Engineering;RAG+and+Backend+Systems;Computer+Vision" alt="Muhammad Uzair Warraich"/>

<br/>

<a href="https://uzayr-ch.github.io/Portfolio"><img src="https://img.shields.io/badge/Portfolio-Live-00FFE0?style=for-the-badge&logo=safari&logoColor=black&labelColor=0d1117"/></a>
<a href="https://www.linkedin.com/in/uzyr-chaudhary/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117"/></a>
<a href="mailto:uzair2145819@gmail.com"><img src="https://img.shields.io/badge/Email-Say_hi-F700FF?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0d1117"/></a>
<img src="https://komarev.com/ghpvc/?username=Uzayr-Ch&style=for-the-badge&color=F700FF&label=PROFILE+VIEWS"/>

<br/>

<img src="https://img.shields.io/badge/PIEAS-BS_CIS_'27-00FFE0?style=flat-square&labelColor=0d1117"/>
<img src="https://img.shields.io/badge/Internships-2-F700FF?style=flat-square&labelColor=0d1117"/>
<img src="https://img.shields.io/badge/Based_in-Rawalpindi%2C_PK-00FFE0?style=flat-square&labelColor=0d1117"/>
<img src="https://img.shields.io/badge/Status-Open_to_AI_roles-F700FF?style=flat-square&labelColor=0d1117"/>

</div>

> [!TIP]
> **Open to AI / LLM engineering and backend roles.** Final-year BS CIS student at PIEAS, graduating 2027.

---

## About

I am a final-year student at the Pakistan Institute of Engineering and Applied Sciences (PIEAS). I like building AI systems end to end: the model, the data feeding it, the API around it, and the screen someone ends up looking at. My favourite problem is making LLMs specific instead of generic, by grounding them in real data and keeping facts in code.

```yaml
education:   BS Computer & Information Sciences, PIEAS (Sep 2023 - May 2027), CGPA 3.63 / 4.00
focus:       LLMs, RAG, backend APIs, computer vision
languages:   Python, C++, Java, SQL
tools:       FastAPI, SQLAlchemy, ChromaDB, Ollama, Groq, Supabase, PyTorch, TensorFlow, React
spoken:      English (professional), Urdu (native)
```

---

## Experience

<details open>
<summary><b>AI Backend Intern, AIgilityX Arabia LLC FZ</b> · Jul - Aug 2026 (8 weeks) · Hybrid</summary>
<br/>

- Prepared multilingual datasets and ran quality checks for an LLM fine-tuning workflow.
- Contributed to a Mistral-based fine-tuning workflow.
- Helped build backend control panels and dashboards on Supabase.

`Python` `Supabase` `Mistral` `LLM fine-tuning` `Data processing`

</details>

<details open>
<summary><b>AI Intern, NASTP Alpha, Software Development Division</b> · 6 weeks · On-site, Rawalpindi</summary>
<br/>

Worked on an ISO 9001:2015 Quality Management System (QMS) tool.

- Contributed to a controlled RAG pipeline: ChromaDB retrieves the exact clause text.
- Worked on a deterministic Python rule engine that decides which clauses apply.
- Python writes the auditable facts (numbers, clause references). A Llama 3 model run through Ollama drafts the prose only.
- Worked on the FastAPI backend, SQLAlchemy models, multi-tenant access checks and the React review interface.

`FastAPI` `ChromaDB` `Ollama` `Llama 3` `React` `SQLAlchemy`

</details>

---

## Projects

<table>
<tr>
<td width="50%" valign="top">

### Sovereign QMS
A personal project on the same problem as the NASTP work. Takes an organization from intake to an auditor-ready document set for ISO 9001 and ISO 14001. Rules decide which clauses apply, code inserts the facts, the LLM drafts narrative only. Every revision is kept under document control.

**30** ISO 9001 documents · **18** ISO 14001 documents · **330+** offline tests (LLM mocked). Runs with a local model (Ollama) or a hosted one (Groq).

`FastAPI` `SQLAlchemy` `ChromaDB` `React` `Docker`

<sub>Private repository.</sub>

</td>
<td width="50%" valign="top">

### Factory Compliance & Alert Escalation
Parses a safety policy PDF, detects violations in video with YOLOv8, classifies severity with a 3-layer matrix, escalates alerts, and stores SHA-256 signed event records (tamper-evident). Streamlit dashboard with five tabs.

`YOLOv8` `OpenCV` `Streamlit` `SQLite`

[Repository](https://github.com/Uzayr-Ch/compliance-policy-detection)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Content-Based Image Retrieval
Image search over **25,144 images** from 4 benchmark datasets (Corel-1K/5K/10K, Caltech-101), comparing ResNet50 and ViT-B/16 features. ViT retrieved **about 2.5x faster on average**. Accuracy depends on the dataset: ViT led on Corel-1K (96.2% mAP), ResNet50 led on Corel-5K and Corel-10K. Streamlit app with optional FAISS search.

`PyTorch` `FAISS` `Streamlit`

[Repository](https://github.com/Uzayr-Ch/CBIR_Project_Advanced)

</td>
<td width="50%" valign="top">

### Multi-Agent Adaptive E-Learning
Programming tutor with **6 cooperating agents** (coordinator, teaching, assessment, knowledge, recommendation, tutor). Bayesian Knowledge Tracing tracks what a learner knows, an exponential forgetting curve decays old knowledge, and Gemini writes lessons and quizzes. I am now rebuilding it as AdaptLearn (private).

`Flask` `React` `BKT` `Gemini`

[Repository](https://github.com/Uzayr-Ch/Multi-Agent_Adaptive_E-Learning_System_With_Knowledge_Tracing)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### Crop Disease Detector <sub>(team project)</sub>
VGG19 transfer-learning classifier for leaf images: **14 classes, 13,024 images** (split 9,112 / 2,600 / 1,312). **91% accuracy** on the 2,600-image evaluation set (notebook classification report), best validation accuracy 93%. Served through a Flask web app. Built with Syed Darain Hyder Kazmi, who wrote most of the commits.

`TensorFlow` `Keras` `Flask`

[Repository](https://github.com/Uzayr-Ch/Crop-Disease-Detector)

</td>
</tr>
</table>

---

## Skills

| Area | What I use |
|:--|:--|
| LLMs | RAG, prompt design, Mistral fine-tuning (internship), Ollama, Groq, Gemini |
| Backend | FastAPI, SQLAlchemy, Alembic, REST, Docker |
| Data | PostgreSQL, SQLite, ChromaDB, FAISS, Supabase |
| Vision | YOLOv8, ResNet50, ViT, VGG19, OpenCV |
| Frontend | React, Vite, Tailwind |
| Parallel computing | CUDA, OpenMP, Pthreads (coursework) |

<div align="center">

<img src="https://skillicons.dev/icons?i=py,cpp,java,fastapi,postgres,sqlite,supabase,pytorch,tensorflow,opencv,react,vite,tailwind,docker,git,github&theme=dark"/>

</div>

---

## Certifications

- Google AI Professional Certificate (Coursera / Google)
- Prompt Engineering with OpenAI (Cognitive Class AI)
- Working with the OpenAI API, Understanding Machine Learning, Understanding AI, Intermediate Python, Intermediate SQL, Data Manipulation with pandas (DataCamp)

---

## GitHub stats

<div align="center">
<a href="https://github.com/Uzayr-Ch"><img src="https://ghchart.rshah.org/00FFE0/Uzayr-Ch" alt="Contribution calendar" width="100%"/></a>
<br/>
<img src="https://streak-stats.demolab.com/?user=Uzayr-Ch&hide_border=true&background=0d1117&stroke=00FFE0&ring=F700FF&fire=F700FF&currStreakNum=FFFFFF&sideNums=FFFFFF&currStreakLabel=00FFE0&sideLabels=c9d1d9&dates=8b949e" alt="GitHub streak"/>
<br/>
<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Uzayr-Ch&theme=tokyonight&bg_color=0d1117" alt="Profile details" width="100%"/>
</div>

> [!NOTE]
> Several of my repositories are private, so these cards count only part of my work.

---

<div align="center">

<sub>Always a student, always building.</sub>

</div>
