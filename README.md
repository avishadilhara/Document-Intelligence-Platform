# Document Intelligence Platform

> Project 05 (hero project). Status: **planned**, not yet built.

## Purpose

Organisations hold useful information in scans, PDFs and photos that software cannot query. This platform turns those documents into structured data and cited answers, and measures how often it gets them right.

It is a general-purpose system, not tied to one language or document type.

It brings the earlier projects in this series into one product:

| Capability | Builds on |
|---|---|
| Structured field extraction | Project 01: DocExtract API |
| Retrieval with citations and evaluation | Project 02: RAG with eval harness |
| Automated intake into a database | Project 03: n8n automation |
| Tool-using agent over an MCP server | Project 04: agent |

## What a user can do

1. Upload a document (PDF or image).
2. Get its text and structured fields back as validated JSON.
3. Ask questions and get answers that cite the source page.
4. Ask the agent for tasks that need several steps, such as "total the invoices from one supplier".

## Architecture

```
Upload -> OCR -> Extraction -> PostgreSQL + pgvector
                                      |
                 User question -> Agent (MCP tools) -> Cited answer

Every step is traced in Langfuse. GitHub Actions runs evals on each change.
```

## Proposed stack

| Layer | Choice |
|---|---|
| API | FastAPI, Pydantic |
| OCR | Hosted vision model (free tier), to avoid running OCR on a small server |
| LLM | Groq, with OpenRouter as fallback |
| Storage and search | PostgreSQL with pgvector, hybrid search, reranking |
| Agent tools | MCP server |
| Tracing | Langfuse (free tier) |
| CI | GitHub Actions |
| Frontend | A page in the AviDev Labs hub |

## Quality gate

A pull request cannot merge if any score drops below its threshold.

| Metric | What it checks |
|---|---|
| Character error rate | OCR accuracy |
| Field-level F1 | Extraction accuracy |
| Recall@k | The right passage is retrieved |
| Faithfulness | Answers are supported by the cited text |
| Task success rate | The agent completes multi-step tasks |

Thresholds are set from the first baseline run, not guessed in advance.

## Scope

**First version:** English printed documents, one document type (invoices), single user.

**Later:** more document types and languages.

**Out of scope:** handwriting, model fine-tuning, multi-tenant accounts.

## Demo limits

The public demo runs entirely on free tiers, so attempts are limited and the limits are shown in the interface. Reviewers can request test credentials. Do not upload real or sensitive documents.

## Milestones (4 weeks)

- [ ] Week 1: upload, OCR, extraction, labelled eval set
- [ ] Week 2: indexing, retrieval, cited answers
- [ ] Week 3: agent, MCP tools, tracing
- [ ] Week 4: eval gate in CI, deployment, demo page
