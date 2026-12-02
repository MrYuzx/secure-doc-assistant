# Secure Doc Assistant

**A private AI assistant that answers questions about your company's documents — without leaking them.**
[Leer en español](README.es.md)

> 🚧 **Status: in development.** This README describes the target design. Features are checked off in the
> [roadmap](docs/ROADMAP.md) as they are built and tested.

## The problem

Small and medium businesses have their knowledge buried in PDFs: manuals, contracts, policies, procedures.
Employees waste hours searching them, and generic chatbots are risky: they can be tricked into revealing
documents a user shouldn't see, or into following instructions hidden inside a document (*prompt injection*).

## The solution

A document assistant that runs **locally** (no data sent to third parties) and is **secure by design**:

| Capability | What it means for the client |
| --- | --- |
| Answers with citations | Every answer points to the document and page it came from |
| Agents for simple tasks | Summarize a contract, compare two versions, extract dates and amounts |
| Per-user access control | Each user only retrieves documents they are allowed to see |
| Prompt-injection defense | Instructions hidden in documents or questions are detected and neutralized |
| Sensitive-data redaction | Personal data (IDs, phone numbers, emails) is masked in answers |
| Audit log | Every question, retrieved document and answer is recorded |

## Architecture

```mermaid
flowchart LR
    U[User] --> API[API + access control]
    API --> G1[Input guard<br/>injection detection]
    G1 --> R[Retriever<br/>filtered by user permissions]
    R --> VS[(Vector store)]
    R --> LLM[Local LLM]
    LLM --> G2[Output guard<br/>citations + data redaction]
    G2 --> U
    API --> LOG[(Audit log)]
    DOCS[PDF documents] --> ING[Ingestion<br/>parse, chunk, tag owner] --> VS
```

## Tech stack (100% free and open source)

| Layer | Tool |
| --- | --- |
| Language | Python 3.11+ |
| Local LLM | [Ollama](https://ollama.com) with an open 7–8B model (quantized, fits in 8 GB of GPU memory) |
| Embeddings | Multilingual sentence-embedding model from Hugging Face (Spanish + English) |
| Vector store | ChromaDB (local) |
| API | FastAPI |
| User interface | Gradio |
| Tests | pytest |
| Packaging | Docker |

## Security

The threat model and the defenses are documented in [SECURITY.md](SECURITY.md).
Security claims are backed by an **attack test suite** (prompt-injection and data-exfiltration attempts)
whose results are published in this repository.

## Project structure

```
secure-doc-assistant/
├── src/secure_doc_assistant/   # application code
├── tests/                      # unit tests + attack test suite
├── data/sample_docs/           # public sample documents only (never client data)
├── docs/                       # roadmap and design notes
├── SECURITY.md                 # threat model and defenses
└── LICENSE
```

## Getting started

Setup instructions will be added with the first working version (milestone 1 in the [roadmap](docs/ROADMAP.md)).

## Author

**Juan David Caballero Quevedo** — AI Engineer · Data Engineering · Secure AI

## License

[MIT](LICENSE)
