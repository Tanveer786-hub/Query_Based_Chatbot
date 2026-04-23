LangChain Chatbot with Groq (Streamlit App)
Overview

This project is a simple and interactive AI chatbot web application built using Streamlit, LangChain, and Groq API.

It allows users to enter questions and receive intelligent responses in real-time using a Large Language Model (LLM).

Features
- Interactive chatbot interface
- Fast responses using Groq LLM
- LangChain pipeline (Prompt → Model → Output Parser)
- Simple web UI with Streamlit
- Secure API key handling using .env
Technologies Used:
- Python 
- Streamlit
- LangChain
- Groq API
- dotenv
Project Structure
├── gemini_app.py       # Main Streamlit chatbot app
├── .env                # API keys (not uploaded to GitHub)
├── requirements.txt    # Dependencies
⚙️ How It Works
User enters a question in the input field
A prompt template formats the question
LangChain sends the request to Groq LLM
Response is parsed and displayed on screen
Environment Setup

Create a .env file in your root directory:

GROQ_API_KEY=your_api_key_here
Installation & Run
1. Clone Repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
2. Create Virtual Environment
python -m venv myenv
myenv\Scripts\activate
3. Install Dependencies
pip install -r requirements.txt
4. Run App
streamlit run gemini_app.py
Requirements

Example requirements.txt:

streamlit
python-dotenv
langchain
langchain-core
langchain-google-genai
langchain-groq
Code Highlights
Prompt Template
ChatPromptTemplate.from_messages([
    ("system","You are a chatbot"),
    ("human","Question:{question}")
])
LangChain Pipeline
chain = prompt | llm | output_parser
Future Improvements
Add chat history
Improve UI/UX
Support multiple LLMs
Deploy on cloud (Streamlit Cloud / Render)
👨‍💻 Author

Tanveer Ali
