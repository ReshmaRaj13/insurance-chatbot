

This project follows a **Retrieval-Augmented Generation (RAG)** workflow to answer user questions based only on the content of the provided PDF documents.

---

### 1. Document Ingestion

The input PDF files are first loaded and converted into structured text documents.  
Each page of a PDF is treated as a separate document so that the content can be processed and indexed efficiently.

---

### 2. Text Chunking

The extracted text is split into smaller overlapping chunks.

This step is important because:
- large documents cannot be directly embedded or retrieved efficiently,
- smaller chunks improve the precision of similarity search,
- overlapping ensures that important context is not lost at chunk boundaries.

---

### 3. Vector Embedding

Each text chunk is converted into a dense numerical vector using a sentence-level embedding model.

These embeddings capture the semantic meaning of the text and allow the system to perform similarity search between user questions and document content.

---

### 4. Vector Store Indexing

All embeddings are stored in a vector database.

The vector store acts as an indexed knowledge base that supports fast similarity search and enables retrieval of the most relevant chunks for a given query.

---

### 5. History-Aware Query Reformulation

When the user asks a follow-up question, the system uses the previous conversation history to rewrite the question into a standalone and complete query.

This ensures that:
- references such as “this”, “that”, or “it” are resolved,
- the retriever receives a clear and self-contained query,
- multi-turn conversations remain consistent and accurate.

---

### 6. Context Retrieval

The reformulated query is used to search the vector store.

The system retrieves the top relevant document chunks whose embeddings are most similar to the query embedding.

These chunks serve as the external knowledge context for the language model.

---

### 7. Answer Generation with Grounded Context

The retrieved chunks and the user question are provided to the language model.

The model is instructed to:
- generate answers only using the retrieved document context,
- keep the response concise,
- return *“I don’t know”* if the required information is not found in the context.

This prevents hallucinations and ensures document-grounded responses.

---

### 8. Conversational Memory Handling

The system maintains session-level chat history.

This allows the chatbot to:
- support multi-turn conversations,
- understand follow-up questions,
- preserve conversational flow while still grounding answers in the documents.

---

### 9. Final Response to the User

The generated answer is returned to the user, completing one full cycle of the RAG workflow for the given query.
