# Medical Chatbot

An intelligent medical chatbot powered by RAG (Retrieval-Augmented Generation) technology that provides accurate medical information by combining the power of large language models with a curated medical knowledge base.

# 🌟Features

* Intelligent Medical Q&A: Get accurate answers to medical questions using advanced AI
* RAG Technology: Combines retrieval from medical documents with * generative AI for precise responses
* Vector Search: Uses Pinecone for efficient similarity search through medical knowledge
* Real-time Chat Interface: Clean, user-friendly web interface for seamless interaction
* Document-based Responses: All answers are grounded in reliable medical literature

# 🛠️Tech Stack

* Backend: Flask (Python)
* AI Models: GPT-4o via GitHub Models API
* Vector Database: Pinecone
* Embeddings: Hugging Face Transformers
* Framework: LangChain
* Frontend: HTML/CSS/JavaScript
* Environment: Python 3.8+

# 📋 Prerequisites

* Python 3.8 or higher
* OpenAI account and API key
* Pinecone account and API key
* Git installed on your machine

# 🚀 Installation

1. Clone the repository 
 	git clone https://github.com/yourusername/medical-chatbot.git
   	cd medical-chatbot

2. Create & activate virtual environment
	conda create -n medibot python=3.11 -y
	conda activate medibot

3. Install dependencies
	pip install -r requirements.txt

4. Add your environment variables in .env
	OPENAI_API_KEY=sk-xxxxxx
	PINECONE_API_KEY=xxxxxx

5. Run the app
	python app.py


# 💡 Usage

1. Open the chat interface in your web browser
2. Type your medical question in the input field
3. Press Enter or click Send to get an AI-powered response
4. View the response which will be based on the medical knowledge base

# Example Questions

* "What are the symptoms of diabetes?"
* "How is hypertension treated?"
* "What causes migraine headaches?"
* "Explain the side effects of aspirin"







