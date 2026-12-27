# Multi-Agent Research

Three AI agents work in sequence. The researcher lists key points, the writer turns them into a report, and the editor polishes it.

A learning project from June 2026, built with AI assistance.

## What it does

- Shows the progress, prompt, output and time of each step.
- Keeps a history of past runs.
- Exports to Markdown, text or JSON.

## Good to know

The researcher does not search the web. It answers from what the model already knows, so check every fact before using the result.

## Run it

The AI features need a free [Groq](https://console.groq.com) API key in `GROQ_API_KEY`.

```bash
git clone https://github.com/qurrrrsebastian-prog/multi-agent-research.git
cd multi-agent-research
pip install -r requirements.txt
export GROQ_API_KEY="your_key"   # PowerShell: $env:GROQ_API_KEY="your_key"
streamlit run app.py
```

## Built with

Python, Streamlit, Groq (Llama 3.3 70B), LangChain, SQLite

MIT License · [Avatar Putra Sigit](https://github.com/qurrrrsebastian-prog)
