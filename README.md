# sijba-claude-headless-plugin

Claude Code in headless print mode for sijba — a `kind: git` catalog plugin for
sijba-agent-controller, but runnable on its own too. Same shape as
sijba-cursor-plugin: one `claude -p` per turn, chained with `--resume`, streamed
back to sijba (`--output-format stream-json --include-partial-messages`).

No tmux, no TUI, no long-lived process. Compared to sijba-claude-channel-plugin
(interactive claude in tmux): simpler and lighter, but nobody can approve
anything mid-turn — what the permission mode doesn't allow is denied and listed
under the reply.

## Quick start

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install websockets

export SIJBA_URL=https://<account>.sijba.eu
export SIJBA_TOKEN=your-token-here
export PROJECT_NAME=my-project
export WORK_DIR=/path/to/my-project
export REGISTRY_FILE=/path/to/registry.json   # shared with the controller, for /archive and /pause

python main.py
```

Needs `claude` logged in (claude.ai subscription or API key) on the host.

| Env | Default | |
|---|---|---|
| `CLAUDE_CMD` | `claude` | absolute path under the controller (systemd PATH usually lacks `~/.local/bin`) |
| `CLAUDE_ARGS` | | extra args for every call |
| `CLAUDE_MODEL` | claude's own | catalog-wide `--model`; per project: `/model` |
| `CLAUDE_PERMISSION_MODE` | `auto` | catalog-wide `--permission-mode`; per project: `/mode` |
| `CLAUDE_TIMEOUT` | `1800` | max seconds per turn |

## Usage in sijba

Registers one channel, `claude-headless:<PROJECT_NAME>`, triggered by `@<PROJECT_NAME>`:

```
@my-project fix the failing test in api.py
```

The reply streams in; tool calls show up as `_[Bash: npm test]_` lines,
claude's own notices (e.g. a safeguard trip) as `⚠️ ...`.

In-channel commands (handled locally, never reach claude):

- `/archive` / `/pause` — set the project's status in `REGISTRY_FILE`, exit 90 / 91.
- `/reset` — forget the session id; the next turn starts a fresh conversation.
- `/session [id]` — show the conversation this project continues, or continue another one (a `claude`
  session id). The id is kept in `WORK_DIR/.claude-headless.json`, so the conversation survives a restart of
  the plugin; `/reset` and a failed resume clear it.
- `/kill` — abort the running turn (incl. the shell commands claude started), then reset.
  Handled immediately, not queued behind the running turn.
- `/model [name]` — one command for everything:
  - `/model` — current model + the models this account can use (asked from claude itself, no cost)
  - `/model sonnet` — sets it if exactly one model matches, otherwise lists the matches
  - `/model claude-opus*` — a pattern (`*`, `?`) only lists, never sets
  - `/model default` — back to the default. Stored in `WORK_DIR/.claude-headless.json`.
- `/mode [name]` — show / set the permission mode: `acceptEdits`, `auto`,
  `bypassPermissions`, `manual`, `dontAsk`, `plan`.
- `/log [n]` — last `n` (default 10) log lines.

## Which model answered

Every turn logs `requested=<model> served=<model> models=<all used>` (see `/log`).
`served` is the model of the last assistant message, i.e. the one that wrote the
answer. When it differs from the requested one, or claude reports a switch
(`system/model_fallback`, `model_refusal_fallback`, `model_consent_fallback`,
e.g. after a safeguard refusal), the reply gets a footer:

```
⚠️ answered by claude-opus-4-8 (requested: claude-opus-5-5 → fallback)
```

No footer on a normal turn. `/model` also shows `Last turn answered by: …`, and the
channel's `model` metadata is the served model. Several models in `modelUsage`
alone don't count as a fallback (claude uses a small model internally, e.g. WebFetch).

## Permissions

`claude -p` can't ask. Tool calls the mode doesn't allow are denied, claude is
told so, and the reply ends with

```
⛔ Not allowed in permission mode `manual` (nobody can approve in -p mode):
- Bash: touch made.txt
```

Allow them per project in `.claude/settings.json` (`permissions.allow`), or
switch the mode with `/mode`.

## Security

- `SIJBA_TOKEN`, `SIJBA_URL` and `REGISTRY_FILE` are stripped from claude's
  environment (and so from every shell command it runs).
- The token is not written to the log (`/log` sends log lines to the chat).

## Managed by the controller

```
catalog add claude-headless --git <repo url>
```

The controller clones this repo into its own `_plugins/claude-headless/`, then runs
`main.py` with `SIJBA_URL`/`SIJBA_TOKEN`/`PROJECT_NAME`/`WORK_DIR`/`REGISTRY_FILE`
set for whichever project it's supervising.

## Showing images

The agent marks images it wants the user to see; the plugin uploads exactly those files to Core
(`POST /api/upload`) and sends only their ids with the reply. The app fetches the picture itself when it
needs it (message metadata never contains image data).

- a `sijba-attach` block, one path per line:

  ````
  ```sijba-attach
  path/to/image.png
  ```
  ````
- or a markdown image with a local path: `![caption](path/to/image.png)` (markdown images inside code are examples and are not sent)

Only png/jpg/gif/webp files inside `WORK_DIR` (symlinks resolved), up to 20 MB, at most 6 per reply;
URLs and paths outside the project folder are ignored. The marker is removed from the visible text.
A fresh Claude session (first turn, or after `/reset`) gets a short hint about this in front of its first prompt (`SESSION_HINT`).
