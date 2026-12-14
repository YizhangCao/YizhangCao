## Hi, I'm Yizhang Cao

I'm finishing my M.S. in Computer Science at Northeastern University (Dec. 2026) and applying to Ph.D. programs for Fall 2027. My research is on trustworthy reasoning in large language models. Right now I work on chain-of-thought monitoring: whether the start of a model's written reasoning tells us where its answer is going, and how to evaluate the monitors that rely on it.

**Homepage:** [yizhangcao.github.io](https://yizhangcao.github.io) · **CV:** [PDF](https://yizhangcao.github.io/cv.pdf)

### Research

**When Is a Resampling Ceiling a Ceiling? Bounds and Alarm Timing for Chain-of-Thought Prefix Monitors**<br>
Yizhang Cao\*, Yian Zhou\*, Rasika Bhalerao. Preprint, Dec. 2026. \*Equal contribution.<br>
arXiv link and code coming soon.

### Projects

| Project | What it is | Built with |
| --- | --- | --- |
| [USPTO Patent RAG](https://github.com/yogiyu1/uspto-patent-rag) | Course project, team of three. A retrieval-augmented system that finds prior-art patents for a new application and drafts a novelty analysis. I built the evaluation side: IR metrics (P@K, R@K, MRR, MAP) with unit tests, the ground-truth schema, retrieval and BERTScore evaluation with error analysis, and hybrid BM25 + embedding search fused by Reciprocal Rank Fusion. | Python, PostgreSQL + pgvector, OpenAI embeddings, FastAPI |
| [GoalPilot](https://github.com/YizhangCao/goalpilot) | Course project. A planning app: a deterministic planner proposes time blocks around your calendar, and nothing is saved until you approve it in a review queue. CI runs unit, integration and Playwright end-to-end tests. [Live demo](https://goalpilot-chi.vercel.app) | Next.js, TypeScript, Prisma, PostgreSQL, Auth.js, Vercel |
| [JabRef](https://github.com/JabRef/jabref/pull/14135) | Open-source contribution to the JabRef reference manager: parameterized the tests in `AuthorTest` and `AuthorListTest` (merged). | Java, JUnit |

### Industry

- **VisionX**, Data Science Engineer (2024–2025): deployed the AlphaFin financial LLM framework (ChatGLM2-6B with LoRA and retrieval) on A100 servers, reproduced its reported backtest return, and fine-tuned it on a new three-year dataset.
- **AC Future & Technology**, AI Engineer (2024–2025): built Flask and MongoDB services for AIPAY, a payment system with real-time facial recognition, shown at CES 2025.

### Tools

Python, PyTorch, scikit-learn · TypeScript, Java, C++, SQL · Docker, AWS, FastAPI, Flask, React, MongoDB, PostgreSQL
