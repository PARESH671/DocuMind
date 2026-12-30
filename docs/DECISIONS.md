# DocuMind: Architecture & Technology Decisions

Har bada decision yahan likha jaata hai: kya decide hua, kyun, aur kya alternatives the.
Ek baar decide hone ke baad poora project isi ke hisaab se chalega. Badalna ho toh naya entry likho, purana mat mitao.

Status: **Proposed** (roadmap me final hoga) / **Accepted** / **Superseded**

---

## ADR-000: Initial direction (Proposed)

Pichhli discussion me tay hua tha (roadmap me final justification aur official docs check ke saath confirm hoga):

| Area | Choice | Short reason |
|---|---|---|
| Language | Python | GenAI/RAG ecosystem ka main language |
| Backend | FastAPI | Simple, type hints based, auto API docs |
| Database | PostgreSQL + pgvector | Industry standard; ek hi DB me normal data + vectors |
| Dev DB hosting | Neon (free) | Shuru me install ka jhanjhat nahi |
| Cache / Queue | Redis | Caching, background jobs, rate limiting |
| LLM (dev) | Ollama (local) | Free, unlimited |
| LLM (deployed) | Gemini / Groq free tier | Free tiers, limits chhoti hain (verify karna) |
| Embeddings | sentence-transformers (local) | Free |
| Container | Docker + Docker Compose | Industry standard |
| CI/CD | GitHub Actions | Free on public repos |
| Deploy | Render (API) + Neon (DB) + Upstash or Redis container | Free tiers |
| Frontend | Swagger UI, baad me optional Streamlit | Focus backend pe |

Out of scope (pehle project ke liye): Kafka, Kubernetes, microservices, React, mobile app, LangChain (sirf ek baar try, optional).
