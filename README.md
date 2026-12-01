# frontier_cli_collaboration

A [Claude Code](https://claude.com/claude-code) skill that gives Claude frontier-model collaborators, driven through their own agent CLIs:

- **OpenAI Codex CLI** (`codex`): GPT-6.2 Sol for everyday work, GPT-6.2 Astra (frontier) for the hardest questions
- **Google Antigravity CLI** (`agy`): Gemini 4 Hydrogen for everyday work, Gemini 4 Neon (frontier) for the hardest questions, and Gemini 4 Carbon (the most capable, used only when you ask for it)

Each agent is its own conversation per project. Everyday questions go to the everyday pair (Sol and Hydrogen); the hardest and most consequential ones to the frontier pair (Astra and Neon); a major decision can use all of them at once. Carbon is never chosen automatically: the script refuses it unless the call carries `-AsRequested`, which Claude passes only when you asked for carbon by name.

Claude stays the main agent: it owns the code, decides and integrates. The collaborators read the repository on their own, so no human has to relay context between models. They give **independent perspectives**, so the human-plus-Claude pair does not settle into a local optimum: independent approaches before committing, red-teaming of plans and results, and experiments delegated to run in parallel.

## Collaborators

| Name | Default model | Role | Can | Writes |
|---|---|---|---|---|
| `codex` | `gpt-6.2-astra`, high | Frontier: hard reviews, critique, design alternatives, red-teaming | Read and search the repo, run commands, network and web search | Only `.claude/collab/work/` (sandbox) |
| `codex-run` | `gpt-6.2-sol`, high | Everyday: experiments, reproductions, checks, analysis, routine review. Faster and cheaper. | Same | Same |
| `hydrogen` | `gemini-4-hydrogen`, xhigh | Everyday: method critique, theory, experiment design, plan and document review. Large shared quota. | Read and search the repo, run Python and commands, web search, fetch pages, subagents | Only `.claude/collab/work/` (by instruction; guards and a git check as backstop) |
| `neon` | `gemini-4-neon`, medium | Frontier opinions: the default Google frontier agent, on the shared Gemini pool. | Same as `hydrogen` | Same as `hydrogen` |
| `carbon` | `gemini-4-carbon`, high | The most capable Google model. Runs only with `-AsRequested` (you asked for it by name). Shared Gemini pool. | Same as `hydrogen` | Same as `hydrogen` |

None of the collaborators edits the main code; that is Claude's domain, which avoids concurrent edits. Code proposals arrive as patch files that Claude reviews. Each name is **its own persistent conversation per project**, with a fixed model and effort: switching inside a conversation would invalidate the provider's prompt cache.

## Features

- **Persistent sessions** per project (`<root>/.claude/collab/sessions.json`), resumed by explicit id and shared by every Claude session in that project. `-Thread <name>` opens a separate conversation (with its own lock) for a distinct workstream, for a second independent opinion, or when another session is using the shared one. `-Status` shows each conversation's last request and whether it is busy, so Claude can choose.
- **Full agents, clear limits.** A top-level preamble is injected into every call. It tells each collaborator what it can do (read, search, run code, use the web) and what it must not do: change the repository (it writes only in `.claude/collab/work/`), delete files, run state-changing git, or install packages. It also tells them to check facts against primary sources rather than trust Claude's summary, to treat the owner's direction as binding, and to offer constructive alternatives as well as critique. In testing, the agents refused requests that broke these limits on their own.
- **Backstops.** Codex runs in the `workspace-write` sandbox with its workspace set to `.claude/collab/work/`. For agy, the script writes `PreToolUse` hooks into the workspace before each call: its file tools may write only inside the workspace, and shell commands that delete files, change git state or install packages are blocked (the hooks fail closed and also cover agy's subagents). For every agent, the script snapshots the working tree as a git tree object before the call (in a temporary index; your index, branches and stash are untouched) and reports any change after it, with a restore command. An optional `-Yolo` (for `codex-run` only) removes the Codex sandbox for one call, for the rare check the sandbox blocks.
- **Quota-aware.** Reads quotas before calls (`agy -p /usage` is free; Codex limits come from its session logs). Neon, Carbon and Hydrogen draw on the shared Gemini pool; at 10% weekly left they are reserved for major decisions (`-Major`).
- **Robust.** Hard timeout with process-tree kill (default 45 min); retries for capacity errors only; clear exit codes; one call per conversation at a time (lock). Claude is told to carry on alone whenever a collaborator fails.
- **Reports saved.** Every answer is written to `.claude/collab/reports/`, so results survive Claude's own context compaction. `.claude/collab/` git-ignores itself.

## Requirements

- Windows with **PowerShell 7** (`pwsh`). agy is expected at `%LOCALAPPDATA%\agy\bin\agy.exe`. Porting to macOS/Linux means changing that path and the shell.
- `codex` on `PATH`, logged in; `agy` installed, logged in; Claude Code; Python (used by the agy guard hooks).
- Git, for the before-and-after repository check (projects that are not git repositories get the guards but no check).
- Tested with codex-cli 0.169.1 and agy 1.5.21. Both CLIs change quickly; see [CHANGELOG.md](CHANGELOG.md).

### Windows: let the Codex sandbox run your Python

The Codex Windows sandbox (`elevated`) runs commands as members of the local group `CodexSandboxUsers`, which cannot read `%LOCALAPPDATA%` by default. If your Python lives there (e.g. Anaconda), grant read/execute (not write) once. It can take a long time on a large install:

```powershell
icacls "$env:LOCALAPPDATA\anaconda3" /grant "CodexSandboxUsers:(OI)(CI)RX" /T /C /Q
```

## Install

```powershell
git clone https://github.com/ysyysy115/frontier_cli_collaboration "$HOME\.claude\skills\advisors"
```

Restart Claude Code or open a new session. Claude uses the skill on its own at the right moments (see `SKILL.md`), or when you ask ("ask codex", "ask hydrogen", "ask neon", "ask carbon", "get a second opinion").

## Configure

Find the model ids available to your account with `codex debug models` and `agy models`. Google models change fast, so the agy agents are one table in `scripts/advise.ps1` (`$GeminiAgents`, one row per agent: model, default effort, highest effort, quota reserve, and whether it needs an explicit request). Adding or swapping a model is one row, and every row's model, effort and reserve can be overridden as `COLLAB_<NAME>_MODEL` / `_EFFORT` / `_RESERVE` or `<name>Model` / `<name>Effort` / `<name>Reserve` in `config.json`. Settings resolve in this order: environment variable, then `config.json` (copy `config.example.json`; it is git-ignored), then the built-in default.

| Setting | Env var | `config.json` | Default |
|---|---|---|---|
| Codex opinion model | `COLLAB_CODEX_MODEL` | `codexModel` | `gpt-6.2-astra` |
| Codex task model | `COLLAB_CODEX_RUN_MODEL` | `codexRunModel` | `gpt-6.2-sol` |
| Codex task effort | `COLLAB_CODEX_RUN_EFFORT` | `codexRunEffort` | `high` |
| Neon model (no effort suffix) | `COLLAB_NEON_MODEL` | `neonModel` | `gemini-4-neon` |
| Neon effort (up to `xhigh`) | `COLLAB_NEON_EFFORT` | `neonEffort` | `medium` |
| Carbon model (no effort suffix) | `COLLAB_CARBON_MODEL` | `carbonModel` | `gemini-4-carbon` |
| Carbon effort (up to `high`) | `COLLAB_CARBON_EFFORT` | `carbonEffort` | `high` |
| Hydrogen model (no effort suffix) | `COLLAB_HYDROGEN_MODEL` | `hydrogenModel` | `gemini-4-hydrogen` |
| Hydrogen effort (up to `xhigh`) | `COLLAB_HYDROGEN_EFFORT` | `hydrogenEffort` | `xhigh` |
| Effort (codex) | `COLLAB_EFFORT` | `effort` | `high` |
| Shared Gemini pool reserve (one setting per agent) | `COLLAB_NEON_RESERVE` / `COLLAB_HYDROGEN_RESERVE` / `COLLAB_CARBON_RESERVE` | `neonReserve` / `hydrogenReserve` / `carbonReserve` | `0.10` |
| Codex network and web search | `COLLAB_CODEX_NETWORK` | `codexNetwork` | `true` |
| Keep your Codex hooks in advisor calls | `COLLAB_CODEX_HOOKS` | `codexHooks` | `false` (hooks that wrap commands, such as rtk's, break inside the Windows sandbox) |
| Timeout (minutes) | `COLLAB_TIMEOUT_MINUTES` | `timeoutMinutes` | `45` |
| Python (told to the agents; runs the agy guards) | `COLLAB_PYTHON` | `python` | `python` found on `PATH` |

The defaults are the models available to the author's accounts; yours may differ.

## Direct use

```powershell
# from inside a project
pwsh -NoProfile -File scripts/advise.ps1 -Agent codex     -PromptFile question.md
pwsh -NoProfile -File scripts/advise.ps1 -Agent codex-run -PromptFile task.md
pwsh -NoProfile -File scripts/advise.ps1 -Agent hydrogen  -PromptFile question.md [-Major]
pwsh -NoProfile -File scripts/advise.ps1 -Agent neon      -PromptFile question.md [-Major]
pwsh -NoProfile -File scripts/advise.ps1 -Agent carbon    -PromptFile question.md -AsRequested [-Major]   # only when you asked for carbon
pwsh -NoProfile -File scripts/advise.ps1 -Agent hydrogen -Thread revision-plan -PromptFile q.md   # separate conversation
pwsh -NoProfile -File scripts/advise.ps1 -Status                       # sessions, threads, busy, last request, quotas
pwsh -NoProfile -File scripts/advise.ps1 -Agent hydrogen -Compact      # compact an agy conversation
pwsh -NoProfile -File scripts/advise.ps1 -Agent codex -Reset           # forget a session (add -Thread for a thread)
```

Exit codes: `0` ok, `1` failed, `2` busy, `3` quota reserved, `4` carbon without `-AsRequested`, `124` timeout.

## Privacy and safety

- **Everything the collaborators read is sent to OpenAI or Google.** Do not use this on code or data you may not share with them, and keep secrets out of the repository.
- agy runs without an OS sandbox (its Windows terminal sandbox cannot read the user profile or start Python from `%LOCALAPPDATA%`), with every command allowed for the session. Its limits are the preamble, the guard hooks for high-risk actions, and the git check afterwards. A plain shell write into the repository is not blocked, only reported. Keep the hooks if you change the script.
- Do not rely on agy's plan mode for safety: in agy 1.5.9 it does not block file writes.
- With `-Yolo`, Codex runs unsandboxed; the write boundary is then the preamble plus the git check.
- Collaborator output is advice. Claude is instructed to verify claims and review patches before applying them.

## License

[MIT](LICENSE)
