# deep_research_bot

> **Status:** stub — design brief only, no implementation.

## Purpose

On-demand multi-source research reports for the lab. A user types a Slack slash command; a research agent combines web search, literature search (PubMed, OpenAlex, arXiv, bioRxiv, Semantic Scholar), and local-LLM reasoning to produce a comprehensive `.md` + `.pdf` report. Reports land in a lab-central knowledge store that is searchable via `/search` and (eventually) cross-links related prior reports.

## Interaction model

Slack slash command:

```
/deep_research <workflow_name> <prompt> [starting_contexts]
```

A Slack listener (Socket Mode) accepts the command, validates it, writes a job spec to disk, dispatches the heavy work to whichever execution backend is configured, and immediately responds in Slack with "started, will post when done." When the work finishes, the listener posts the rendered report back into the originating thread.

The dispatch boundary between "Slack ack" and "heavy compute" is the platform abstraction. Locally that's a subprocess; on HPC that's an `sbatch` submission; on a cloud VM that's a worker container.

## Planned stack (subject to revision)

- **Orchestration:** [LangGraph](https://github.com/langchain-ai/langgraph) state machine for the research loop. Reasoning-action loop traces back to ReAct (Yao et al., arXiv:2210.03629).
- **LLM access:** [LiteLLM](https://github.com/BerriAI/litellm) for unified provider API. Default to local Ollama; allow remote-API fallback via env (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`).
- **Web search:** [Tavily](https://tavily.com/) (built for AI agents) or basic search via web-fetch as a fallback.
- **Academic search:** PubMed E-utilities, arXiv API, bioRxiv API, OpenAlex, Semantic Scholar.
- **Page reading:** [Crawl4AI](https://github.com/unclecode/crawl4ai) (self-hosted) or `httpx` + `beautifulsoup4` for simple cases.
- **Knowledge store:** an Obsidian vault (plain Markdown + YAML frontmatter + wikilinks) exposed via MCP, plus a BM25 + embedding index. STORM (Shao et al., arXiv:2402.14207) and Microsoft GraphRAG (Edge et al., arXiv:2404.16130) are the prior-art anchors.
- **Prompt expansion:** seed → expand → refine → validate. The DETAIL framework's 23–47 percentage-point lever for detailed prompts is the motivation; OpenAI's Deep Research API uses an analogous prompt-rewrite pass before research.

## Deployment options

See `automation_building_blocks/deployment_recipes/`:

- **`local_dev.md`** — laptop or interactive HPC session for development.
- **`hpc_cron_sbatch.md`** — heavy compute step on HPC behind `sbatch`. The Slack listener does NOT belong here; it is long-running and internet-facing.
- **`systemd_timer.md`** — placeholder; likely the long-term home for the listener once a VM exists.
- **`cloud_vm.md`** — placeholder.

Most likely production shape: Slack listener on a small VM or a developer's machine; heavy LangGraph runs dispatched to HPC via `sbatch`.

## Configuration

See `.env.example`. Required:

- `SLACK_BOT_TOKEN`, `SLACK_APP_TOKEN`, `SLACK_CHANNEL_ID`
- `OLLAMA_BASE_URL` (default `http://localhost:11434`)
- `LAB_AI_DATA_DIR` (default `./data`) — knowledge store root
- `LAB_AI_LOG_DIR` (default `./logs`)

Optional:

- `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` — remote-LLM fallbacks
- `TAVILY_API_KEY` — web search
- `NCBI_API_KEY`, `CONTACT_MAILTO` — polite-pool literature access

## Open questions

- Report visibility: lab-internal only, or some reports public?
- Metadata schema: how to version `(initial_prompt, expanded_prompt, tool_call_trace, final_report)` together so a report can be re-run with provenance.
- Freshness/staleness: when does a report get marked stale? On reference-paper update? On time? Manual only?
- Rate limiting: per-user, per-channel, or global?
- Cost tracking: when remote APIs are mixed in, how do we account costs back to the requesting user?
- Knowledge-store tech choice: pure Obsidian (plain files, simple), Neo4j with native vector index (richer cross-document reasoning, more ops cost), or a hybrid?

## Anchor citations

Use sparingly when the planned stack section is fleshed out:

- Yao et al. (2023). ReAct. arXiv:2210.03629.
- Mialon et al. (2023). GAIA. arXiv:2311.12983.
- Shao et al. (2024). STORM. arXiv:2402.14207.
- Khattab et al. (2024). DSPy. arXiv:2310.03714.
- Edge et al. (2024). Microsoft GraphRAG. arXiv:2404.16130.
- Anthropic (2024). Contextual Retrieval. anthropic.com/news/contextual-retrieval.

## Next steps

1. Decide knowledge-store backend (Obsidian-only vs. Obsidian + Neo4j).
2. Sketch the LangGraph state machine in `docs/diagrams/`.
3. Stand up a minimal end-to-end path: Slack listener → file dispatch → fixed-prompt LangGraph run → Slack reply.
4. Bring in seed-expand-refine prompt expansion.
5. Wire the knowledge store and `/search`.
