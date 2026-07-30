# AI research and writing agent

Give it a topic. It plans an angle, searches the web, scrapes the pages it finds,  
indexes what it read, drafts an article grounded in that text, sends it through an  
editorial review that can push it back for revision, and writes the result to disk.

---

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env          # then add your two keys
```

You need two keys in `.env`:

```
OPENAI_API_KEY="sk-..."
TAVILY_API_KEY="tvly-..."
```



## Run it

```bash
streamlit run app.py                                  # web UI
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


| Stage     | What happens                                                                               |
| --------- | ------------------------------------------------------------------------------------------ |
| `plan`    | LLM picks a specific angle and writes 3–6 search queries. Returns a `ResearchPlan`.        |
| `search`  | One Tavily call per query, deduplicated by URL.                                            |
| `scrape`  | Fetches each page and extracts the readable text.                                          |
| `index`   | Chunks the corpus (1200 chars, 150 overlap) and embeds it into ChromaDB.                   |
| `outline` | Retrieves relevant chunks, returns a sectioned `ArticleOutline` with source URLs attached. |
| `draft`   | Retrieves again against the thesis, writes an `Article` with inline citations.             |
| `review`  | A stricter LLM pass returns a `ReviewVerdict`. Rejection sends the fixes back to `draft`.  |
| `publish` | Renders Markdown with a source list and run metadata, writes to `outputs/`.                |


Every LLM call returns a Pydantic model, not prose — so the branch logic reads
`verdict.approved` rather than grepping for the word "approved".

### The scraper

The course repo has no scraping at all, and its Tavily tool sets
`include_raw_content=False`. `agent/tools.py` adds it:

- Checks `robots.txt` before every fetch, cached per origin, one request per host
per second.
- Extracts main content with **trafilatura**, falls back to **BeautifulSoup** on
the same HTML, then to **Tavily's** `/extract` endpoint for JS-rendered pages.
- A page that fails all three keeps its search snippet, so one dead link doesn't
poison the run.

Tune it with the `SCRAPER_*` variables in `.env.example`.

### Retrieval

`SourceIndex` uses ChromaDB with OpenAI embeddings when available. If the chromadb
wheel won't install on your machine, it silently drops to keyword scoring and the
pipeline still completes — `report.step_log` records which backend ran.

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
├── lib/                    
└── outputs/                Generated articles land here
```

