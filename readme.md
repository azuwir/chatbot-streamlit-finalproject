# Overview
Repository chatbot dengan streamlit ini dibuat sebagai materi Final Project AI for Data Scientist. Streamlit digunakan sebagai user interface agar pengguna dapat berinteraksi langsung dengan RAG (Retrieval Augmented-Generation) yang telah dibuat. Repository ini menggunakan LangChain v0.3 dan Google Gemini 2.5 Flash sebagai modelnya.

# SetUp & Installation
Setup & Installation
1. Clone atau download repository ini
```bash
git clone https://github.com/azuwir/chatbot-streamlit-finalproject.git
cd chatbot-streamlit-finalproject
```
2. Install Dependencies:
```bash
pip install -r requirements.txt
//Make sure you have Python 3.9+ installed.
```
3. Set Environment Variables:
buat file dengan nama `.env` kemudian isi file tersebut dengan API Keys sebagai berikut
Example:
```bash
GROQ_API_KEY = "GROQQ API KEY"
GOOGLE_API_KEY = "GOOGLE API KEY"
```
4. Run Streamlit di local
```bash
streamlit run main.py
```
5. Lalu deploy ke [https://share.streamlit.io/](https://share.streamlit.io/)
