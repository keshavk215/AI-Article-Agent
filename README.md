# Wire — an AI research and writing agent

Give it a topic. It plans an angle, searches the web, scrapes the pages it finds,
indexes what it read, drafts an article grounded in that text, sends it through an
editorial review that can push it back for revision, and writes the result to disk.

Built on the agent library from `udacity/cd14524-building-agents-public` — the same
`Tool`, `LLM`, `StateMachine`, `Agent` and `AgentEvaluator` primitives — extended
with the scraping layer that repo does not include.

---

## Setup

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env          # then add your two keys
```

You need two keys in `.env`:

```
OPENAI_API_KEY="sk-..."
TAVILY_API_KEY="tvly-..."
```

> **Leave `OPENAI_BASE_URL` unset.** The original course repo hardcodes Udacity's
> Vocareum proxy as the default base URL, which returns 401 with a normal OpenAI
> key. `lib/llm.py` has been patched so the SDK falls through to `api.openai.com`
> unless you deliberately point it somewhere else.

## Run it

```bash
streamlit run app.py                                  # web UI
python main.py "the future of solid state batteries"  # CLI
python main.py "topic" --words 1200 --sources 10 --judge
python -m tests.test_smoke                            # offline, no keys, no network
```

A typical 8-source run on `gpt-4o-mini` costs a few cents and takes 60–120 seconds,
most of it spent fetching pages.

---

## How it works

The whole run is one state machine. Each box is a `Step`; the only branch is the
editor's verdict, which either loops back to `draft` or moves on to `publish`.

```
  entry → plan → search → scrape → index → outline → draft → review → publish → end
                                                       ↑        │
                                                       └────────┘
                                              changes requested, revision budget left
```

| Stage | What happens |
|---|---|
| `plan` | LLM picks a specific angle and writes 3–6 search queries. Returns a `ResearchPlan`. |
| `search` | One Tavily call per query, deduplicated by URL. |
| `scrape` | Fetches each page and extracts the readable text. |
| `index` | Chunks the corpus (1200 chars, 150 overlap) and embeds it into ChromaDB. |
| `outline` | Retrieves relevant chunks, returns a sectioned `ArticleOutline` with source URLs attached. |
| `draft` | Retrieves again against the thesis, writes an `Article` with inline citations. |
| `review` | A stricter LLM pass returns a `ReviewVerdict`. Rejection sends the fixes back to `draft`. |
| `publish` | Renders Markdown with a source list and run metadata, writes to `outputs/`. |

Every LLM call returns a Pydantic model, not prose — so the branch logic reads
`verdict.approved` rather than grepping for the word "approved".

### The scraper

The course repo has no scraping at all, and its Tavily tool sets
`include_raw_content=False`. `agent/tools.py` adds it:

- Checks `robots.txt` before every fetch, cached per origin, one request per host
  per second.
- Extracts main content with **trafilatura**, falls back to **BeautifulSoup** on
  the same HTML, then to **Tavily's `/extract`** endpoint for JS-rendered pages.
- A page that fails all three keeps its search snippet, so one dead link doesn't
  poison the run.

Tune it with the `SCRAPER_*` variables in `.env.example`.

### Retrieval

`SourceIndex` uses ChromaDB with OpenAI embeddings when available. If the chromadb
wheel won't install on your machine, it silently drops to keyword scoring and the
pipeline still completes — `report.step_log` records which backend ran.

---

## Where the course modules show up

| Module | Used for |
|---|---|
| 01 Tools | `@tool` wrappers in `agent/tools.py`, registered on the conversational agent |
| 02 Structured outputs | Every schema in `agent/schemas.py` |
| 03 State management | `ArticlePipeline` in `agent/pipeline.py` |
| 04 Short-term memory | `ShortTermMemory` via `lib.agents.Agent` sessions |
| 05 External APIs | Tavily search and extract |
| 06 Web search agents | The `search` stage |
| 08 Agentic RAG | `SourceIndex`, and the retrieval inside `outline` and `draft` |
| 10 Evaluating agents | `agent/evaluate.py` — deterministic checks plus `AgentEvaluator` |

Modules 07 (SQL) and 09 (long-term memory) are not wired in; the run is stateless
by design, and there is no relational data in this problem.

---

## Evaluation

Two layers, in `agent/evaluate.py`:

**Deterministic** — no API calls, reproducible. Scrape success rate, article word
count, whether the file was written, and a grounding check that every URL in
`sources_cited` was actually in the research set. That last one catches the
failure mode that matters: a fluent article citing sources the agent never read.

**LLM-as-judge** — the course `AgentEvaluator`, run on demand (`--judge`, or the
sidebar checkbox), returning task completion, format and instruction-following
scores plus written feedback.

---

## Changes made to the course library

`lib/` is the course code with five patches, each marked `# PATCH:` in place:

| File | Change | Why |
|---|---|---|
| `llm.py` | Removed the hardcoded Vocareum `base_url` fallback | 401s with a real OpenAI key |
| `agents.py` | Declared `session_id` on `AgentState` | `Step.run()` filters returns against the TypedDict, so it was being silently dropped every step |
| `agents.py` | Added `tool_iterations` + `max_tool_iterations` | The `llm → tool → llm` cycle had no exit condition |
| `agents.py` | Propagate `total_tokens` through message prep and seed it in `invoke()` | Token counts were being reset to zero |
| `memory.py` | Made the `lib.vector_db` import optional | It made chromadb a hard dependency of `lib.agents`, so nothing imported without it |

**If you extend the pipeline, add your new field to the `PipelineState` TypedDict.**
`Step.run()` discards any key that isn't declared there, with no warning. This is
the single easiest way to lose an afternoon in this codebase.

---

## Project layout

```
.
├── app.py                  Streamlit UI
├── main.py                 CLI
├── agent/
│   ├── schemas.py          Pydantic models for every step's output
│   ├── tools.py            Search, scraping, retrieval index, file writer
│   ├── pipeline.py         The state machine
│   └── evaluate.py         Deterministic checks + LLM judge
├── lib/                    Course library, patched (see above)
├── tests/test_smoke.py     Full offline run with mocked LLM and network
└── outputs/                Generated articles land here
```

## Troubleshooting

| Symptom | Cause |
|---|---|
| 401 from OpenAI | `OPENAI_BASE_URL` is set to the Vocareum proxy. Unset it. |
| `chromadb` fails to install | Skip it — retrieval falls back to keyword scoring automatically. |
| Every source shows "Blocked by robots.txt" | Working as intended. Set `SCRAPER_USER_AGENT` to something identifiable, or scope your topic to sites that permit crawling. |
| Article has few citations | Raise `--sources`, or pick a topic with more indexable coverage. |
| Run is slow | The scrape stage is rate-limited to one request per host per second. Lower `SCRAPER_DELAY_SECONDS` at your own risk. |

## Licence note

The `lib/` directory derives from Udacity course material published under
CC BY-NC-ND 4.0. Check the terms in the upstream repo's `LICENSE.md` before any
commercial or redistributed use.
