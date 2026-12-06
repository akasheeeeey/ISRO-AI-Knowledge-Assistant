# 🚀 ISRO AI – Intelligent Space Research Assistant

An AI-powered knowledge assistant designed to provide information about the Indian Space Research Organisation (ISRO), its space missions, launch vehicles and space technologies through an interactive chatbot interface.

The project combines web scraping, Natural Language Processing (NLP), semantic search and Large Language Models (LLMs) to retrieve relevant information and generate meaningful answers to user queries.

---

## 📌 Project Overview

ISRO AI – Intelligent Space Research Assistant is an educational AI project that makes information about India's space research easily accessible through a conversational interface.

The system collects information from selected pages of the official ISRO website, processes the extracted content, converts it into numerical embeddings and stores it for semantic retrieval.

When a user asks a question, the system identifies the most relevant information and uses the Qwen language model to generate a clear and informative response.

The chatbot is integrated with a Gradio-based web interface, allowing users to interact with the system through a browser.

---

## 🎯 Problem Statement

Finding specific information about ISRO's space missions, launch vehicles and achievements often requires navigating through multiple webpages and documents.

Users may need to search through different sections of the official website to find relevant information.

This project addresses that challenge by developing an AI-powered conversational assistant that retrieves relevant information and provides answers in a simple question-and-answer format.

---

## ✨ Key Features

- **AI-Powered Question Answering:** Provides informative answers to user questions about ISRO.
- **Web Scraping:** Collects information from selected pages of the official ISRO website.
- **Text Processing:** Cleans and prepares extracted website content for further processing.
- **Semantic Search:** Identifies relevant information based on the meaning of user queries.
- **Context-Based Responses:** Generates answers using retrieved ISRO information.
- **Qwen LLM Integration:** Uses Qwen2.5-1.5B-Instruct for natural language response generation.
- **Interactive Web Interface:** Provides a browser-based chatbot using Gradio.
- **GPU Support:** Utilizes available GPU resources through Google Colab for model inference.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Colab | Development environment |
| Requests | Fetching ISRO website content |
| BeautifulSoup | HTML parsing and text extraction |
| Sentence Transformers | Generating text embeddings |
| all-MiniLM-L6-v2 | Semantic embedding model |
| PyTorch | Tensor operations and GPU acceleration |
| Hugging Face Transformers | Language model integration |
| Qwen2.5-1.5B-Instruct | AI-based answer generation |
| Gradio | Interactive chatbot web interface |
| JSON | Storing processed ISRO information |

---

## ⚙️ Project Workflow

The system follows a Retrieval-Augmented Generation (RAG)-style workflow.

### 1. Data Collection
Selected pages are collected from the official ISRO website using Python Requests.

The collected pages include:
- Home
- ISRO Profile
- Launchers
- Launch Missions
- Spacecraft Missions

### 2. Data Cleaning
BeautifulSoup is used to extract readable text from the downloaded HTML pages.

Unnecessary HTML elements such as scripts, styles, navigation bars and other unwanted components are removed.

### 3. Text Chunking
The extracted content is divided into smaller text chunks to make information retrieval more efficient.

### 4. Data Storage
The processed text chunks are stored in a JSON file named `isro_data.json`.

### 5. Embedding Generation
The Sentence Transformer model `all-MiniLM-L6-v2` converts the text chunks into numerical vector representations.

### 6. Semantic Search
When a user submits a question, the system converts the question into an embedding and compares it with the stored document embeddings.

Cosine similarity-based semantic retrieval identifies the most relevant information.

### 7. AI Response Generation
The retrieved information is provided as context to the Qwen2.5-1.5B-Instruct language model.

The model generates a natural language response based on the available ISRO information.

### 8. Web Interface
Gradio provides an interactive chatbot interface where users can submit questions and view AI-generated answers.

---

## 🧠 AI Model Details

**Embedding Model:** sentence-transformers/all-MiniLM-L6-v2

Used to convert text into vector embeddings for semantic similarity search.

**Language Model:** Qwen/Qwen2.5-1.5B-Instruct

Used to understand the retrieved context and generate natural language responses.

**Retrieval Method:** Semantic Search using cosine similarity.

---

## 📂 Project Structure

```text
ISRO-AI-Knowledge-Assistant/
│
├── ISRO_AI_Knowledge_Assistant.ipynb
│
├── isro_data.json
│
├── README.md
│
└── screenshots/
    ├── homepage.png
    └── chatbot_response.png
```

---

## 🚀 Installation and Execution

This project is developed using Google Colab.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/ISRO-AI-Knowledge-Assistant.git
```

### Step 2: Open Google Colab

Open Google Colab and upload the downloaded project notebook.

### Step 3: Install Required Libraries

Execute the following command in a notebook cell:

```python
!pip install -q requests beautifulsoup4 sentence-transformers transformers accelerate gradio
```

### Step 4: Execute the Notebook

Run the notebook cells sequentially to:

1. Import the required libraries.
2. Configure the ISRO website URLs.
3. Collect website content.
4. Clean and process the extracted information.
5. Generate text chunks.
6. Create embeddings.
7. Configure semantic search.
8. Load the Qwen language model.
9. Develop the question-answering function.
10. Launch the Gradio chatbot interface.

### Step 5: Interact with the Chatbot

Once the Gradio interface is launched, open the generated public URL to access the ISRO AI chatbot.

Ask questions about ISRO and explore the information through the interactive interface.

---

## 💬 Example Questions

Users can ask questions such as:

- What is ISRO and when was it established?
- Who founded ISRO?
- What are the launch vehicles used by ISRO?
- What are the major objectives of ISRO?
- Tell me about India's space missions.
- What is the difference between PSLV and GSLV?

---

## 📸 Screenshots

Screenshots of the application will be added here.

**1. ISRO AI Homepage**

`![ISRO AI Homepage](screenshots/homepage.png)`

**2. Chatbot Response**

`![Chatbot Response](screenshots/chatbot_response.png)`

---

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Web scraping and data extraction.
- Natural Language Processing.
- Text preprocessing and chunking.
- Sentence embeddings and semantic search.
- Large Language Model integration.
- Retrieval-Augmented Generation concepts.
- Building interactive AI applications using Gradio.
- Working with GPU-based model inference in Google Colab.

---

## 🔮 Future Enhancements

- Expand the knowledge base with additional ISRO resources.
- Add source references for retrieved information.
- Improve response generation and retrieval accuracy.
- Introduce conversation memory.
- Deploy the application on a permanent hosting platform.

---

## ⚠️ Disclaimer

This is an independent educational project developed for learning and demonstration purposes.

It is not an official ISRO application and is not affiliated with or endorsed by the Indian Space Research Organisation.

The chatbot generates responses using information available in its collected knowledge base. Its answers should not be treated as official ISRO statements.

---

## 👨‍💻 Developer

Developed as an AI and Machine Learning project to explore the practical applications of Natural Language Processing, semantic search and Large Language Models.

**Project Name:** ISRO AI – Intelligent Space Research Assistant

**Repository:** ISRO-AI-Knowledge-Assistant
