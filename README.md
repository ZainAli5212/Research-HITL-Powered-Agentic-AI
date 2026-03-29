# Research Agent Pro (HITL)

This assignment project implements a multi-tool research agent with Human-in-the-Loop (HITL) control using the latest LangChain/LangGraph APIs in this environment.

## Stack

- Framework: LangChain 1.x
- Graph engine: LangGraph + SqliteSaver checkpointing
- LLM: Ollama via `langchain-ollama`
- Tools: DuckDuckGo, Wikipedia, arXiv
- Interface: CLI

## What Is Implemented

The agent now follows this HITL cycle:

1. User asks a research question.
2. Agent reasons and proposes tool call(s).
3. Execution pauses on interrupt-enabled tools.
4. Human reviews tool name, arguments, and context.
5. Human chooses one decision per tool call:
	- `approve`
	- `edit`
	- `reject`
6. Graph resumes from checkpoint with `Command(resume={"decisions": ...})`.
7. Approved/edited tools run, rejected tools are skipped.
8. Agent continues and returns final answer.

## Setup

1. Install dependencies:

```powershell
uv sync
```

2. Optional `.env` values:

```env
CHECKPOINT_DB=research-session.db
```

3. Ensure Ollama model is available (example used in code):

- `qwen3.5:cloud`

## Run

```powershell
uv run research_agent.py
```

Then enter your query in CLI.

When a sensitive tool call is proposed, you will see a HITL checkpoint and can enter:

- `approve` to run as-is
- `edit` to modify tool name/args JSON before running
- `reject` to skip tool call with optional reason

Type `exit` (or `quit`, `q`) to stop.
