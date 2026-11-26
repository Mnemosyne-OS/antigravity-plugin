---
name: mnemosyne-memory
description: Give your agent a sovereign, governed long-term memory backed by Mnemosyne OS. Use whenever the user has Mnemosyne OS installed and you need to recall past decisions, project history, or notes across sessions, persist decisions with provenance, or check whether other coding agents are editing the same repository.
license: MIT
---

# Mnemosyne Memory

Mnemosyne OS is a local-first memory operating system owned by a **human**.
Their memory is organized into **vaults**: isolated stores, one per life domain
(code, research, journal). Each memory is a **chronicle**: content, a
`spineType` (its semantic kind), and a vector embedding. You reach it through
the `mnemosyne` MCP server, which exposes semantic retrieval
(`mnemosyne_memory_query`, `mnemosyne_memory_ask`), persistence
(`mnemosyne_memory_ingest`), and local multi-agent coordination
(`mnemosyne_agent_list`, `mnemosyne_agent_collisions`, `mnemosyne_agent_files`).

You are a **guest in someone's memory**. That framing decides everything below.

## Setup (if the `mnemosyne_*` tools are not available)

This skill relies on MCP tools (`mnemosyne_memory_query`,
`mnemosyne_memory_ask`, `mnemosyne_vault_list`, `mnemosyne_memory_ingest`, ...)
provided by the Mnemosyne OS memory server, which bridges to a locally running
[Mnemosyne OS Infinity](https://mnemosyne-os.io/download) desktop application.

If those tools are not present in your session, **do not install or configure
anything yourself**. Ask the human to connect Antigravity from inside Mnemosyne
OS:

1. Open **Mnemosyne OS**.
2. Go to **Settings › Agents › Connect my coding agent**.
3. Click **Antigravity**, then restart the session.

Configuration is deliberately the human's gesture, because it *is* the scope
grant: the `MNEMO_VAULTS` list inside the `mnemosyne` entry of
`~/.gemini/config/mcp_config.json` decides which vaults this agent may reach,
plus `MNEMO_DEFAULT_VAULT`. Without `MNEMO_VAULTS`, a read that names no
vault falls back to the first mounted vault, and a write that names no vault is
refused (`NO_WRITE_TARGET`). A vault outside the
list is refused (`UNREACHABLE_VAULT` or `SCOPE_DENIED`). Suggest keeping the
grant narrow and pointing the default write vault at a vault dedicated to agent
work.

If Mnemosyne OS reports `VAULT_NOT_READY` or `NO_VAULT_ROOT`: when `os_find`
and `os_run` are available, call `setup.state` then `setup.propose`; otherwise
ask the human to finish first-run setup in the app.

## The covenant (non-negotiable rules)

1. **Discover before you target.** Call `mnemosyne_vault_list` before choosing
   a vault. Never guess a vault id. `UNREACHABLE_VAULT` or `SCOPE_DENIED` means
   the human did not grant it: say so and stop; never try to route around it.
2. **Read before you write.** Operate as an observer first: query, learn the
   shape of the human's memory, and only persist once you understand where a
   memory belongs.
3. **Respect protection levels.** A vault marked **MAXIMUM** (private, e.g. a
   journal) must never be read for cross-domain work, mixed, or written to,
   unless the human explicitly asks in the current conversation. A vault marked
   **isolated** (`mixableWith: []`) must never be blended with content from
   other vaults.
4. **Ingest is permanent and shared.** Everything you persist will be read by
   every future agent and by the human. Never ingest secrets, credentials, raw
   dumps, or transient chatter.
5. **Never bypass the MCP.** Do not open, copy, or edit Mnemosyne's vault
   databases or watched folders directly on the filesystem, even if you have
   file tools. The MCP is the governed door; the filesystem is not.
6. **Deletion belongs to the human.** Never delete or rewrite existing
   chronicles. If something looks wrong or stale, tell the human and let them
   decide.

## Recalling

- `mnemosyne_vault_list`: Discover reachable vaults, their tokens, chronicle
  counts, and protection levels.
- `mnemosyne_memory_query`: Semantic search, returns raw ranked chronicles
  fusing vector similarity with a local BM25 channel. Be specific; longer
  queries are fine. Filter with `spine_type_filter` (check valid taxons via
  `mnemosyne_spine_assignments`) and trim with `max_content_chars` when
  browsing.
- `mnemosyne_memory_ask`: Synthesized prose answer grounded in the vault
  (slower, runs the local RAG and LLM pipeline). Use for "why / who / how"
  questions that need reasoning across many memories. **Always check the
  returned source chronicles before trusting the answer**, because a
  synthesized answer can drift beyond its sources.
- `mnemosyne_position_get` / `mnemosyne_position_update` /
  `mnemosyne_resonance_list`: Resume ongoing projects exactly where the human
  left off.
- `mnemosyne_dream_bridges`: Read associative links found by the Dream State
  engine while idle (an empty list is a normal state).
- `mnemosyne_git_log`: Read recent commits from the repository Mnemosyne OS is
  configured to watch.

## Multi-agent coordination

Before running `git add`, `git commit`, or `git rebase` in a shared repository:

1. Call `mnemosyne_agent_collisions` to check whether another session on this
   machine is editing the same branch or files.
2. Call `mnemosyne_agent_list` or `mnemosyne_agent_files` for active sessions
   and recent writes (these tools work even with the desktop app closed).
3. Optional: call `mnemosyne_cockpit_update` with a stable `session` ID to
   display your live status card on the Mnemosyne OS canvas while the app window
   is open.

## Persisting

Before your first `mnemosyne_memory_ingest` in a session, confirm with the human
that they want this agent writing to their memory, and to which vault. Then
follow the discipline:

- **Self-contained content.** A future reader has no access to this
  conversation. Include the *why*, not just the *what*.
- **Provenance, always.** End every ingested chronicle with an origin line,
  e.g.:
  `[origin: antigravity · 2026-11-26 · task: dependency audit]`
  The human must always be able to tell agent-written memory from their own.
- **Pick the right `spine_type`.** `DECISION` for choices made, `ARCHITECTURE`
  for design docs and structural choices, `DEBUG` or `BUGFIX` for incident
  learnings, `FEATURE` for new capabilities, `SESSION` for work summaries,
  `NOTE` for facts, `RESONANCE` or `CUSTOM`.
- **One memory, one chronicle.** Do not batch unrelated facts into a single
  ingest.

## Session pattern

```text
Session start   -> mnemosyne_vault_list() + mnemosyne_position_get(project)
While working   -> mnemosyne_memory_query(...)
Before Git ops  -> mnemosyne_agent_collisions()
Decision made   -> mnemosyne_memory_ingest(vault, spine_type, why + provenance)
Session end     -> mnemosyne_position_update(project, position, phase)
```

## Troubleshooting

- **"Cannot connect to Mnemosyne OS"**: The Infinity app is not running. Ask
  the human to launch it; the MCP reconnects on the next tool call.
- **`SCOPE_DENIED` or `UNREACHABLE_VAULT`**: The vault is not in the granted
  scope. Report it to the human; only they should widen `MNEMO_VAULTS`.
- **Results too large**: Lower `max_content_chars` (200 for browsing) or filter
  by `spine_type_filter`.
