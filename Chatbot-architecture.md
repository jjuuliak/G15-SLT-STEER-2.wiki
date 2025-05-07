![architecture drawio](https://github.com/user-attachments/assets/8c5ad55e-098d-4321-971a-6bbe3a24636f)

## Vector Storage and Backend Design

We implement **Retrieval-Augmented Generation (RAG)** to provide accurate, contextually relevant answers to user queries. The system combines vector-based document retrieval with large language model (LLM) reasoning to ground and enhance the answers.

---

### Source Document Collection and Preprocessing

Source information is gathered from a curated list of websites, specified in a configuration file containing their URLs.  
We use **Readabilipy** and **BeautifulSoup** to clean and extract only the main article content from each webpage — removing navigation bars, footers, and other irrelevant elements.

The cleaned text is then split into **text chunks** based on a specified token length with intentional overlap between chunks. Overlapping ensures better retrieval accuracy by preventing abrupt cut-offs in context, and our chunking strategy aims to keep related paragraphs and sentences together to maintain continuity.

---

### Embedding and Vector Storage

Each text chunk is embedded into a vector representation using the **`multilingual-E5-small`** embedding model. This model was selected for its strong reported performance in both **Finnish** and **English** on the Hugging Face leaderboard. It is also lightweight and can be run in CPU-only mode.

Since the model produces **normalized embeddings**, we can efficiently perform **cosine similarity search** using **inner product similarity** in the vector store.

The generated embeddings are stored in a **Faiss vector database**, persisted inside a **Docker volume** to ensure durability and accessibility for retrieval operations. The initial creation process, depending on system resources, typically takes between four and ten minutes. During the build phase, the system checks for an existing vector store and skips regeneration if one is present. The vector store can be updated by modifying the `doc_urls.json` file and deleting the Docker volume, triggering a fresh build on the next deployment.

---

### User Message Processing and Preprocessing

When the backend receives a user message, it undergoes a preprocessing step containing multiple instructions for the LLM:

- **Spelling corrections and translation** to English (as our source documents are in English).
- **Incorporation of recent conversation history** to clarify follow-up questions.  
  Example:
  - User: *"What is a heart attack?"*
  - Follow-up: *"How can I prevent one?"*
  - Preprocessed: *"How can I prevent a heart attack?"*

This preprocessing is performed using **Gemini 2.0 Flash** to improve retrieval accuracy and reduce ambiguity.

Additionally, the model determines whether retrieval is necessary. For greetings, statements or questions unrelated to **cardiovascular health**, the system can skip retrieval and pass the message as is for final response generation.

---

### Context Retrieval and Similarity Search

The enhanced query is embedded using the same **`multilingual-E5-small`** model, resulting in a normalized embedding vector.

A **cosine similarity search** is performed against the **Faiss vector store**, retrieving the top-K most relevant document chunks — provided their similarity exceeds a configurable threshold.

---

### Prompt Construction and Answer Generation

The retrieved context chunks, the user’s original query, any relevant health information, and the ongoing chat history are combined into a **prompt template**.  
This template includes guidance for **Gemini 2.0 Flash** on how to formulate the final response.

The constructed prompt is then sent to the LLM, which generates the final response for the user.
