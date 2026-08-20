# Finance Agent

A multi-step financial reporting agent, orchestrated as an explicit [LangGraph](https://www.langchain.com/langgraph) graph with a real self-critique loop — the agent drafts a competitor comparison, gets LLM-generated feedback on it, researches follow-up questions the feedback raises, and redrafts, up to a configurable number of revisions, before writing the final report.

[Report a bug](../../issues) · [Request a feature](../../issues)

## Table of Contents

- [About The Project](#about-the-project)
- [Architecture](#architecture)
- [What's Actually Built Here](#whats-actually-built-here)
- [Built With](#built-with)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Roadmap](#roadmap)
- [License](#license)

## About The Project

Financial performance reporting means comparing a company against named competitors on data that isn't all sitting in one place — some of it's in a CSV, some of it has to be researched. A single LLM call can't do that well: it needs to gather data, analyze it, go research competitors, compare, critique its own draft, and possibly go research more before finalizing. This project models that as a graph instead of a linear chain, so the self-critique step is a real loop with a real exit condition, not a fixed number of prompt calls.

## Architecture

![Finance Agent graph](finance_agent_graph.png)

This diagram isn't hand-drawn — it's generated directly from the compiled graph via LangGraph's `get_graph().draw_mermaid_png()`, so it's guaranteed to match the actual node/edge wiring in `finance_agent.py`, not a simplified illustration of it.

**Nodes:** `gather_financials` → `analyze_data` → `research_competitors` → `compare_performance` → (conditional) → `write_report` / `collect_feedback` → `research_critique` → back to `compare_performance`.

**The cycle**: after `compare_performance`, `should_continue` checks `revision_number` against a user-set `max_revisions`. Below the limit, it routes to `collect_feedback` (an LLM critiques the current comparison) → `research_critique` (Tavily search for whatever the critique raised) → back to `compare_performance`, which increments `revision_number` and redrafts with the new research folded in. At the limit, it routes straight to `write_report` and ends. That's a genuine bounded loop driven by a state field, not a scripted number of steps.

## What's Actually Built Here

- **LangGraph provides**: `StateGraph`, conditional edges, the `SqliteSaver` checkpointer that gives each run a persisted, resumable thread of state.
- **Built for this project**: the `Finance_Agent_State` schema threading `task`/`competitors`/`analysis`/`comparison`/`feedback`/`revision_number` through every node; the `should_continue` exit condition tying the critique loop to `max_revisions`; the per-node prompts (`compare_performance_node` requires competitor names to actually appear in the comparison, not just data used to write around them); and the competitor/critique research nodes, which use `Queries` (a structured Pydantic output) to turn a company name or a piece of feedback into up to 3 targeted Tavily search queries rather than one broad one.

## Built With

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)](https://www.langchain.com/langgraph)
[![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square)](https://www.langchain.com/)
[![OpenAI](https://img.shields.io/badge/OpenAI_GPT-412991?style=flat-square&logo=openai&logoColor=white)](https://platform.openai.com/)
[![Tavily](https://img.shields.io/badge/Tavily_Search-000000?style=flat-square)](https://tavily.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org/)

## Getting Started

### Prerequisites

- Python 3.10+
- An OpenAI API key and a [Tavily](https://tavily.com/) API key

### Installation

```bash
git clone https://github.com/ravivarmapatturi/Finance_Agent.git
cd Finance_Agent
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```
OPENAI_API_KEY=your_key_here
TAVILY_API_KEY=your_key_here
```

Run it:

```bash
streamlit run finance_agent.py
```

## Usage

1. Enter the analysis task (e.g. "Analyze the financial performance of our company compared to competitors") and list competitor names, one per line.
2. Set **Max Revisions** — how many critique → research → redraft cycles the agent is allowed before it must finalize.
3. Upload a CSV of the company's financial data (see `data/financials.csv` for the expected shape).
4. Click **Start Analysis**. The app streams each node's output as the graph executes, then displays the final report.

## Roadmap

- [ ] Add a `requirements.txt`/dependency pin check to CI so `pip install` stays reproducible
- [ ] Surface the revision loop's intermediate feedback/critique in the UI as it happens, not just the final report
- [ ] Swap the in-memory `SqliteSaver` for a persisted DB path so a session's thread survives a restart

See the [open issues](../../issues) for the full list.

## License

No license file is currently included in this repository.
