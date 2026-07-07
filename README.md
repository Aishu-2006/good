# good
RAG stands for Retrieval-Augmented Generation.

It's a technique that combines:

Retrieval → Search a knowledge source (documents, database, vector store, wiki, PDFs, etc.)
Augmentation → Inject the retrieved information into the prompt
Generation → Let the LLM answer using that retrieved context
Simple Architecture
User Question
      |
      v
Embedding Model
      |
      v
Vector Database
      |
Retrieve Relevant Chunks
      |
      v
LLM + Retrieved Context
      |
      v
Answer
Example

Suppose your company has 10,000 internal documents.

User asks:

"What's our vacation policy for contractors?"

Without RAG:

The model probably doesn't know.
It may hallucinate.

With RAG:

Search internal HR documents.
Retrieve the vacation policy section.
Feed it to the model.
Generate an answer grounded in the document.
Why RAG Became Popular

Before RAG, companies tried:

Fine-tuning models
Retraining models
Massive prompt engineering

RAG is usually:

✅ Cheaper
✅ Easier to update
✅ More accurate on proprietary data
✅ Doesn't require retraining

Typical RAG Stack
Embeddings:
OpenAI Embeddings
Voyage AI
Cohere
Vector Databases:
Pinecone
Weaviate
Qdrant
Milvus
Frameworks:
LangChain
LlamaIndex
Common Problems

Basic RAG often fails because of:

Bad chunking
Poor embeddings
Retrieving irrelevant documents
Context window limits
Missing metadata filters
Lost-in-the-middle effects

That's why people now build:

Agentic RAG
Hybrid search (keyword + vector)
Graph RAG
Multi-hop retrieval
Reranking pipelines
RAG vs Fine-Tuning
RAG	Fine-Tuning
Adds knowledge	Changes behavior
Easy updates	Requires retraining
Good for documents	Good for style/tasks
Can cite sources	Hard to trace knowledge
Lower cost	Higher cost

A useful rule:

If you need the model to know new facts, use RAG. If you need the model to behave differently, use fine-tuning.

Many production AI systems today actually use both:

Fine-tuning for behavior, format, tone, or workflows.
RAG for up-to-date or proprietary knowledge.
