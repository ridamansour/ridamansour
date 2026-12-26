# Hi, I'm Rida Mansour :D

I started programming in 2016 at 10 years old on a Raspberry Pi—flashing OSes, terminal scripting, and breaking systems. By 9th grade, I turned that curiosity into structured engineering with Java—building a solid foundation in OOP, data structures, and system design through high school projects ranging from Android applications to Arabic NLP tools. That "open it up and see how it works" instinct has evolved directly into how I architect production systems today.

Today I'm an ML Engineer and Information Technology student (Dual Studies) at Al-Quds University, recently back from an exchange semester at Mälardalen University in Sweden. I specialize in taking complex ML systems end-to-end—from raw data foundations to production serving. My sweet spot is the retrieval → ranking → recommendation stack: getting the exact right thing in front of the right person.

---

## What I'm doing right now

* 🤖 **Candit @ DevelopOn:** the ML platform for an AI recruiting product in Arabic and English (pre-launch). I'm its sole engineer: I set the architecture and direct AI-assisted, test-first development with Claude Code, now at 8,900+ passing tests. My focus is graph-based candidate–job matching.

* 🎙️ **On-device AI interviewer (prototype):** a photoreal Gaussian-splat avatar drawn entirely in the browser, with English and Arabic lip sync and no server GPU. It held a steady 30 fps through a 30-minute test on a Galaxy S24 FE.

* 🔬 **AI oversight research:** 38 preregistered experiments, all in simulation, on what oversight does to a learning agent: whether it keeps behaviours that oversight suppresses, and what happens when a controller follows reward or a wrong proxy. I set the questions and theory and interpret the results; Claude Code implements and runs the experiments.

* 📱 **[WardrobeGenie Mobile](https://github.com/ridamansour/WardrobeGenie-Mobile):** four quantised models (a garment detector, CLIP and an outfit stylist) running fully on the phone, so the wardrobe never leaves the device. Built from an HCI prototype that went through personas, a heuristic review and think-aloud usability tests.

* 📚 **MLOps & Agentic AI:** Completing DeepLearning.AI's **MLOps Specialization** (focusing on data validation, concept drift, and human-level performance baselines) while building with **LangChain** and **LangGraph**.

* 🧠 **Local, LLM-Free AI:** Continuing to build fully local ML pipelines designed around deterministic inference, embedding-based retrieval, and commercially safe architectures without relying on external LLM APIs.

---

## How I work

I gravitate toward total system ownership over managing a narrow slice. Whether designing a Medallion data lake architecture with automated quality gates, building multi-stage ML retrieval and ranking systems, prototyping graph neural network (GNN) matching models, or authoring 83 Architecture Decision Records to justify system boundaries, I prefer to go deep on one platform than skim across five.

---

## Toolbox

* **Languages & Core:** Python (Advanced), TypeScript, Java, Kotlin, Swift, SQL

* **AI & ML:** PyTorch, Graph Neural Networks (GNNs / PyTorch Geometric), Scikit-learn, Transformers, CLIP, SBERT, Knowledge Distillation

* **NLP, CV & Perception:** LangChain, LangGraph, RAG Systems, Facial Expression & Emotion Classification, Gaze Tracking, Speech & Prosody Analysis, Synthetic Content Detection, Object Detection, U-Net Segmentation

* **Retrieval & Data Engineering:** Hybrid Search (BM25 + Dense Vectors + RRF), Vector Databases (Qdrant, Elasticsearch), Medallion Lakehouse Architecture, Data Quality Validation, Apache Airflow, Polars, Pandas, PostgreSQL, Object Storage (S3/MinIO)

* **On-device & Mobile:** ONNX Runtime Mobile, 8-bit weight quantisation, React Native / Expo, SQLite

* **MLOps & Cloud:** FastAPI, Docker, Kubernetes, Databricks, MLflow, Datadog, Terraform, GitHub Actions, GitFlow

---

## Roles I've held

* **AI Systems Engineer Intern @ DevelopOn** *(Jun 2026 – Present)* — Sole engineer on the ML platform for Candit. Authored 83 ADRs covering retrieval, ranking, MLOps, privacy and the EU AI Act; implemented hybrid candidate–job retrieval; designed and prototyped a GraphSAGE two-tower matcher; built a local, no-LLM résumé parser that now reads Arabic scans; and fixed an agent-routing failure in a live RAG chatbot. Much of the code, and nearly all of it since December 2026, was written with Claude Code under my direction.

* **Software Engineer Intern @ Sada Intelligent Solutions** *(Jul 2025 – Sep 2025)* — Developed a spec-driven Android finance app (Kotlin + Firebase) using LLM-assisted development against a Penpot UI/UX design.

* **Data Engineer / Python Developer Intern @ ProGineer (for PDF Solutions, CA)** *(Dec 2024 – Feb 2025)* — Built high-performance Polars/Pandas data processing pipelines and Airflow ETL plugins simulating wafer and die-cutting manufacturing processes.

* **3D Printing Service Provider** *(Oct 2020 – Present)* — Operating a local print-on-demand service using OctoPrint, Cura, and Fusion 360.

---

## Projects I'm proud of

| Project | TL;DR |
| --- | --- |
| **Candit ML platform** *(DevelopOn, private)* | Candidate–job matching: hybrid retrieval (BM25 + dense vectors fused with RRF), a GraphSAGE two-tower matcher, explainable scoring, and Learning-to-Rank and Cross-Encoder stages waiting behind promotion gates. |
| **[WardrobeGenie Mobile](https://github.com/ridamansour/WardrobeGenie-Mobile)** | Wardrobe app with four quantised models on the phone: a YOLOS garment detector, CLIP image and text towers, and a stylist transformer that learns your taste. Expo / React Native, ONNX Runtime, SQLite, English and Arabic. |
| **[WardrobeGenie API](https://github.com/ridamansour/WardrobeGenie-API)** | Context-aware fashion recommendation engine: garment detection, a distilled visual encoder, Qdrant vector retrieval and a Set-Transformer outfit ranker. |
| **[Radar-Based Human Detection](https://github.com/ridamansour/Radar)** *(IOAI 2025)* | U-Net semantic segmentation on multi-dimensional radar heatmaps to detect human presence through signal clutter (0.957 private leaderboard score). |
| **[Chameleon AI Word Guesser](https://github.com/ridamansour/Chameleon)** *(IOAI 2025)* | Offline SBERT ensemble system decoding secret words from icon sequences using category-aware boosting (89%+ leaderboard score). |
| **[Recipe Recommender System](https://github.com/ridamansour/Recipe-Recommender)** | TF-IDF + Flask search engine over 2M+ recipes. |
| **[Dog Breed Vision](https://github.com/ridamansour/Dog-Breed-Vision)** | CNN transfer-learning classifier across 120 dog breeds. |

---

## Outside the terminal

I got into hiking and photography around the same time I started programming, and more recently picked up horse riding—they all draw from the same impulse to notice detail. I also self-host an OpenMediaVault server with Tailscale VPN and Docker containers. When away from code, I'm usually reading, cooking, or watching recorded Stanford lectures (CS183B, CS193P).

---

## Stats

<a href="https://git.io/streak-stats"><img src="./profile/streak.svg" alt="GitHub Streak" /></a>
![Top Languages](./profile/top-langs.svg)

<p align="left">
  <img src="https://komarev.com/ghpvc/?username=ridamansour&label=Profile%20Views&color=blue&style=flat" alt="Profile Views"/>
</p>

---

📫 Reach me: [ridamansour111@gmail.com](mailto:ridamansour111@gmail.com) · [LinkedIn](https://www.linkedin.com/in/rida-mansour-849778250/)
