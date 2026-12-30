# Ray

I build backend systems for AI tools, focused on durable execution, failure recovery, and evaluation.

I care about evidence that someone else can check: runnable examples, explicit failure boundaries, regression tests, and design decisions with their tradeoffs.

## Upstream fixes

13 merged fixes across 8 open-source AI projects.

| Pull request | Fix |
|---|---|
| [github/spec-kit#5065](https://github.com/github/spec-kit/pull/5065) | Pass the Junie dispatch prompt via `--task`. |
| [github/spec-kit#5043](https://github.com/github/spec-kit/pull/5043) | Map Pi JSON dispatch to `--mode json`. |
| [github/spec-kit#5031](https://github.com/github/spec-kit/pull/5031) | Map Kimi Code JSON dispatch to `--output-format stream-json`. |
| [crewAIInc/crewAI#8300](https://github.com/crewAIInc/crewAI/pull/8300) | Pass every MCP tool result content block to the agent. |
| [crewAIInc/crewAI#7506](https://github.com/crewAIInc/crewAI/pull/7506) | Route `.txt` URLs through the existing safe URL fetcher instead of checking them as local paths. |
| [CopilotKit/CopilotKit#7185](https://github.com/CopilotKit/CopilotKit/pull/7185) | Await results from async callable action handlers in the Python SDK. |
| [PrefectHQ/fastmcp#5140](https://github.com/PrefectHQ/fastmcp/pull/5140) | Percent-encode data-backed file names so reserved characters no longer change the resource URI. |
| [promptfoo/promptfoo#10955](https://github.com/promptfoo/promptfoo/pull/10955) | Reject webhook results without a boolean `pass`, so an empty `{}` response no longer passes. |
| [HKUDS/LightRAG#3979](https://github.com/HKUDS/LightRAG/pull/3979) | Keep token-sized segments when the recursive chunker meets no-op separators. |
| [agno-agi/agno#11229](https://github.com/agno-agi/agno/pull/11229) | Keep Chinese text readable in `BaiduSearchTools` output. |
| [agno-agi/agno#10213](https://github.com/agno-agi/agno/pull/10213) | Continue sitemap discovery after truncated or corrupt `.xml.gz` data. |
| [agno-agi/agno#10203](https://github.com/agno-agi/agno/pull/10203) | Accept already-decoded text streams in `TextReader`, which previously returned no documents. |
| [HKUDS/nanobot#5793](https://github.com/HKUDS/nanobot/pull/5793) | Apply recursive `list_dir` ignore rules only below the listed root. |

In review: [crewAI#8933](https://github.com/crewAIInc/crewAI/pull/8933), [crewAI#8430](https://github.com/crewAIInc/crewAI/pull/8430), [agno#11230](https://github.com/agno-agi/agno/pull/11230), [ART#908](https://github.com/OpenPipe/ART/pull/908), [deepeval#3301](https://github.com/confident-ai/deepeval/pull/3301), [deepeval#3302](https://github.com/confident-ai/deepeval/pull/3302).

Minimal reproductions for my bug reports live in [oss-reproductions](https://github.com/RaycarlLei/oss-reproductions).

## Selected engineering

| Project | What it is |
|---|---|
| [tool-journal](https://github.com/RaycarlLei/tool-journal) | An open-source TypeScript and SQLite journal that helps AI tools recover safely after a crash. Start with the [failure contract](https://github.com/RaycarlLei/tool-journal/blob/v0.3.1/docs/contract.md) or the [LangGraph recovery example](https://github.com/RaycarlLei/tool-journal/tree/v0.3.1/integrations/langgraph). |
| [WordAI Community](https://github.com/RaycarlLei/WordAI) | Offline vocabulary learning in Flutter and SQLite. See [how review progress is stored](https://github.com/RaycarlLei/WordAI/blob/v0.1.4/docs/persisted-review.md). |

tool-journal tracks what happened when an action may have succeeded but its confirmation was lost, and works with downstream idempotency to avoid repeating the effect. The [experiments](https://github.com/RaycarlLei/tool-journal/blob/v0.3.1/docs/experiments.md) and [retry window docs](https://github.com/RaycarlLei/tool-journal/blob/v0.3.1/docs/retry-admission.md) cover how it works and where its limits are.
