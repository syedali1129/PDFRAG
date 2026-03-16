TutorAI — Adaptive Learning Coach

An AI-powered tutoring system that ingests lecture notes or textbooks and quizzes you with adaptive difficulty based on your performance.

Features
- Upload any PDF (lecture notes, textbooks)
- Auto-extracts key topics using LLM
- Generates questions at easy / medium / hard difficulty
- Adapts difficulty based on your performance streak
- Explains concepts when you struggle
- Tracks mastery per topic across sessions

Tech Stack
- LLM — Groq (LLaMA 3.3 70B)
- RAG — LangChain + ChromaDB
- Embeddings — HuggingFace all-MiniLM-L6-v2
- UI — Streamlit

Setup
1. Clone the repo
2. Install dependencies: pip install -r requirements.txt
3. Add your keys to .env:
    GROQ_API_KEY=your_key
    HF_TOKEN=your_token
4. Run: streamlit run app.py
