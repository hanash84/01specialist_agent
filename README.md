# AI Specialist Agent in n8n (Version 1 — Core RAG & Memory)

This workflow implements a domain-specific **Artificial Intelligence Specialist Agent** built with **n8n**, **Google Gemini**, and a **RAG (Retrieval-Augmented Generation)** pipeline.

## Architecture

The workflow separates **Knowledge Ingestion** from **Runtime Reasoning**, connected via a shared in-memory vector store (`vector_store_key`):

1. **Knowledge Ingestion Pipeline:**
   - `Manual Trigger` -> `Edit Fields` (domain text) -> `Default Data Loader` (chunking & overlap) -> `Embeddings Google` -> `Simple Vector Store` (`Insert Documents` mode).
2. **Runtime Agent Loop:**
   - `When chat message received` -> `AI Agent` connected to:
     - **LLM Brain:** `Google Gemini Chat Model`
     - **Short-Term Memory:** `Simple Memory` (windowed conversation history)
     - **Knowledge Tool:** `Simple Vector Store` (`Retrieve-as-Tool` mode with `Embeddings Google`)
     - **Loop Control:** `Max Iterations = 3` to prevent runaway tool-calling loops and excessive token usage.

## Setup & Usage

1. Import `[01-ai-specialist-agent.json]` into your n8n instance.
2. Add your **Google Gemini API** key in n8n **Credentials** and connect it to both `Google Gemini Chat Model` and `Embeddings Google`.
3. Verify that `Memory Key` is set to `vector_store_key` in both `Simple Vector Store` nodes.
4. **Initial Run:** Execute `When clicking 'Execute workflow'` once before chatting so the knowledge base is populated in memory. (If switching embedding models or replacing old data, toggle `Clear Store` on for one run, then turn it back off.)
5. Open the n8n Chat panel and ask domain-specific AI questions.

## Verification

- **RAG Retrieval:** Ask about custom facts stored in the knowledge base and confirm `Simple Vector Store1` executes in the `Logs` panel.
- **Conversation Memory:** Send multi-turn follow-up messages and verify context retention via `Simple Memory`.
