# Student Services AI Agent

An experimental AI and backend project exploring student-support tools, retrieval, API endpoints, and agent security.

## Components
- **FastAPI service:** exposes a home endpoint and a sample course-list endpoint.
- **College policy retrieval:** retrieves a relevant policy section using keyword matching from a local policy text file.
- **MCP tools:** provides sample course lookup, fee lookup, and simulated counselling-booking tools.
- **Secure AI agent:** demonstrates separating system instructions from student input and using a Groq-hosted model.
- **Additional experiments:** triage, refund approval, and vulnerable-agent examples are included in the source folder.

## Tech Stack
- Python
- FastAPI and Uvicorn
- Groq
- LangChain-Groq
- MCP server package
- python-dotenv
- Pydantic
- pytest

## Project Structure
- `src/app.py` — FastAPI application.
- `src/college_rag.py` — keyword-based policy retrieval.
- `src/mcp_server.py` — sample MCP tools.
- `src/secure_agent.py` — security-focused AI-agent example.
- `src/triage.py`, `src/refund_approval.py`, `src/vulnerable_agent.py` — additional experiments.
- `data/` — local data files.
- `test_ai.py` — tests.
- `dockerfile` — container build configuration.

## Run Locally

**Prerequisites:** Python 3.10+ recommended.

```bash
git clone https://github.com/yasmin632/ai_agent.git
cd ai_agent
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS/Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a local `.env` file for the AI provider credentials required by the agent:

```env
GROQ_API_KEY=your_groq_api_key
```

Run the API:

```bash
uvicorn src.app:app --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). Interactive API documentation is available at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

The individual agent and MCP scripts can be run separately; check their source files for their entry points and required configuration.

## Security
Use sample data only. Never commit API keys, private student information, or confidential college documents.

## Author
[Yasmin Sanadi](https://github.com/yasmin632)
