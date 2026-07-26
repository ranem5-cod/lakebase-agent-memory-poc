# Lakebase Agent Memory POC

A travel-concierge agent with **durable memory** backed by [Databricks Lakebase](https://docs.databricks.com/) Postgres, in a single Databricks notebook.

The point of the POC: agent state that survives process death. Restart the Python kernel, re-run the setup cells, and the conversation history and learned user preferences are still there — because they live in Postgres, not in memory.

## What it demonstrates

| Concern | Implementation |
| --- | --- |
| **Short-term memory** | `agent.thread_turns` — per-session conversation turns, committed transactionally |
| **Long-term memory** | `agent.user_profiles` — a user profile the agent both reads *and* writes |
| **Tracing** | MLflow spans covering database reads, model invocation, and commits |
| **Credential rotation** | A `psycopg` connection subclass that mints a fresh 60-min Lakebase token per physical connection |

### Two-phase turn writes

`open_turn` commits the user's message *before* the model is called; `close_turn` attaches the reply afterwards. A model failure therefore leaves a visible orphaned turn (`agent_response IS NULL`) rather than silently discarding user input — which is what makes the table usable as a real checkpointer later.

## Setup

1. Open the Lakebase **Connect** dialog in your workspace and copy the host, database, Postgres role, and endpoint/instance identifiers into **Cell 2**. Don't guess these.
2. Set `LAKEBASE_MODE` to `"autoscaling"` or `"provisioned"` to match your Lakebase generation — they use different SDK calls. Free Edition projects are normally `"autoscaling"`. If the smoke test fails on authentication, try the other mode before debugging anything else.
3. On Databricks Free Edition, complete **LinkedIn verification** first. Without it, outbound internet is restricted to a small allowlist and anything calling an external API fails confusingly.
4. Run **Cell 5** to list your actual serving endpoints, then set `MODEL_ENDPOINT` in Cell 6 to one of them. A wrong endpoint name fails in a way that looks like an auth error.

All credentials in the notebook are placeholders. Nothing real is committed here.

## Dependencies

```
psycopg[binary,pool]
databricks-sdk>=0.89.0
databricks-langchain
mlflow
```

`psycopg` 3 rather than `psycopg2-binary` — the pooling and token-rotation pattern in the Databricks docs is written against it.

## Notebook layout

| Cell | Purpose |
| --- | --- |
| 1–2 | Install deps, configure credentials, open the connection pool (with smoke test) |
| 3 | Postgres DDL — must run through the pool, not a `%sql` cell |
| 4 | Memory accessors: `fetch_long_term_memory`, `fetch_short_term_history`, `open_turn`, `close_turn`, `upsert_profile` |
| 5–6 | Pick a serving endpoint; build the agent |
| 7 | Interactive test — the second prompt requires recalling both the prior turn and a profile note, neither of which is in the prompt text |
| 8 | Verify persistence; count failed turns |
| 9 | Agent-written memory (the write path) |
| 10 | Teardown |

## Scope note

This proves durable agent state on Postgres. Swap the connection string for any managed Postgres and it still works — so it does **not** yet justify Lakebase specifically. The capabilities with no cheap substitute, and where this goes next:

1. **Branching** — fork the database, let the agent run destructive writes against the branch, diff against main, then merge or discard. This is the "how do you let an agent touch a database safely" problem, and it's hard to demo anywhere else.
2. **pgvector retrieval** — replace the primary-key profile lookup with real embedding search over rows written seconds ago; freshness a nightly-rebuilt index can't match.
3. **Lakehouse sync** — join `agent.thread_turns` against Unity Catalog tables to analyze agent behaviour under the same governance as the rest of your data.

Also worth confirming before building further: Databricks Free Edition is explicitly **not for commercial use**. Fine for learning and portfolio work; not a dev environment for anything you intend to sell.
