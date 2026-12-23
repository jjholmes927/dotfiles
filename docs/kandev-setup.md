# Kandev setup

See the [agent setup map](agent-setup.md) for packages, adapters and provenance,
and the [shared lifecycle contract](operator-workflow.md#shared-lifecycle-contract)
for stage inputs, permissions, handoffs and completion evidence. This guide
describes the installed scripts; watch configuration can select an existing agent profile globally or per watch.
The opt-in pilot below uses explicit completion signals; existing routing stays unchanged.

**TL;DR.** Kandev is the control plane that picks READY Linear tickets up and runs `/e2e` on them in a lane worktree. Install is two commands on any machine: put the Linear key in the Keychain, run `kandev/install.sh`. Everything else is idempotent and driven by `~/.config/kandev-fleet.json`. Background and evidence: `docs/agent-control-plane-audit.md` §26a–26b.

## Install (new or existing machine)

```bash
security add-generic-password -a "$USER" -s linear-api-key -w '<linear personal API key>' -U
~/engineering/dotfiles/kandev/install.sh      # first run writes ~/.config/kandev-fleet.json from the example and stops
$EDITOR ~/.config/kandev-fleet.json            # lanes, Linear team, labels, prompts for THIS machine
~/engineering/dotfiles/kandev/install.sh      # installs/starts the launchd service and applies the config
```

Re-run `install.sh` (or just `python3 kandev/configure.py`) after editing the config or upgrading Kandev; it prints `CHANGED …` lines or `no changes`.

What `install.sh` does, in order: Homebrew install → `~/.kandev/config.yaml` bound to `127.0.0.1` (refuses to continue otherwise) → warms the npm cache for the pinned Claude ACP adapter → `kandev service install|restart` (launchd, headless, keepalive) → waits for the API → `configure.py`.

What `configure.py` ensures, all by lookup-then-create/patch: lane repositories with the setup and cleanup adapters; the selected existing `agent_profile` (or the legacy Claude profile when only `claude_profile` is configured); the Claude env on every Claude profile, whichever profile is selected (`CLAUDE_CODE_EXECUTABLE` = `~/.local/bin/claude`, else `claude` on PATH, unresolved so updates keep working; `CLAUDE_CODE_ARTIFACT=1`; `OTEL_RESOURCE_ATTRIBUTES`); the Linear connection from the Keychain (tested); one issue watch per label, from the core flows plus any the config adds (see Core flows); Kandev runtime flags (`runtime_flags`, default: the Needs-you Inbox on); notification events added to every enabled provider (`notifications.events`, default: clarification, permission, failure); an `on_pr_merged` move to Done on Development's In Progress and Review steps (`pr_merged`), keeping each step's other events. Missing steps stop an explicit `pr_merged` block and are skipped with a log line for the default. Plugins (`plugins`): `catalog` ids install from Kandev's official catalog when missing (default: Tags, Notes, Kandy); `source` entries build from a pinned, reviewed commit with `kandev/plugins/install-source-plugin.sh` when missing (default: Brainstorm at 67e65df, which publishes no release; needs `go` and `npm`, otherwise skipped with a log line). Bump a `source` commit only after re-reviewing the plugin's code.

Settings blocks missing from an existing config get the defaults in `configure.py` (`DEFAULTS`); a block in the config wins, and an empty block (`{}`) opts out. `configure.py` refuses Kandev older than 0.98.0 before changing anything. A flag change needs a Kandev restart that `configure.py` never performs: it prints `restart Kandev when no task is running: KANDEV_RESTART=1 kandev/install.sh` until the restart happens. Env-locked flags (`KANDEV_FEATURES_*` in the service env) are left alone.

## Core flows

`DEFAULTS["core_watches"]` in `configure.py` lists the watches every machine runs, so a new flow reaches every laptop through `git pull` + `configure.py`:

| Label | Runs | Agent |
|---|---|---|
| `agent:implement` | `/e2e <ticket>` | the machine's default profile |
| `agent:investigate` | `/investigate <ticket>` | the machine's default profile |
| `agent:implement-codex` | `/e2e <ticket>` | Codex `gpt-6.1-sol` |
| `agent:investigate-codex` | `/investigate <ticket>` | Codex `gpt-6.1-sol` |

- **Codex fallback**: when Claude limits are hit, swap a ticket's label to the `-codex` one. Don't add it next to the Claude label: watch label filters match any label, so both watches would fire.
- **Overrides**: a config watch with the same label wins field by field (`prompt`, `label_id`, `repository`, `agent_profile`, `max_inflight`). `"skip": true` drops one flow; `"core_watches": []` drops them all.
- **Unlisted flows** run in `linear.repository`, or the only lane. If their label or agent profile is missing, `configure.py` logs a warning and skips them instead of stopping. Labels must be created in Linear by hand; Kandev can only look them up.
- **Drift check**: `workflow-doctor` asks the local Kandev, read-only, whether its watches match what `configure.py` would set, and prints `DRIFT kandev` with the fix. Drift is reported but never fails the doctor or a workflow sync. It compares against this machine's dotfiles checkout, so `git pull` first.

## Rolling out to another machine

Do every step while no Kandev task is running.

1. **Version**: `kandev --version` below 0.98.0 → `brew upgrade kandev` first; `configure.py` refuses older versions before changing anything.
2. **Apply**: `git pull && kandev/install.sh`, then read the `CHANGED …` lines.
3. **Restart** only when configure printed `restart Kandev when no task is running`: `KANDEV_RESTART=1 kandev/install.sh`.
4. **Check**:
   - `curl -s 127.0.0.1:38429/api/v1/runtime-flags` shows `features.needsYouInbox` with `effective_value: true` and `requires_restart_to_apply: false`
   - the Inbox appears in the sidebar
   - a new Claude task starts and lists `Artifact` among its tools
   - `GET /api/v1/workflow/steps/<Review step id>` shows `on_pr_merged` moving to Done
   - a second `python3 kandev/configure.py` prints `no changes`
   - `workflow-doctor` prints `OK kandev`
   - Settings → Plugins lists Tags, Notes, Kandy and Brainstorm as active
5. **Manual settings**: the one-time steps below.

## Not owned by configure.py

| Setting | One-time step | Why it stays manual |
|---|---|---|
| Sidebar colours and sort | automatic colour rules: waiting for input → purple, failed → red; sort waiting and failed tasks first | the rule schema is a web-app type tied to step ids and a settings revision |
| Phone notifications | desktop only for now (decided 7 Nov 2026); later options: Apprise to ntfy (`brew install apprise` on each laptop) or the Telegram plugin (two-way answers) | configure covers the Desktop and System providers only |
| Kandev updates | never apply one while tasks run, until upstream #5109 ships | an update restarts the backend, and pending plan-gate questions live in memory |
| `bigquery` MCP (work laptop) | in `~/engineering/mn1`, `claude mcp get bigquery`, then re-add it with `claude mcp add --scope user bigquery …` using the same command and env | it is scoped to the `mn1` path, so Kandev worktrees under `~/.kandev/tasks` do not load it |

## Operating model

- **READY = Linear state Todo + assigned to me + one work-type label.** `agent:implement` → `/e2e <ticket>`; `agent:investigate` → `/investigate <ticket>` (joel-workflow ≥ 2.16.0: claims In Progress, evidence-tagged findings comment, In Review). The label opts an unclaimed issue into dispatch. Removing it does not prove an already-started task stopped; inspect/cancel that task explicitly when authorized. Per-watch deduplication does not replace checking for ownership by another watch or manual task.
- **Lanes** are registered as repositories. Beam lanes (`mn1`…`mn5`) use the magicnotes adapters below; the personal GigMe lane uses `gigme/kandev_worktree_setup.sh` / `kandev_worktree_cleanup.sh`, thin wrappers over the repo's own `bin/create_worktree` (`WORKTREE_NAME=kandev-<task dir>` provisions in place: `DB_SUFFIX`, `PORT`, `master.key`, gems, node modules; GigMe PR #353) and `bin/remove_worktree --databases-only`; cleanup refuses any `DB_SUFFIX` not starting with `kandev_`. Beam lanes (`mn1`…`mn5`) each task gets its own worktree under `~/.kandev/tasks/…` with its own database and ports via `magicnotes/kandev_worktree_setup.sh` (unique `WORKTREE_OFFSET=kandev-<task dir>`). `kandev_worktree_cleanup.sh` drops those databases when Kandev reaps the worktree.
- **Human gate** = the `/e2e` plan question, posted through Kandev's own question tool; answer it in the task or on `/threads` at http://localhost:38429.
- **Completion**: E2E invokes `/ship`, then owns the authorized ticket move to In Review after the required PR/CI outcome. The portable workflow uses an explicit Kandev completion signal only after the current step's criteria are met. Linear's Done-on-merge automation does not establish deployment or production success.
- **Current routing gap (22 September 2026)**: Development's Backlog/In Progress steps move to Review on turn completion, with `auto_advance_requires_signal=false` and `cancel_triggers_turn_complete=true`. The separate pilot below addresses this for opt-in tasks; for the existing Development workflow, read the task's evidence and pending decisions rather than interpreting that column as successful delivery. This documentation change does not alter those settings. `configure.py`'s merge routing (In Progress/Review → Done when the task's PR merges) does not change advancement on turn completion or cancellation, so a card in Review still says nothing about the PR on its own.

## ADHD reading theme (plugin)

`kandev/plugins/adhd-theme` is a Kandev reading-theme plugin: agent messages and plans get a 72-character measure, 1.6 line height, bold in one accent colour so lead-ins pop, headings with a coloured left bar, blockquotes as callouts (green TL;DR; amber warning when the quote opens with an italic label), striped tables, and a 600px plan panel instead of 300px. The question panel gets larger text, numbered option rows with the recommended one tinted, a labelled answer box and a faded queue box, and a "Since your last answer" card that shows the agent's replies since your last answer (two lines, "Show all" for the rest; nothing when the question follows the task's starting prompt). Kandev requires every plugin to ship a managed binary, so `kandev/plugins/install-plugin.sh` builds a no-op `pluginsdk` server with Go against a shallow clone of the installed Kandev version (`~/engineering/kandev-src`), stages the package under `~/.kandev/plugins/<id>/<version>/`, syncs and enables it. `install.sh` runs it when `go` is installed (`brew install go`). Reload the UI after installing or after editing `ui/theme.css` (re-run the script; bump `version` in the manifest when the CSS changes so Kandev re-stages it).

Conventions the agent text has to follow for the colour to land (also in `~/.claude/CLAUDE.md`): one TL;DR blockquote first (`> **TL;DR** …`), warnings as a blockquote opening with `*Warning:*`, bold lead-ins, at most two emoji signposts per message with a text label. Gate (clarification) text renders only paragraphs, lists and inline bold: no headings, tables or blockquotes there; open with `**Decision needed:**`.

## Observer (optional)

`kandev/fleet-observer.sh` loops `fleet-observer.py` every minute. It appends one line per task to `~/.kandev/logs/fleet-observer.log` (states, pending question, last message, watch errors), **syncs Linear priority onto Kandev tasks** (Linear urgent/high → high, medium → medium, low → low, none → untouched) because watch-created tasks are always `medium`, and runs **quota-resume**: a session that stopped on a usage-limit / rate-limit error is logged `QUOTA-STALLED` with the reset time parsed from the error text (`resets 11pm`, `Resets in 4hr 19min`, `|<epoch>`, `Retry-After`; unparsable → retry every 30 min), and once the reset passes the observer sends Claude Code's own continue prompt into the session over the WebSocket (`kandev/ws-send.mjs`, needs `node`) and logs `QUOTA-CONTINUE`. Sessions Claude Code resumes by itself stay `RUNNING`, so the observer leaves them alone. State lives in `~/.kandev/logs/quota-resume.json`; stalled tasks still count toward `max_inflight`, so the watch does not over-pull while the limit is active. `install.sh` installs it as a second launchd agent, `com.jjholmes927.kandev-observer` (keepalive, runs at login), so it starts with the machine like Kandev itself. The Kandev desktop/web UI is only a viewer over the backend; it starts neither the backend service nor the observer. `install.sh` never restarts a running Kandev (that would drop pending plan-gate questions); set `KANDEV_RESTART=1` to force one.

## Quirks (verified 2026-09-04, Kandev v0.93.0)

| Quirk | Consequence |
|---|---|
| Linear label filter is any-of; no AND / NOT | one watch per work-type label; the label itself is the go switch |
| Kandev's label lookup lists team labels only; workspace-level labels (`agent:*`) are invisible to it | put `label_id` on the watch in the config (ids in the example), or create team-scoped labels |
| The ACP adapter bundles its own Claude Code (2.1.328 in adapter 0.109.0), whose `fable` alias can lag your CLI (in 0.70.0 it was Fable 5.0); explicit model ids are refused as "not advertised" | profile env `CLAUDE_CODE_EXECUTABLE=<installed claude>` makes sessions run your CLI; `fable[1m]` then resolves to 5.1 |
| Claude probe fails with npm `ETARGET` on a stale npm cache | `install.sh` warms the cache with `--prefer-online`; `kandev service restart` re-probes |
| The launchd service runs with a minimal PATH (nvm + brew + system: no rbenv shims, no `~/.local/bin`), so `bin/create_worktree` hit system Ruby 2.6 and the setup script failed non-fatally, leaving worktrees on the unsuffixed default database | `configure.py` writes the operator's full PATH onto the Worktree executor profile (agents and scripts inherit it); the setup adapter also inits rbenv itself. Re-run `configure.py` after changing PATH |
| The launchd service doesn't load your shell profile, so Claude sessions had no Honeycomb key or machine name and sent no telemetry (none of 10 Kandev sessions in a week, Nov 2026) | `otelHeadersHelper` in `claude/settings.json` reads the key from the Keychain, and `configure.py` sets `OTEL_RESOURCE_ATTRIBUTES` on the Claude agent profile. Re-run `configure.py` on each machine |
| nvm-installed Claude pins one Node version; configure refuses it | install the native build (`curl -fsSL https://claude.ai/install.sh \| bash`) and re-run `configure.py` |
| Profile edits over HTTP need the `X-Kandev-Interim-Settings-Interlock` header | `configure.py` reads the token from the boot payload |
| No HTTP route to send a chat message; it is the `message.queue.add` WebSocket action | answer gates in the UI, or `answer_question_kandev` over the API while the question is live |
| Pending questions live in memory; a backend restart loses them (the session itself resumes via ACP `session/load`) | after a restart, resume with a chat message rather than the question API |
| While Codex works in the background the session shows `WAITING_FOR_INPUT` and resumes by itself | never read that state alone as "needs human"; look for a pending question |
| Task list is `GET /api/v1/workspaces/<ws>/tasks`; `/api/v1/tasks?workspace_id=` is a 404 | |
| `POST /api/v1/tasks` silently ignores top-level `repository_id` / `base_branch`; an unbound worktree task then runs the agent in whatever checkout it finds (the lane itself) | bind with `"repositories": [{"repository_id": …, "base_branch": …}]` plus `workflow_id`, `workflow_step_id`, `agent_profile_id`, `executor_profile_id`, `start_agent`; `DELETE /api/v1/tasks/<id>` is the only stop |
| The `/ws` API has no client auth and defaults to `0.0.0.0` | keep `server.host: 127.0.0.1`; no Tailscale/mobile exposure |
| `linear.team` in the fleet config is the team **key** (`INT`, `NEV`), not the team name; the name makes every state/label lookup return empty ("state Todo not found") | |
| joel-workflow < 2.15.0 recognised a Kandev worktree only via `CLAUDE_JOB_DIR`; older personal setups put that variable on the Worktree executor, which would also make `/e2e` trust an unbound lane checkout as isolated | update the plugin to ≥ 2.15.0 (`/e2e` detects the worktree from git) and re-run `configure.py`, which strips `CLAUDE_JOB_DIR` from the profile |
| `POST /api/v1/clarification/<pending_id>/respond` wants `{"answers":[{"question_id":…,"selected_options":["<option_id>"]}]}`; `option_ids` is accepted but recorded as an empty answer, and the agent then stops and waits | resume with a chat message: WS `message.queue.add {session_id, task_id, content}` then `message.queue.send_now {session_id, scope:"all"}` |
| Kandev dedupes tickets only against its own watches | stop any hand-started stream on the same ticket (`claude stop <id>`) before labelling it |
| Kandev's own provider-error routing (dynamic profiles: reset-date waiting, candidate fallback) only recognises Claude stderr matching `rate.?limit`, `anthropic_quota_exceeded`, `credit balance`, `subscription`; Claude's "You've hit your usage limit" message is unclassified and stops for manual recovery | the observer's quota-resume covers it; a Codex fallback candidate needs the rule gap fixed upstream (`routingerr/rules.go`) first |

## Opt-in portable E2E pilot

`workflow-pilot.py` prepares a version-1 workflow against an existing profile.
The example uses the installed Codex profile; choose another installed agent/model
explicitly when testing that pairing. Profile selection does not change permissions.

```bash
python3 kandev/workflow-pilot.py --agent codex-acp --model gpt-6-astra --output /tmp/portable-e2e.json
python3 kandev/workflow-pilot.py --agent codex-acp --model gpt-6-astra --output /tmp/portable-e2e.json --apply
```

The installed **Portable E2E pilot** has E2E → PR review → Done. Plan approval
remains inside E2E through Kandev's question tool. Only E2E has an automatic
transition, gated by an explicit completion signal; cancellation cannot trigger it.
PR review and Done have no automatic start/advance actions. Import starts no tasks
and attaches no watches. An existing pilot is never overwritten by this script.
Select it when creating a deliberate test task; do not change the default before
observing approval, cancellation, repair and resume behaviour on representative work.

For watch selection, replace the legacy `claude_profile` block with an
`agent_profile` selector such as `{"agent":"codex-acp","name":"Default","model":"gpt-6-astra"}`,
or an exact `{"id":"<profile-id>"}`. Individual watches may override
`agent_profile` and set `enabled:false`. Ambiguous/missing selectors stop rather
than choosing the first profile. Applying watch configuration can dispatch real
eligible tickets, so the pilot import is deliberately separate from configure.py.
