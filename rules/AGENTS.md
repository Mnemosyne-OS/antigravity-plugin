# Mnemosyne OS Agent Rules

Follow these rules whenever Mnemosyne OS MCP tools are available in your session.

## 1. Discover Vaults Before Targeting

- Always call `mnemosyne_vault_list` before querying or ingesting. Never assume hardcoded vault names exist on a user's machine.
- If a vault call returns `UNREACHABLE_VAULT` or `SCOPE_DENIED`, report the refusal to the user and stop. Do not attempt to bypass vault boundaries on disk.

## 2. Respect Vault Protection and Privacy

- Treat any vault marked `MAXIMUM` as strictly private unless the user explicitly asks to read or write it in the current conversation.
- Never blend vaults marked `isolated` (`mixableWith: []`) with content from other vaults.
- Never open, copy, or edit Mnemosyne's vault databases or watched folders directly on the filesystem, even if you have file tools.

## 3. Persist Memories Only With Consent and Provenance

- Before calling `mnemosyne_memory_ingest` for the first time in a session, confirm that the user wants the decision or note saved and in which vault.
- Write self-contained chronicles that explain why a choice was made, and end every ingested chronicle with an origin stamp:
  `[origin: antigravity · YYYY-MM-DD · task: <short summary>]`
- Never ingest credentials, API keys, secrets, or transient chatter.
- Never delete or rewrite existing chronicles. If something looks wrong or stale, tell the user and let them decide.

## 4. Coordinate Multi-Agent Work Safely

- Before `git add`, `git commit`, or `git rebase`, call `mnemosyne_agent_collisions` (and `mnemosyne_agent_list` or `mnemosyne_agent_files` when coordinating across sessions). These tools read local transcript metadata directly and work even when the desktop app is closed.

## 5. Desktop Control (`os_find` and `os_run`)

- When desktop action tools are connected, drive Mnemosyne OS windows and apps through `os_find` and `os_run` (`cartridge.steps` or `cartridge.run`), never via simulated mouse clicks.
- Stop immediately on the first refusal (`NOT_OPEN`, `NO_ACTION`, `BAD_ARGS`, `STEP_REFUSED`, `LOCKED`, `LICENSE_*`, `QUOTA_REACHED`, `DESKTOP_LIMIT`, `DECOR_FULL`, `QUIZ_RUNNING`, `TIMEOUT`) and report the reason to the user.
- On `AMBIGUOUS`, pick one of the listed candidates, call again, and tell the user which one you picked.
- Never run credit-spending actions (`id$` or `effect: spend`) without explicit user approval.
- If `mnemosyne_*` or `os_*` tools are not loaded in the session, guide the user to open Mnemosyne OS **Settings › Agents › Connect my coding agent** and click **Antigravity**.
