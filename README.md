# Travel & Finance AI Agents

Tool-using LLM agents built with the [Agno](https://github.com/agno-agi/agno) framework and Groq-hosted models. The repo shows four agent patterns: web-search tool use, financial-data tool use, multi-agent delegation, and persistent conversation memory.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Agno](https://img.shields.io/badge/Framework-Agno-black)
![Groq](https://img.shields.io/badge/LLM-Groq-orange)

## Agents

| Script | What it does | Tools / components |
| :--- | :--- | :--- |
| [`Agents/Travel_agent.py`](Agents/Travel_agent.py) | Travel assistant that answers questions with live information, for example travel safety and trip planning | DuckDuckGo web search |
| [`Agents/Finance_agent.py`](Agents/Finance_agent.py) | Investment analyst that reports stock prices, fundamentals and analyst recommendations, formatted as markdown tables | `yfinance` |
| [`Agents/Team_of_agents.py`](Agents/Team_of_agents.py) | Team of English, Chinese and Hindi agents; a leader agent delegates the question to all members and merges their answers | Agno `Team`, delegation |
| [`Agents/agents_with mem.py`](Agents/agents_with%20mem.py) | Agent that remembers earlier turns, so follow-up questions ("why is it so powerful?") are answered in context | SQLite-backed session history |

## Architecture

```
User prompt
    |
    v
Agno Agent / Team  --->  Groq LLM (gpt-oss-120b / qwen)
    |   ^
    |   |  tool results
    v   |
Tools: DuckDuckGo search | yfinance | SQLite memory
```

Each agent is built by a small `build_agent()` function that sets the model, tools, instructions and whether the current date and chat history are added to the context.

## Tech Stack

- **Language:** Python
- **Agent framework:** Agno
- **LLM provider:** Groq (`openai/gpt-oss-120b`, `qwen/qwen3.6-27b`)
- **Tools:** DuckDuckGo search (`ddgs`), `yfinance`
- **Storage:** SQLite (via SQLAlchemy) for agent memory

## Getting Started

### 1. Clone and install

```bash
git clone https://github.com/Gopal090/travel_and_finance_ai_agent.git
cd travel_and_finance_ai_agent
python -m venv .venv
# Windows: .venv\Scripts\activate    |    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Add your Groq API key

Get a free key from [console.groq.com](https://console.groq.com), then copy the example file and fill it in:

```bash
cp .env.example .env
```

```env
GROQ_API_KEY=your_groq_api_key_here
```

### 3. Run an agent

```bash
python Agents/Travel_agent.py
python Agents/Finance_agent.py
python Agents/Team_of_agents.py
python "Agents/agents_with mem.py"
```

Each script prints the agent's response to the terminal. Edit the prompt in the last line of a script to ask your own question.

## Example Prompts

- **Travel:** "Is it safe to travel to Pakistan today?"
- **Finance:** "Share the MSFT stock price in INR and analyst recommendations"
- **Team:** "What is the capital of India?" (answered in English, Chinese and Hindi)
- **Memory:** "What is a transformer?" followed by "Why is it so powerful?"

## Project Structure

```
.
├── Agents/
│   ├── Travel_agent.py       # web-search travel agent
│   ├── Finance_agent.py      # stock-data finance agent
│   ├── Team_of_agents.py     # multi-agent team with a leader
│   └── agents_with mem.py    # agent with persistent chat memory
├── requirements.txt
├── .env.example
└── README.md
```

## Notes

- `agents_with mem.py` clears stored memories at start-up (`db.clear_memories()`), so each run begins with a fresh memory store.
- Responses depend on live web and market data, so output will vary between runs.
- This project is for learning and demonstration; it is not financial or travel advice.

## Author

**Gopal Kaushik**: [GitHub](https://github.com/Gopal090) | [LinkedIn](https://www.linkedin.com/in/gopal-kaushik-36b89a26b/)
