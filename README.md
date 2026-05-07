# Local Agentic AI App

A simple local agent app built with Streamlit.

## Features
- Local LLM chat with `deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B`
- Document RAG over uploaded files
- Web search with DuckDuckGo via `ddgs`
- Lightweight planning / tool routing
- Session notes memory you can save and download

## No API keys needed
- The LLM runs locally from a public Hugging Face model.
- Web search uses `ddgs`.
- Embeddings and retrieval run locally.

## Run locally
```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
# source .venv/bin/activate

pip install -r requirements.txt
streamlit run app.py
```

## Notes
- First run downloads the public model from Hugging Face.
- GPU is recommended.
- The web search tool also tries to fetch the top result page.
- PDFs should contain selectable text.
