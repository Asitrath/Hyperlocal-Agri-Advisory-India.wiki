### 3.1 The RAG Stack

* **Orchestration:** LangChain.

* **Vector Store:** ChromaDB (Selected for its ability to handle local persistent storage without a cloud subscription).

* **Embeddings:** all-MiniLM-L6-v2. We chose this because it is lightweight (80MB) and optimized for semantic similarity, which is crucial for matching a farmer's query (e.g., "crops for no rain") to a technical document ("Drought-hardy cultivars").

### 3.2 Metadata Enrichment Logic

To solve the "Loss of Context" problem in RAG, we implemented two specific features:

  1. **The Context Prefix:** Every text chunk is modified before embedding:

        [State: Bihar | District: Araria] ...text from page 45...
        This ensures that if a user asks about "Araria," the vector store finds chunks from that district even if the word "Araria" isn't in that specific sentence.

  2. **Recursive Chunking:** We use a CHUNK_SIZE of 1500 with a 300-character overlap.

        Rationale: Agricultural plans use large tables to compare "Normal Crop" vs "Change in Crop." A standard 500-token chunk would split these tables, making the advice nonsensical.