[README.md](https://github.com/user-attachments/files/36266668/README.md)
# Docuchat-ai-system
AI-powered document Q&amp;A backend using Retrieval-Augmented Generation (RAG), built with Node.js, Express, PostgreSQL, pgvector, Prisma, and OpenAI.
# DocuChat AI System

AI-powered document Q&A backend using Retrieval-Augmented Generation (RAG), built with Node.js, Express, PostgreSQL, pgvector, Prisma, and OpenAI.

**Author:** Frank Gyebi  
**Status:** Scaffolded (schema + project foundation). Core implementation pending.

## Planned features

- Auth, document upload (PDF/text), processing status
- Text extraction + chunking
- Embeddings generation (OpenAI) + pgvector semantic search
- Question answering with source citations
- Conversation history, multiple collections
- Document deletion, token usage tracking, AI rate limiting

## Included now

- Prisma schema: users, collections, documents, document chunks, conversations/messages, refresh tokens
- Docker compose uses `pgvector/pgvector:pg16`
- `.env.example` with OpenAI/RAG settings
- Project structure for ingestion, embeddings, retrieval, chat modules

## Key implementation notes

- `DocumentChunk.embedding` is managed via raw SQL migration (`vector(1536)`) because Prisma does not natively type pgvector.
- RAG flow: extract -> chunk -> embed -> store -> retrieve (cosine similarity) -> generate answer with citations.
- The system must respond with “insufficient information in the provided documents” when retrieval confidence/context is inadequate.

## Next build phases

1. Auth + upload/storage
2. Extraction/chunking/background processing
3. Embeddings + pgvector retrieval
4. Chat endpoint with citations + conversation history
5. Token tracking/rate limiting/admin controls
6. Tests, Swagger, hardening
