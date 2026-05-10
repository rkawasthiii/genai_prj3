# Gen AI Assignment — NotebookLM RAG

Upload a PDF or text file, ask questions, get answers grounded in the document.

## Example

![App screenshot](docs/example.png)

## Stack

| Layer       | Choice                                |
| ----------- | ------------------------------------- |
| Framework   | Next.js 14 + TypeScript               |
| LLM         | Google Gemini `gemini-2.5-flash`      |
| Embeddings  | Google `gemini-embedding-001`         |
| Vector DB   | Qdrant Cloud                          |
| Hosting     | Vercel                                |

## Pipeline

`Upload → Chunk → Embed → Store (Qdrant) → Retrieve top-k → Answer with Gemini`

The system prompt instructs the LLM to answer **only** from retrieved context. If the answer isn't in the document, it says so.

## Chunking strategy

`RecursiveCharacterTextSplitter` — `chunkSize: 1000`, `chunkOverlap: 200`. Splits on paragraphs first, then sentences, then words. The overlap stops sentences from being cut at chunk boundaries. Configurable in [lib/rag.ts](lib/rag.ts).

## Run locally

```bash
npm install
cp .env.example .env.local   # then fill in the 3 keys
npm run dev
```

Keys you need:
- **`GOOGLE_API_KEY`** → [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
- **`QDRANT_URL`** + **`QDRANT_API_KEY`** → [cloud.qdrant.io](https://cloud.qdrant.io) (free tier)

Open <http://localhost:3000>.

## Deploy

Push to GitHub → import repo on [Vercel](https://vercel.com/new) → set the 3 env vars → deploy.
# gen-ai-assignment-
# gen-ai-assignment-
