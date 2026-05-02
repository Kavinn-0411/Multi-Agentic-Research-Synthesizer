# Multi-Agentic Research Synthesizer

A local-first multi-agent research assistant. Given a research question, a small team of agents (Planner, Search, Reader, Synthesizer, Coverage Critic, Faithfulness Critic) plans sub-questions, searches the web + arXiv, reads and extracts cited notes, synthesizes a Markdown report, and iterates if the critics find gaps.

Built without an agent framework — just the OpenAI Python SDK pointed at a local **vLLM** OpenAI-compatible endpoint.

## Features

- 6 specialized agents coordinated by a small async orchestrator (max 3 iterations).
- Structured `claim + quote + confidence` notes per source → inline `[S<id>]` citations in the report.
- Dual critics: **Coverage** (did we answer every sub-question?) + **Faithfulness** (does every claim trace back to a note?).
- Live agent trace via Server-Sent Events, rendered in a minimal HTML/JS UI.
- Search via **Tavily** (web) + **arXiv** (papers, auto-converted to PDF and parsed).
- Designed for a 12 GB VRAM laptop (RTX 5070 Ti) running Qwen2.5-7B-Instruct-AWQ.

## Architecture

```
User -> FastAPI /research (SSE)
         |
         v
   Orchestrator <----> Shared State (pydantic)
         |
   Planner -> Search -> Reader(s) -> Synthesizer -> Coverage Critic + Faithfulness Critic
                                                              |
                                                  (re-plan on gaps, max 3 loops)
```

## Project layout

```
backend/
  app.py              FastAPI app + SSE endpoint
  orchestrator.py     Main loop, emits agent events
  state.py            Pydantic State / SubQuestion / Source / Note / Critique
  llm.py              Async OpenAI client (vLLM, supports guided_json)
  config.py           Env-driven settings
  events.py           Typed SSE event model
  __main__.py         CLI smoke runner
  agents/             planner, search, reader, synthesizer, critic_coverage, critic_faith
  tools/              search_tavily, search_arxiv, fetch (httpx + trafilatura + pypdf)
  prompts/            One markdown system prompt per LLM agent
frontend/
  index.html, app.js, styles.css   Minimal SPA with live agent timeline
run_vllm.sh           Reference launch command for vLLM in WSL2
requirements.txt
.env.example
```

## Setup

### 1. Install Python deps (Windows host or WSL)

```bash
pip install -r requirements.txt
```

### 2. Start vLLM (inside WSL2)

vLLM is Linux-only, so run it inside WSL2 on your Windows laptop.

```bash
# inside WSL2, after `pip install vllm`
bash run_vllm.sh
```

This serves an OpenAI-compatible API on `http://localhost:8000/v1` with `Qwen/Qwen2.5-7B-Instruct-AWQ`. Override via env:

```bash
VLLM_MODEL="Qwen/Qwen2.5-14B-Instruct-AWQ" VLLM_MAX_CTX=8192 bash run_vllm.sh
```

> If `run_vllm.sh` complains about `$'\r': command not found`, normalize line endings: `sed -i 's/\r$//' run_vllm.sh`.

### 3. Configure environment

```bash
cp .env.example .env
```

Edit `.env`:

| Variable | Purpose |
|---|---|
| `VLLM_BASE_URL` | `http://localhost:8000/v1` (default) |
| `VLLM_MODEL`    | Model id served by vLLM |
| `TAVILY_API_KEY`| Get a free key at https://tavily.com |
| `MAX_ITERATIONS`| Plan→Synth→Critic loops (default 3) |
| `MAX_SOURCES_PER_SUBQ` | Sources read per sub-question (default 4) |
| `READER_CONCURRENCY`   | Parallel Reader LLM calls (default 2) |

## Running

### Web UI

```bash
uvicorn backend.app:app --reload --port 8080
```

Open <http://localhost:8080> and ask a question. The left pane shows the live agent timeline; the right pane renders the final Markdown report with inline citations and a Sources list.

### CLI

```bash
python -m backend "Compare PPO vs GRPO for LLM RLHF and summarize key trade-offs."
```

Streams agent events to stdout and prints the final report.

### Health check

```bash
curl http://localhost:8080/health
```

## How the agents work

- **Planner** — Decomposes the question into 3–6 sub-questions, each with 1–2 web search queries. On a re-plan, only generates sub-questions for gaps reported by the Coverage Critic.
- **Search** — Pure I/O (no LLM). Runs Tavily + arXiv concurrently per query and deduplicates by URL.
- **Reader** — Fetches each source (httpx + trafilatura for HTML, pypdf for arXiv PDFs), chunks long text, and asks the LLM to extract atomic `{claim, quote, confidence}` notes tied to a sub-question. Concurrency capped to respect single-GPU serialization.
- **Synthesizer** — Writes a Markdown report from the notes only. Every claim must carry an inline `[S<source_id>]` citation. Fed prior Faithfulness issues so it self-corrects on re-runs.
- **Coverage Critic** — Flags sub-questions the draft didn't address and proposes sharper follow-up sub-questions for the Planner.
- **Faithfulness Critic** — Detects factual statements in the draft not supported by any note.

If both critics pass (or no new gaps are produced), the run finishes early; otherwise the orchestrator re-plans and loops, up to `MAX_ITERATIONS`.

## Recommended models for 12 GB VRAM

| Model | Notes |
|---|---|
| `Qwen/Qwen2.5-7B-Instruct-AWQ` (default) | Best JSON reliability; fits ~16k ctx comfortably. |
| `Qwen/Qwen2.5-14B-Instruct-AWQ` | Higher quality; drop ctx to ~6–8k. |
| `meta-llama/Llama-3.1-8B-Instruct` (AWQ) | Solid generalist alternative. |

## Troubleshooting

- **`run_vllm.sh: $'\r': command not found`** — CRLF line endings. Fix with `sed -i 's/\r$//' run_vllm.sh` in WSL.
- **Empty report / no sources** — Check `/health` shows `tavily_configured: true` and that vLLM is reachable at `VLLM_BASE_URL`.
- **JSON parsing errors from Reader/Critic** — vLLM `guided_json` requires a recent vLLM build. The client falls back to plain `response_format=json_object`, which works but is less strict.
- **OOM on GPU** — Lower `--max-model-len` in `run_vllm.sh` or switch to the 7B model.

## License

Personal project. Use freely.
