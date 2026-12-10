# RAG for People Who Buy It, or Get Blamed for It

*Part 1 of a series on RAG system design.*

Most of the customers I talk to, even the technical ones, don't have the vocabulary to talk about an AI system when it breaks down or gets too expensive. They say "our AI is dumb" or "our AI costs too much," and the conversation stalls, because neither of those is something you can act on.

This series is meant to fix that. Most people don't build their own RAG from scratch. They buy it, configure it, or inherit it, and then they get blamed when it gives a bad answer. My goal is to give you the language to have a productive architectural conversation by showing how the pieces connect.

## Why RAG design is worth understanding

**It's where most enterprises are.** RAG isn't new and it isn't the exciting part of AI. But it teaches you how a model actually interacts with your data, and it gives you better sentences. "Our AI is dumb" isn't actionable. "Retrieval is failing because the chunking strategy doesn't fit our document structure" is. So is knowing there's a scale where running embeddings on your own hardware gets cheaper than paying for them in the cloud.

**Cost.** The main cost lever most customers pull is model choice and the effort setting on that model. Usually that's because they don't understand what's happening underneath, or because they picked a vendor product that doesn't let them change much else. At scale, managed RAG is expensive. The gap between a naive system and an optimized one isn't 20%. It can be 10x, and that matters when you're the one paying the bill.

**Sometimes RAG isn't the answer.** Fine-tuning, a longer context window, or an agent can be the better approach. You can't make that call without understanding what RAG is actually doing.

## The two problems RAG solves

- **Statelessness.** A model doesn't know anything outside its training data until you add context. In RAG, that context is your private data: docs, contracts, manuals.
- **Groundedness.** Models hallucinate. Making them answer from sources, and cite them, helps.

## The map

A RAG system has two halves. The offline half runs before anyone asks a question. The online half runs every time someone does.

```text
OFFLINE (indexing)
data sources → ingestion → document processing → chunking → embedding → vector store

ONLINE (query time)
front end → query processing → retrieval and reranking → context assembly → prompt → generation
```

Observability sits across all of it.

## Start with discovery

There's a lot of nuance in every one of those boxes, so start with discovery. These are the questions that give you enough to architect a good system. If some of them are confusing, that's fine for now. The rest of the series walks through them.

### Business questions

| Question | What you're asking |
|---|---|
| Modality | PDFs, images, tables, code, plain text? Every other decision depends on this. |
| User base | Internal employees or customers? |
| Access pattern | Who can see what? |
| Scale | 500 users or 10 million? |
| Guardrails | PII, HIPAA? |
| Quality bar | How good is good enough? |
| Latency tolerance | Real time or async? |

### Technical questions

| Question | What you're asking |
|---|---|
| Cloud or on-prem | What are the hardware constraints? |
| Data sources | Confluence, S3, SharePoint, databases? |
| Document volume | How much is there to index? |
| Ingest frequency | One document at a time, or batches? |
| Embedding model | Cloud API or self-hosted? |
| Vector store | Managed or self-hosted? |
| LLM | Cloud API or self-hosted? |
| Front end | Chat, API, or embedded in an existing app? |
| Eval strategy | How will you measure success? |

## What's next

[Part 2](/blog/rag-part-2-ingestion-to-chunking) covers the first stretch of the offline pipeline: data sources, ingestion, document processing and chunking. [Part 3](/blog/rag-part-3-embeddings-and-vector-stores) finishes it with embeddings and vector stores.
