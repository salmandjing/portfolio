# RAG, Part 3: Embeddings and Vector Stores

*Part 3 of a series on RAG system design. [Part 1](/blog/rag-part-1-discovery) covered discovery and [Part 2](/blog/rag-part-2-ingestion-to-chunking) covered ingestion through chunking.*

This is the last piece of the offline pipeline: turning chunks into vectors and storing them so they can be searched. It's the layer behind complaints like these:

| What you hear | Where to look |
|---|---|
| "Long documents work worse than short ones." | Chunks exceed the embedding model's context window and get silently truncated |
| "The bill exploded when we scaled to millions of documents." | Managed versus self-hosted |
| "It's bad on our legal, medical or code content." | Domain fit |
| "We updated the doc and it still gives the old answer." | Document-level atomicity, orphaned chunks |
| "Search got slow." | The index algorithm, and the brute-force ceiling |

## What an embedding is

An embedding model compresses semantic meaning into a vector.

Your documents were ingested and broken into chunks. The next step is to convert each chunk into something a machine can compare, and that something is a vector. The conversion is done by a neural network called an embedding model.

You don't need the math. Here's an easier way to think about it. Each vector encodes meaning by pointing in a certain direction in space, and the numbers in the vector are the coordinates for that direction. When text is stored this way, a computer can find similar text by looking for other vectors that point in a similar direction.

There are a lot of embedding models on the market: OpenAI's text-embedding-3-large, Cohere's embed-v4 and Amazon Nova Multimodal Embeddings are a few. Here's what to think about when you choose.

### Where the model lives

**A cloud API.** For most people and most use cases, this is the way. You get best-in-class models with little to no operational overhead. The drawbacks are that per-token pricing can get expensive at scale, and your data has to leave your network.

**Self-hosted.** You can also run the model yourself, whether it's an open-weight model you download or a commercial one you license. There are three reasons to do it:

- Data residency or security requirements. Embedding happens on your own infrastructure.
- Latency. The model lives closer to the rest of your system, though that depends on the quality of your setup.
- Cost at scale. If you're embedding something like 10 million documents, self-hosting can be cheaper, especially if your organization has already made the capex investment.

The downside is that you're probably not getting a best-in-class model, and you take on the operational burden.

### How big the model is

You'll hear the term **dimensions**. An embedding's dimension roughly translates to how expressive the stored data is. More dimensions give the model room to capture more nuance, and they cost more storage and memory. Bigger isn't always better: a well-trained 1,024-dimension model will outperform a poorly trained 3,072-dimension one. Fewer dimensions have their own benefit, which is faster search.

The other term is the **context window**. Part 2 walked through why different chunk sizes fit different use cases. Your embedding model has to support the sizes you chose. If a chunk exceeds the model's context window, the text gets silently truncated. No error, just worse retrieval. The options:

- Chunk to fit.
- Use an embedding model with a longer context window.
- Late chunking: embed the full document, then pool per chunk.

### Telling it what's a query and what's a document

When you search, you compare two pieces of text: the query and the document you indexed. Users ask short questions and expect them to match long explanations. Some embedding models handle that by having you label which kind of text you're embedding. Cohere takes an input type of `search_query` or `search_document`, and E5 uses prefixes for the same purpose.

The catch is that the model is just taking text and producing a vector. The API doesn't know or care that you plan to compare the two later, or whether a request is happening at index time or query time. If you use the wrong label, or skip it where it's optional, you don't get an error. Retrieval quality just drops.

### Domain fit

General-purpose models trained on web text can struggle with:

- Legal
- Medical
- Code
- Science
- Your company's own vocabulary

Either pick a domain-specific model or fine-tune one. Test domain fit by building 100 query-document pairs from your own data.

### Language

Obvious, but pick a multilingual model that supports the languages your users speak.

## Vector stores

The name undersells how important it is. A vector store holds the vectors your embedding model created, but its main job is to search them. So the considerations are speed, scale and cost.

### Speed

Brute force means comparing the query to every vector. It only works well on small datasets, under roughly 100K vectors, or when you really need perfect recall. Past that, vector stores use smarter index algorithms:

- **HNSW (Hierarchical Navigable Small World).** The most popular algorithm and the default choice for most use cases. It layers the vectors, and a search starts in the sparse top layer and works down to the dense one.
- **IVF (Inverted File Index).** Clusters the vectors and only searches the relevant clusters. Very fast at large scale.

```text
Layer 2 (sparse):   A ─────────────────── B
                    │                     │
Layer 1 (medium):   A ──── C ──── D ───── B
                    │      │      │       │
Layer 0 (dense):    A - E - C - F - D - G - B - H
                                  ▲
                           query lands here
```

### Scale and cost

These go hand in hand, and the questions are the same ones from the embedding model:

- Do you want to pay a bit more for low operational overhead on a best-in-class managed service?
- Do you need to prioritize data residency or latency?
- Are you operating at a scale where self-hosting is cheaper?

## Keeping the store fresh

A vector store isn't a set-and-forget operation. It's a living store of your documents, so you have to keep investing in it.

Here's the fundamental problem. One document becomes many chunks in the store. So when a document is updated or deleted, you need to:

1. Remove all of its old chunks.
2. Insert the new ones.

This is called document-level atomicity. Miss it and orphaned chunks keep answering with the old content.

This is where metadata earns its keep again. Metadata ties every chunk to a specific document through an ID, which is what makes the cleanup possible.

### Where the metadata lives

**Option 1: in the vector store.** Simple, but vector stores have metadata size limits, so it's less flexible.

```json
{
  "id": "doc_123_0",
  "vector": [0.12, -0.34, ...],
  "metadata": {
    "doc_id": "doc_123",
    "text": "To reset your password...",
    "source": "vpn-guide.pdf",
    "page": 12,
    "department": "IT"
  }
}
```

**Option 2: in a separate database.** Richer queries and no size limits, but it's two systems to maintain and keep consistent, and an extra lookup at query time.

```text
Vector store:
{ "id": "doc_123_0", "vector": [0.12, -0.34, ...] }

Postgres or another database:
{
  "chunk_id": "doc_123_0",
  "doc_id": "doc_123",
  "text": "To reset your password...",
  "source": "vpn-guide.pdf",
  "page": 12,
  "department": "IT",
  "created_at": "2024-01-15",
  "word_count": 487
}
```

## That's the offline pipeline

Data sources, ingestion, document processing, chunking, embedding and storage. Everything up to this point happens before a user types anything. Next in the series is the online pipeline, which is the part your users actually touch.
