# RAG, Part 2: The Offline Pipeline, from Ingestion to Chunking

*Part 2 of a series on RAG system design. [Part 1](/blog/rag-part-1-discovery) covered what RAG solves and the discovery questions.*

The offline pipeline is everything that happens before a user asks a question. It's also where most RAG systems silently fail. Bad chunking or missing metadata here shows up later as bad retrieval, and by then it looks like a model problem.

These are the complaints this part of the pipeline explains:

| What you hear | Where to look |
|---|---|
| "The document exists but the bot can't find it, or gives half the answer." | Chunk size or chunk boundaries |
| "It's answering from last quarter's version." | Freshness and incremental sync |
| "Someone in Engineering saw an HR doc." | Permissions never captured as metadata at ingestion |
| "The answer has header and footer garbage in it, or a mangled table." | Document processing |
| "It found the right paragraph but doesn't know which report it came from." | Contextual retrieval or parent-child chunking |

I'm going to stay out of implementation detail. There are lots of ways to solve each of these. The goal is to surface the problems so you're thinking about them while you architect.

## Data sources

First question: where does your data live? S3, Confluence, SharePoint, databases, file shares, wikis, ticketing systems. Most organizations have it scattered across several of these, so plan for connectors.

Not all connectors are created equal. Check that yours supports all your document types and that its incremental sync makes sense for your use case. This is also a good place to save money and improve quality by scoping what you crawl. For example, the SharePoint connector for Amazon Bedrock Knowledge Bases lets you set an exclusion pattern, so any file with "private" in the name gets skipped, and an inclusion pattern to bring in only certain content types.

Then freshness. How often does the source change? Confluence pages get edited daily. Contracts never change. That determines your ingestion strategy.

None of this matters if your data quality is bad. Is the source clean, or is it full of duplicates, drafts and outdated versions? If you index garbage, you retrieve garbage. If a real cleanup is too expensive or just not realistic, at least dedupe and filter before ingestion. The ROI is worth it.

Next, the shape of the data:

- **Structured:** databases, CSVs, JSON. A schema exists.
- **Unstructured:** PDFs, docs, emails, tickets. No schema.
- **Semi-structured:** HTML, markdown. Some structure, inconsistent.

Each needs different processing downstream. Plenty of products support all three, but if you don't need all three, this might be a place to save money.

Last, the permission model. Who can see which documents? HR docs, engineering runbooks and company-wide policies shouldn't all be visible to everyone. If you don't model permissions before you start building, you'll probably leak data later. You capture permissions at ingestion and enforce them at query time with metadata filters.

## Metadata, briefly

Metadata is tags on your data that let you include or exclude it at query time. Common fields:

- `page_number`, for citations
- `doc_id`, for updates and deletes
- `department` or `role`, for access control

Think ahead about what you'll need to filter by. If you don't store it at index time, you can't filter on it later.

## Ingestion

This part is conceptually easier, even if it's harder in practice. Two decisions.

**How does data get into the pipeline?** A scheduled crawl is simple batch processing. Event-driven ingestion reacts to changes: an S3 event trigger, or change data capture on a database.

**Do you need incremental updates?** If yes, you need state tracking: a metadata store that knows what's indexed, when, and what changed. Without it you're re-indexing everything every time. Most connectors handle state tracking for you if you configure them right.

## Document processing

You can't chunk raw documents. They're dirty. You have to turn each document type into text and then clean that text, removing headers, footers and ads, before you chunk. Otherwise it's garbage in, garbage out.

- Scanned PDFs and images with text need OCR.
- DOCX, HTML and Markdown each need their own parsing.
- Tables are hard. The options are to extract them as markdown, extract them as structured data, or flatten them to text.

Don't build this yourself. Buy something, but test it.

## Chunking

People know chunking at a high level, but it's the most leveraged part of the offline pipeline.

A chunk is a segment of text taken from a larger document. We break documents up so each piece can be stored as a vector by an embedding model. Raw documents like PDFs, manuals and books are too large for embedding models to process accurately, and every embedding model has a limit on how much text it can turn into a single vector. Chunking also prevents dilution of meaning: the system can retrieve the exact paragraph instead of a vague summary of a whole file.

Modern embedding models typically accept around 8K tokens, and some commercial ones go to 32K. Even with the bigger windows, smart chunking gives you better retrieval precision.

The failure modes run in both directions. Chunk too big and you bury the answer in noise. Chunk too small and you split answers mid-concept, and retrieval fails silently.

### The simple strategies

**Fixed size.** Cut the document into equal-size chunks. It's predictable but dumb. It usually splits mid-sentence or mid-idea. Useful for demos and prototypes, usually a bad idea in production.

**Recursive.** Try to split at natural boundaries: paragraphs first, then sentences. Better than fixed, still arbitrary. It works for consistent, structurally simple data, especially if you set up good overlap.

**Overlap.** Not a strategy on its own, but you'll hear about it constantly. Information often spans a chunk boundary. The answer to a query might sit across chunks 12 and 13, and if you only retrieve one of them you get half the answer. The fix is to overlap neighboring chunks by 10 to 20%. The tradeoff is more storage and more to retrieve.

### What you'll see in production

**Document structure aware.** Long name, simple idea. Parse the document's structure (sections, headings) and chunk along it. It works well for structured documents like contracts and documentation. It can produce uneven chunks.

**Semantic.** Measure the similarity between adjacent sentences and split where the topic shifts. It's meaning-aware, so it's smarter, but it's more expensive and the chunk sizes vary.

**Contextual retrieval.** This one came from Anthropic. The problem it solves: a chunk loses its context once it's pulled out of the document. So you chunk the document, then send each chunk to an LLM along with the full document and get back a short preamble like "This chunk is from the Q4 2021 earnings report." The preamble is prepended to the chunk before embedding, so the vector carries that context and the model generating the answer sees it too. Chunks become self-contained. The cost is an extra LLM call per chunk at index time, which is worth it for high-value, stable document sets. Prompt caching is your friend here, so you don't re-pay for the full document on every call.

**Parent-child (hierarchical).** A different answer to the same problem. Contextual retrieval adds context before indexing. Parent-child adds it during retrieval. You chunk the same document at two levels:

- Children, around 200 tokens. These are the only ones you embed.
- Parents, around 2K tokens. These are stored as plain text with an ID.

At query time you retrieve the top-matching children, read the parent ID from their metadata, and pass the parents to the LLM. You get small chunks for precise retrieval and large ones for context. It costs more storage and the retrieval logic is more complex. Use it when you need both precision and context.

### Sizing

Small chunks give you more retrieval precision, less context, and a lower token cost per chunk. Big chunks give you the opposite. Small is best for factoid Q&A, big for narrative documents.

| Use case | Starting point |
|---|---|
| Factoid Q&A | 128 to 256 tokens |
| Explanations | 512 to 1,024 tokens |
| Summaries | 1,000 to 2,000 tokens |
| Code | No fixed number. Use structure-aware chunking |
| Legal and contracts | Structure-aware plus parent-child |
| Chat with mixed queries | Parent-child |

And a quick way to pick a strategy:

```text
Do your docs have clear structure (sections, articles, headers)?
  Yes → structure-aware chunking
  No  → semantic or recursive

Do you need both precise retrieval AND complete context for the LLM?
  Yes → add parent-child
  No  → pick one
```

## Don't memorize this

There are plenty of other chunking techniques. These are the popular ones, and none of them are worth memorizing. Seeing a few builds intuition for how your information actually gets stored and which levers you can pull to get the most out of your data.

That covers data source, ingestion, processing and chunking. [Part 3](/blog/rag-part-3-embeddings-and-vector-stores) covers how chunks become searchable: embeddings and vector stores.
