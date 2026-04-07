# Web Search AI Agent

A simple AI agent that can search the web for real-time information using [BrightData MCP](https://brightdata.com/) and answer questions powered by [Groq's](https://groq.com/) LLaMA 3.3 model.

---

## What it does

You ask a question, the agent searches the web using BrightData, and returns an up-to-date answer. No stale training data — it fetches live results.

**Example question it can answer:**
> "Who won the IPL match played on April 5, 2026?"

---

## How it works

1. The agent connects to BrightData's MCP server (via `npx`)
2. It uses LangGraph's `create_react_agent` to reason and decide when to search
3. Groq runs the LLaMA 3.3 70B model for fast inference
4. The agent returns a final answer based on live web data

---

## Requirements

- Python 3.10+
- Node.js (for `npx` to run the BrightData MCP server)
- A [Groq API key](https://console.groq.com/)
- A [BrightData API token](https://brightdata.com/)

---

## Setup

1. Clone the repo and navigate into it:
   ```bash
   git clone <your-repo-url>
   cd <project-folder>
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: 
   venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file in the root folder:
   ```env
   GROQ_API_KEY=your_groq_api_key
   BRIGHT_DATA_API_TOKEN=your_brightdata_token
   ```

---

## Run

```bash
python main.py
```

The agent will run, search the web, and print the answer in your terminal.

---

## Project Structure

```
.
├── main.py           # Main agent logic
├── requirements.txt  # Python dependencies
├── .env              # API keys (never commit this)
└── README.md
```

---