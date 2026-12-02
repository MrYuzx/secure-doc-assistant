# Roadmap

Each milestone ends with working code, tests and an updated README. Nothing is marked done until it is tested.

## Milestone 0 — Repository setup
- [x] README (EN/ES), threat model, license, project structure
- [ ] Python environment (`pyproject.toml`), linting and first test
- [ ] Continuous integration on GitHub Actions (lint + tests)

## Milestone 1 — Basic RAG (no security yet)
- [ ] Ingest PDFs: extract text, split into chunks, keep document name and page
- [ ] Create embeddings and store them in ChromaDB
- [ ] Answer questions with a local LLM (Ollama), citing document and page
- [ ] Minimal Gradio interface
- [ ] Evaluation set: 20 questions with expected answers on public sample documents

## Milestone 2 — Access control and audit (T3, T7)
- [ ] Users and roles; each chunk tagged with its allowed roles
- [ ] Permission filter inside the retriever
- [ ] Audit log
- [ ] Tests with users of different roles

## Milestone 3 — Prompt-injection defense (T1, T2)
- [ ] Attack suite: direct and indirect injection examples (Spanish + English)
- [ ] Input guard and ingestion scanner
- [ ] Measure: % of attacks blocked and % of normal questions wrongly blocked
- [ ] Publish results in `docs/SECURITY_RESULTS.md`

## Milestone 4 — Data protection and grounding (T4, T5)
- [ ] Personal-data detection and masking in answers
- [ ] "I don't know" behavior when no source supports the answer

## Milestone 5 — Agents (T6)
- [ ] Read-only tools: summarize, compare versions, extract dates and amounts
- [ ] Tool allow-list and limits

## Milestone 6 — Product
- [ ] FastAPI service + Docker
- [ ] Demo video and screenshots in the README
- [ ] Short case study: problem, solution, results, cost to run
