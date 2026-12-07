# Bull Bear Agent

Ask about a public company in plain English. The agent finds the ticker,
fetches market and financial data, and answers you. A narrow question gets a
short answer. A broad one ("Should I buy Nvidia?") gets a full report: a
verdict, the bull and bear cases, and the sources behind every figure.

**Live demo:** https://bull-bear-agent.vercel.app

> AI-generated research, not financial advice. Don't make financial decisions
> based solely on it.

---

## What it does

| You ask | You get |
|---|---|
| "What is Nvidia's gross margin?" | **An answer card:** one to three sentences plus the figures behind them. |
| "How has Tesla traded this month?" | **An answer card** built from the 30-day price history. |
| "Should I buy Nvidia?" | **A full report:** a verdict (*Leans bullish*, *Mixed* or *Leans bearish*) with a confidence level, a short-term and a long-term view, bull and bear points, and the sources. |
| "Is Apple a buy?" | **A pick list,** if the name matches more than one listing. You pick one and the research continues. |
| "What's a good stock to buy?" | **A clarifying question.** Your answer continues the same research. |

Every reply has a **Sources** section. It links the Yahoo Finance pages the
data came from and shows the period covered, the raw values read (closes,
revenue, debt and so on) and how each figure was calculated. A **Check traces**
panel shows the graph, which nodes ran and every model call, so you can see how
the answer was produced.

## How it works

The agent is a [LangGraph](https://github.com/langchain-ai/langgraph) graph.
Gemini handles the language: it extracts the company, chooses which data to
fetch and writes the explanation. Everything numeric happens in Python.

```mermaid
flowchart LR
    Q([User question]) --> P[parse_query<br/>extract company,<br/>resolve ticker]
    P -->|unclear / ambiguous / not found| E1([Ask the user])
    P -->|resolved| D[dispatch<br/>Gemini picks workers]
    D --> W1[price_history]
    D --> W2[sector_performance]
    D --> W3[financials]
    W1 --> S[synthesize]
    W2 --> S
    W3 --> S
    S -->|1 worker| A([Answer card])
    S -->|2+ workers| R([Verdict + bull/bear report])
```

1. **`parse_query`** extracts the company name and resolves it to a ticker
   from a list of about 6,400 US and UK listings. If the question is unclear
   or the name matches several listings, the run ends and asks the user.
2. **`dispatch`** has Gemini choose any subset of three fixed workers. One
   worker means a narrow question (answer mode). Two or more means a broad one
   (report mode).
3. **The workers run in parallel** and are fully deterministic, with no LLM
   calls. They fetch data with `yfinance`:
   - `price_history`: 30-day return, trend against the 20-day average,
     drawdown from the high, volatility.
   - `sector_performance`: the company's sector, tracked by its SPDR sector
     ETF (e.g. XLK for Technology).
   - `financials`: margins, revenue growth, debt to equity, current and quick
     ratios, from the latest annual statements.
4. **`synthesize`** builds the data in Python, scores the verdict in Python,
   then asks Gemini to explain it.

The graph is **stateless**. When it needs an answer from the user, the run
ends. The client keeps the context and starts a new run with the user's
answer, so no server-side session store is needed.

## Design rules

These rules are what make the output trustworthy:

1. **The model never states a figure from memory.** Every number in a reply
   comes from data fetched by a tool and passed into the prompt. Each claim
   cites the data keys it rests on (e.g. `financials.gross_margin`), and the
   evals check that every percentage in the text matches a fetched figure.
2. **All arithmetic happens in Python,** never in the prompt.
3. **The verdict is scored by fixed rules, not by the model.** Gemini gets the
   verdict and has to explain it, and it can't change it.
4. **Sources are built in Python.** They come from what the tools fetched, not
   from model citations.
5. **Prompts are files** (`src/prompts/*.md`), not inline strings.

### How the verdict is scored

Each figure becomes a signal: +1 bullish, 0 neutral or −1 bearish.

| Horizon | Signal | Bullish | Bearish |
|---|---|---|---|
| Short term | 30-day return vs sector | above +3 pts | below −3 pts |
| Short term | 30-day return (no sector data) | above +5% | below −5% |
| Short term | Distance from 30-day high | within 3% | 15% or more below |
| Short term | Trend and sector backdrop | above 20-day average | below it |
| Long term | Gross margin | 50% or more | under 25% |
| Long term | Operating margin | 20% or more | under 5% |
| Long term | Revenue growth | 15% or more | below 0% |
| Long term | Debt to equity | 0.5 or less | above 2.0 |
| Long term | Current ratio | 1.5 or more | under 1.0 |

**Lean:** a horizon leans bullish if its average signal is +0.34 or more, and
bearish if it's −0.34 or less. Otherwise it's mixed. If the two horizons point
opposite ways, the overall verdict is *Mixed*.

**Confidence:**
- It starts at *high* with all three data sources and *medium* with two.
- It drops a level when the signals are split.
- It drops another level when daily volatility is above 4%.

**Known limits:** there's no valuation signal (P/E) yet, and margins aren't
compared against sector norms. Both are on the roadmap.

## Tech stack

| Layer | Tools |
|---|---|
| Agent | Python 3.12+, LangGraph, Pydantic |
| LLM | Google Gemini (`google-genai`) |
| Data | yfinance (Yahoo Finance) |
| API | FastAPI |
| Chat UI | Next.js, React, TypeScript, plain CSS |
| Debug UI | Streamlit |
| Tracing and evals | LangSmith |
| Hosting | Vercel (one project serves the UI and the Python API) |

## Getting started

### Prerequisites

- Python 3.12+
- Node.js 20+
- A [Gemini API key](https://aistudio.google.com/apikey)
- Optional: a [LangSmith](https://smith.langchain.com) API key for tracing and
  evals

### Setup

```bash
git clone https://github.com/fknight0609/bull-bear-agent.git
cd bull-bear-agent

python -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt

npm install
```

Create a `.env` file in the repo root:

```bash
GEMINI_API_KEY=your-key

# Optional: tracing in LangSmith
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your-key
LANGSMITH_PROJECT=bull-bear-agent
```

### Run it

```bash
uvicorn api.index:app --reload   # API on http://localhost:8000
npm run dev                      # chat UI on http://localhost:3000
```

The chat UI forwards `/api` and `/health` to the API on port 8000. Interactive
API docs are at http://localhost:8000/api/docs. They're turned off in
production.

There's also a Streamlit debug UI that shows the raw final state:

```bash
streamlit run app.py
```

### API

```http
POST /api/research
Content-Type: application/json

{ "query": "Should I buy Nvidia?" }
```

The response has a `status`:
- `done`: a report.
- `answer`: an answer card.
- `needs_answer`: a clarifying question.
- `pick`: a list of candidate companies.
- `not_found`: the company wasn't found.
- `no_report`: the run couldn't produce a reply.

It also includes the run trace. To continue after a clarifying question, send
back the `previous` object from the last response along with the user's
answer. To continue after a pick, send `chosen_company`.

## Project layout

```
src/
  graph.py        wires the nodes into the LangGraph graph
  nodes/          one graph node per file
  tools/          data fetchers (yfinance) and ticker resolution
  prompts/        prompt templates (Markdown)
  scoring.py      deterministic verdict: thresholds -> signals -> lean + confidence
  report.py       final state -> what the chat shows, including sources
  run_trace.py    runs the graph and records the per-node trace
api/index.py      FastAPI app
app/ components/ lib/   Next.js chat UI
app.py            Streamlit debug UI
evals/            LangSmith evaluators and seed dataset
scripts/          eval runner, ticker list builder
tests/            pytest suite (recorded fixtures, no network calls)
docs/PLAN.md      design decisions, build log and roadmap
```

## Testing and evals

```bash
pytest
```

The tests use recorded fixtures and stub every Gemini call, so they never
touch the network.

The evals run the live agent against a LangSmith dataset. They check:
- routing: the ticker, the status, and which workers were chosen;
- that every cited evidence key exists;
- that every percentage in the text matches a fetched figure;
- that the summary states the computed verdict.

They make real Gemini calls, so you run them by hand:

```bash
python scripts/run_evals.py --dry-run         # list examples and estimated Gemini calls
python scripts/run_evals.py --mode routing    # parse + dispatch only, fewer calls
python scripts/run_evals.py                   # full run
```

## Deployment

The app deploys to Vercel as a single project. Next.js serves the chat UI, and
`api/index.py` runs as a Python function. In production, `next.config.ts`
rewrites `/api/*` and `/health` to that function. Set `GEMINI_API_KEY`, and
optionally the `LANGSMITH_*` variables, in the Vercel project settings. Merging
to `main` deploys production.

## Roadmap

- Evals for V1: specificity of claims, source completeness, and fixed-data
  cases for tuning the prompts.
- A reviewer loop that checks the report against the verdict and the data
  before it's returned.
- Valuation (P/E) and sector-aware margin thresholds in the verdict.
- Links to the company's SEC filings in Sources.
- Multi-turn chat with saved history (checkpointer + Supabase), e.g. "give me
  the full report" after an answer.
- Rate limiting and an API key on the public endpoint.

## Disclaimer

This project is for learning and research. Its output is AI-generated, may
contain mistakes, and is not financial advice. Data comes from Yahoo Finance
through yfinance, an unofficial library, and may differ from the company's
filings.
