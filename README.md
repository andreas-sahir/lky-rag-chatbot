# "What Would Lee Kuan Yew Do?" - RAG Chatbot

An Agentic RAG (Retrieval-Augmented Generation) chatbot built using **Flowise AI**, **Pinecone**, and **OpenAI**. This system retrieves historical context from Lee Kuan Yew's memoirs and speeches to answer user queries with his distinct, pragmatic persona.

## System Architecture
1. **Data Ingestion:** LKY's memoirs ("The Singapore Story", "From Third World to First") and speeches are chunked (800 tokens) and embedded using `text-embedding-3-small`.
2. **Vector Store:** Embeddings are stored in Pinecone under the `lky-corpus` namespace.
3. **Retrieval & Inference:** User queries retrieve the top-4 most relevant chunks. The LLM (`gpt-4o-mini` at Temp 0.2) processes this context against a strict System Prompt enforcing LKY's unsentimental, analytical tone.

## Evaluation (Eval)
This system is designed to be evaluated against metrics for:
- **Faithfulness:** Ensuring answers are grounded strictly in the retrieved corpus to prevent hallucination.
- **Answer Relevancy:** Ensuring direct and concise answers.
- **Persona Adherence:** Enforcing LKY's rhetorical cadence.

## How to Run Locally
1. Run `docker compose up -d` in this directory to start Flowise.
2. Open `http://localhost:3000` in your browser.
3. Click "Add New" and import the `lky_flowise_chatflow.json` file.
4. Add your OpenAI and Pinecone API keys into the respective nodes.
