# 🍜 Thai Cuisine AI Assistant

## 📌 Project Overview

Thai Cuisine AI Assistant is an AI-powered application designed to provide information about Thai recipes using Artificial Intelligence and Retrieval-Augmented Generation (RAG).

The system uses an AI agent to search a Thai recipe knowledge base and generate structured answers about recipes, ingredients, and cooking instructions.

It uses a PDF-based recipe dataset and a vector database to retrieve relevant information and provide accurate responses based on available knowledge.

## 🎯 Objectives

- Provide information about Thai cuisine and recipes.
- Retrieve recipe information from a PDF knowledge base.
- Use AI to answer recipe-related questions.
- Generate structured recipe responses.
- Provide answers based on retrieved information.

## 🚀 Features

- AI-powered Thai cuisine assistant.
- Intelligent AI agent using Agno.
- OpenRouter LLM integration.
- PDF-based recipe knowledge base.
- Automatic recipe PDF downloading.
- PDF document reading and chunking.
- Vector database integration.
- Semantic search using embeddings.
- RAG-based recipe retrieval.
- Structured responses using Markdown.
- Unknown-answer handling when information is unavailable.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Agno | AI Agent Framework |
| OpenRouter | LLM Integration |
| LanceDB | Vector Database |
| Sentence Transformers | Text Embeddings |
| PDFReader | PDF Document Processing |
| Requests | Downloading Recipe PDF |
| Google Colab | Development Environment |

## 🧠 AI and RAG Components

The project uses Retrieval-Augmented Generation (RAG) to retrieve relevant recipe information from the knowledge base.

Main components:

- **AI Agent:** Processes user questions using Agno.
- **LLM:** Uses OpenRouter for language model integration.
- **PDF Knowledge Base:** Stores Thai recipe information.
- **PDF Reader:** Reads and divides recipe documents into chunks.
- **Vector Database:** Stores recipe embeddings using LanceDB.
- **Embedding Model:** Uses all-MiniLM-L6-v2.
- **Semantic Search:** Retrieves relevant recipe information.
- **Response Generation:** Produces structured answers using retrieved knowledge.

## 📂 Knowledge Base

The project uses a Thai recipes PDF document.

The PDF is downloaded automatically from the Agno public recipe dataset if it is not already available.

Recipe PDF source:

https://agno-public.s3.amazonaws.com/recipes/ThaiRecipes.pdf

## ⚙️ Project Workflow

1. Install the required Python libraries.
2. Configure the OpenRouter API key.
3. Initialize the OpenRouter language model.
4. Download the Thai recipes PDF.
5. Read and process the PDF document.
6. Divide the document into smaller chunks.
7. Generate embeddings using Sentence Transformers.
8. Store the embeddings in LanceDB.
9. Create the RAG knowledge base.
10. Initialize the Agno AI agent.
11. Ask questions about Thai recipes.
12. Retrieve relevant information and generate structured responses.

## 📚 Libraries Required

- agno
- openai
- ddgs
- yfinance
- lancedb
- sentence-transformers
- pypdf
- requests

## ▶️ How to Run

This project was developed using Google Colab.

1. Open Google Colab: https://colab.research.google.com/
2. Upload the project notebook.
3. Add your OpenRouter API key to Google Colab Secrets using the name `OPENROUTER_API_KEY`.
4. Run the installation cells.
5. Execute the notebook cells in order.
6. Allow the system to download and process the Thai recipe PDF.
7. Initialize the AI agent.
8. Ask questions about Thai cuisine and recipes.
9. View the generated responses.

## 💬 Example Question

**Question:**

How to make Thai Green Chicken Curry?

**Expected Output:**

The AI assistant retrieves relevant information from the Thai recipe knowledge base and provides a structured recipe response.

## 🔮 Future Improvements

- Develop a user-friendly web interface.
- Add voice-based recipe assistance.
- Support multiple cuisines.
- Add multilingual recipe assistance.
- Integrate more recipe datasets.
- Add personalized recipe recommendations.

## 👩‍💻 Author

**Drisya Anil*

GitHub: https://github.com/drisyaanil-png

---

⭐ If you find this project useful, consider giving it a star!
