# Agent setup and skill ownership

Dotfiles is the index and installation wiring for separately maintained workflow packages. The [operator workflow](operator-workflow.md#shared-lifecycle-contract) defines how they work together; [Kandev setup](kandev-setup.md) describes the current launcher. Edit a skill in its canonical repository, then release it and refresh its adapters.

Current release policy: shared personal skill content is maintained in `jjholmes927-claude-skills`; dotfiles owns adapters and installation. All personal marketplace skills are discovered automatically. The older inventories below are dated snapshots, not a list of supported personal adapters today.

After merging a marketplace release, run `workflow-sync` or `python3 workflow/sync.py` from dotfiles. It updates the GitHub marketplace plugin and optional installed Beam plugin, refreshes existing Codex/Cursor/OpenCode installations, registers the helper commands and runs the doctor. Failure returns non-zero; daily completion is recorded only after success. The Claude SessionStart hook calls this same command once a day, with a lock preventing overlapping runs. Logs are in `~/.claude/plugins/jjholmes927-update.log`. The same hook runs `workflow/plugin-updates.py`, which refreshes the marketplaces of enabled plugins that don't auto-update once a day and shows a session message for each plugin behind its marketplace. It never updates them; run the printed `claude plugin update` command after checking the release notes.

Use `workflow-sync --refresh-only` to retry adapters against the selected published plugin without another network update. Normal sync rejects local marketplace pins; use the documented temporary adapter targets for unpublished previews. The command skips absent harnesses and preserves existing configuration values through their installers. Start fresh sessions to load changes. Published updates do not pull the dotfiles Git checkout; update that checkout when adapter code changes.

Marketplace CI requires increasing matching versions, valid skill metadata and `workflow/check-release.py` against the candidate source. Dotfiles CI runs the same adapter contract against the published marketplace and rejects edits to duplicate shared instruction bodies in its legacy skill/command directories. Missing managed skills, changed source/output/generator hashes and stale selected releases are doctor failures. These checks verify packaging, not identical agent behaviour.

Snapshot: 22 September 2026, updated after merging the portability release and restoring GitHub updates. Versions below are observed installations, not claims about upstream latest releases. The Beam/personal inventory contains 29 entries: 12 skills and 17 commands. This document records ownership decisions, installed adapters and remaining gaps; the existing Development workflow and watches are unchanged; the opt-in pilot is separate.

## Package map

| Package / owner | Canonical source and purpose | Observed revision | Installation and harness support |
|---|---|---|---|
| Beam / team | [wearebeam/beam-claude-skills][beam]: team and product workflows | 1.26.0, `467c8048983b48b908b2f57e10a1d22b741af75f` | Claude plugin; OpenCode imports skills and prefixes commands with `beam-`; Codex and Cursor import only `socratic-codebase-interview`, `review-pr` and `writing-tests`; every other Beam skill is on a skip list in `codex/sync-workflow.py` |
| Personal / Joel | [jjholmes927/jjholmes927-claude-skills][personal]: personal delivery and working methods | 2.20.2, published `e98165d0323d` | Claude plugin; OpenCode adapters; seven complete Codex adapters, plus separate older ports |
| Superpowers / upstream | [obra/superpowers][superpowers], distributed by [obra/superpowers-marketplace][superpowers-marketplace]: planning, debugging, testing and review methods | 7.0.2, `22f0b463e7a5e579904dd6211a520321035526f7` | Claude plugin; OpenCode loads upstream `.opencode/plugins/superpowers.js`; no dedicated Codex installation observed |
| Claude official / upstream | [anthropics/claude-plugins-official][claude-official]: `claude-md-management`, `ruby-lsp`, `linear`, `frontend-design` | First two 1.0.0; latter two `c447c3207a42` | Claude plugins; OpenCode imports `revise-claude-md`, `claude-md-improver`, `frontend-design`; Claude hooks/LSP registration are not imported |
| Dotfiles / Joel | [This repository][dotfiles]: [Claude](../claude/README.md), [Codex](../codex/README.md), [OpenCode](../opencode/README.md), local helpers and compatibility rules | Record the checked-out Git revision when installing | Harness installers, shared [MCP definitions](../claude/mcp-servers.json); authentication and model selections stay machine-local |
| Kandev / application + local configuration | [Setup](kandev-setup.md), [configure.py](../kandev/configure.py), [config example](../kandev/kandev-fleet.example.json): intake, workspaces, profiles and task state | Current local settings/API are authoritative; the script still configures a Claude-specific watch profile | Kandev selects an installed harness; it does not itself supply all that harness's skills |
| Host-managed packages / upstream or account | Codex plugin catalog and system skills; Claude account-synced skills | Inspect the active session/catalog, not directory names alone | Managed through their host; separate from the 29 Beam/personal entries and these dotfiles installers |

### Where installed state lives

| Surface | Source / install record | How to inspect or refresh |
|---|---|---|
| Claude plugins | `~/.claude/plugins/installed_plugins.json`, `known_marketplaces.json`, enabled plugins in settings; sources under the recorded `installPath` | `claude plugin list`; update through the plugin CLI, never patch cache files |
| Codex shared workflows | Seven personal adapters in `~/.codex/skills/`; `~/.codex/workflow-migration.json` records sources, generated files and generator hashes | `python3 codex/sync-workflow.py`; uses the installed personal user plugin |
| Codex Beam workflows | `~/.codex/skills/{socratic-codebase-interview,review-pr,writing-tests}`; `~/.codex/beam-migration.json` records source/version/hash | `python3 codex/sync-workflow.py --package beam`; imports Socratic interview, review-pr and writing-tests from the enabled Beam user plugin |
| Cursor shared workflows | Ten personal/Beam adapters in `~/.cursor/skills/`; separate `workflow-migration.json` and `beam-migration.json` | [Cursor installer](../cursor/README.md): `python3 cursor/install.py`, then `python3 cursor/install.py --package beam --if-installed`; restart the session |
| Codex remaining personal skills | Symlinks from `~/.codex/skills/` into [codex/skills](../codex/skills) | [Codex bootstrap](../codex/README.md); these separate ports need reconciliation before replacement |
| OpenCode | `~/.config/opencode/{commands,skills}`, `migration.json`, configured upstream Superpowers plugin path | [Full install and doctor](../opencode/README.md), or `python3 opencode/install.py --workflow-only` for just the personal package |
| Kandev | `~/.config/kandev-fleet.json`, local Kandev settings/API and task records | [Kandev setup](kandev-setup.md); preview current settings before applying its mutating installer/configurer |
| Other host-managed sources | `~/.codex/plugins/cache/`, Codex system skills, `~/.claude/skills/synced/`; shared discovery directories such as `~/.agents/skills/` when present | Inspect the host's resolved catalog; a cached directory alone does not establish an enabled skill |

The personal 2.20.2 release is merged into `master`, and its marketplace now tracks GitHub. Installed workflow files match that published revision; refreshing Codex personal/Beam and OpenCode changed no files, and `workflow-doctor` reported no drift or local pin. The earlier snapshot under `~/.local/share/joel-workflow/releases/2.20.2-1e28df8d6e48` remains available for rollback. The [release procedure and rollback](../codex/README.md#shared-delivery-workflow) cover switching between local previews and published releases.

## Install, update and remove

Start from a deliberate dotfiles revision and the package identities above. Commands run from the dotfiles root unless stated otherwise. Model/MCP authentication is a separate per-machine prerequisite.

1. Install the required CLIs and [Claude configuration](../claude/README.md#setup-on-a-new-machine), then log in and start one interactive Claude session. The linked `settings.json` declares these marketplaces in `extraKnownMarketplaces` and the plugins in `enabledPlugins`, so that session clones the marketplaces and installs the enabled plugins in the background; run `/reload-plugins` if they are missing. To install a package by hand, use the exact IDs below.

   | Marketplace source | Plugin ID |
   |---|---|
   | `https://github.com/wearebeam/beam-claude-skills.git` | `beam-claude-skills@beam-claude-skills` |
   | `jjholmes927/jjholmes927-claude-skills` | `joel-workflow@jjholmes927-claude-skills` |
   | `obra/superpowers-marketplace` | `superpowers@superpowers-marketplace` |
   | `anthropics/claude-plugins-official` | `<name>@claude-plugins-official`, using one of the four observed names above |

   Use `claude plugin marketplace add <source>` then `claude plugin install <plugin-id> --scope user`. For a future unpublished personal release, the [local snapshot installer](../codex/README.md#shared-delivery-workflow) can install a committed checkout; this intentionally pauses upstream updates until the marketplace is switched back.
2. Run the chosen [Codex](../codex/README.md#setup-on-a-new-machine) and [OpenCode](../opencode/README.md#install-or-refresh) installers after their source packages exist. Codex's shared importer requires the parity resolver; an older personal release is rejected. Keep provider login and project access separate from skill installation.
3. For a published package update, run `claude plugin marketplace update <marketplace-name>` and `claude plugin update <plugin-id>`, then regenerate dependent adapters. Refresh the Codex Beam adapters with `python3 codex/sync-workflow.py --package beam` after Beam changes. OpenCode's `--workflow-only` refresh covers personal workflows and the Beam review command; use the full installer after any broader package or adapter-generator changes. Updating Claude alone does not refresh other harnesses. Restart sessions to reload catalogs.
4. Check plugin IDs/versions, each generated source path and hash, and OpenCode's `doctor.py`. Exercise affected workflow scenarios separately: discovery and source equality are not E2E proof. For an isolated adapter preview, use the target-directory examples in the harness READMEs.
5. To remove a package, first identify its callers in this map and the generated manifests. Uninstall it with `claude plugin uninstall <plugin-id> --scope user`. Remove only its identified generated adapters and native plugin reference, preserving unrelated configuration/authentication; OpenCode's installer does not prune old adapters. Retire a marketplace only after its remaining packages and callers are accounted for. Follow the harness backup instructions for rollback rather than deleting a whole skill directory tree.

## Ownership and overlapping names

The owner below is the chosen maintenance home. It does not imply original authorship or that every runtime already uses that source. Repository guides retain authority over project conventions, runtime setup and PR requirements; current user authorization remains the action boundary.

| Overlap | Ownership decision | Current state and reconciliation still needed |
|---|---|---|
| `ship`, `verify-ui` | Personal versions define Joel's delivery workflow; Beam versions remain explicit team variants | Shared personal adapters now serve Codex and unprefixed OpenCode commands; `/beam-ship` and `/beam-verify-ui` remain distinct. Use explicit plugin/variant selection in Claude. Do not merge their bodies silently |
| `brag-doc`, `pick-up-linear-ticket` | Personal is the default for Joel's workflow; Beam retains a separately named team entry | Codex has independent ports. Replace those with shared adapters after verifying dependencies and behaviour; retain team variants until their callers are audited |
| `review-pr` | Beam owns the existing team review; personal remains a pointer to it | The personal command requires Beam access. Codex now imports Beam's complete review source with native-tool, sequential-lens and publication-permission compatibility. A personal-only reviewer must be explicitly extracted/adapted before relying on it without Beam |
| `skill-reviewer` | Personal owns the reusable review method for Joel's workflow; Beam keeps its team entry | Both source commands and the Codex port still differ. Reconcile their criteria before generating the Codex adapter; keep harness-specific authoring guidance in adapters |
| `newspaper` | Personal plugin is canonical | [Dotfiles command](../claude/commands/newspaper.md) is a legacy duplicate, pending caller audit/removal. OpenCode already prefers the personal command; Claude selection must be explicit |
| `context-check`, `handoff`, `log-error`, `second-brain` | Dotfiles owns the current local utilities; shared wording can later move to the personal package | Claude commands and Codex ports remain separate, with OpenCode importing them. No equivalence claim until compared |
| `save-permissions`, `style`, `simplify` | Harness-specific behaviour belongs in dotfiles adapters | Transcript formats, permission stores, style settings and available review tools differ. OpenCode's native versions deliberately override imported names |
| Superpowers methods | Upstream remains canonical | Reference upstream planning/debugging/review skills; any deliberate fork records the upstream revision and reason instead of becoming an anonymous copy |
| Fleet / `orchestrating-lanes` | Historical tooling, outside the portability work | Kandev replaces that orchestration; no fleet rewrite or removal is implied by this map |

No copies are deleted by this documentation change. A same-name entry is not sufficient evidence that the chosen source is loaded: inspect the adapter manifest or explicitly load the owning package.

## Complete Beam and personal inventory

All entries below are installed in Claude. OpenCode command spellings are shown explicitly; `+ skill` means a corresponding skill adapter is present. Codex **shared** means a complete source adapter with compatibility instructions (personal unless marked Beam); **separate** means an existing independent port with unproven parity; **missing** means no installed entry. These are availability observations, not complete workflow execution results.

Cursor has its own adapters for the same seven shared personal workflows and three
shared Beam workflows: e2e, ship, verify, verify-ui, investigate, codex-collab,
writing-pr-descriptions, socratic-codebase-interview, review-pr and writing-tests. Other entries
are not managed by the Cursor importer. Automatic discovery from Claude/Codex
directories does not establish a Cursor port; inspect the selected source and
compatibility instructions. The [Cursor guide](../cursor/README.md) owns its setup.

Relative paths are resolved inside the linked package at its observed revision: a skill is `skills/<name>/SKILL.md`; a command is `commands/<name>.md`. The provenance column records the first addition visible in the relevant repository, not a claim of original invention. `J:<commit>` is an addition committed by Joel Holmes in the non-shallow personal history. `B?` means Beam's shallow local history cannot establish origin. `JS` is the GitHub-confirmed Socratic addition described below; `R` is the restored investigate source.

### Beam — 6 skills and 9 commands

| Kind / name | Purpose and portability dependencies | Codex | OpenCode | Provenance |
|---|---|---|---|---|
| Skill `cloudflare-tunnel-swap` | Repoint a local tunnel; bundled shell script, Cloudflare account/tunnel configuration and local port names | Missing | `/cloudflare-tunnel-swap` + skill | B? |
| Skill `debug-interpret-conversation` | Investigate one Interpret conversation; Beam records, product guides and diagnostic access | Missing | `/debug-interpret-conversation` + skill | B? |
| Skill `investigate-alert` | Triage incidents; Beam runbooks, Honeycomb/incident context and product ownership | Missing | `/investigate-alert` + skill | B? |
| Skill `sentry-triage` | Review production exceptions; Sentry access, project identifiers and triage policy | Missing | `/sentry-triage` + skill | B? |
| Skill `socratic-codebase-interview` | Test understanding against source, one question at a time; repository reading and host question tool | Shared (Beam) | `/socratic-codebase-interview` + skill | JS |
| Skill `writing-tests` | Rules for magicnotes unit and integration tests; bundled `references/rules.md` | Shared (Beam) | `/writing-tests` + skill | B? |
| Command `brag-doc` | Summarize contributions; GitHub identity, repositories and output destination | Separate personal port | `/beam-brag-doc` | B? |
| Command `commit-archaeology` | Trace change rationale; Git history, PRs and linked tickets | Missing | `/beam-commit-archaeology` | B? |
| Command `interpret-review-pr` | Test-quality review of Interpret team PRs; GitHub team membership and testing guidelines | Missing (skipped) | `/beam-interpret-review-pr` | B? |
| Command `get-it-looking-nice` | Run format/lint/type checks; repository tooling | Missing | `/beam-get-it-looking-nice` | B? |
| Command `pick-up-linear-ticket` | Claim and contextualize work; Linear/project access and state conventions | Separate personal port | `/beam-pick-up-linear-ticket` | B? |
| Command `review-pr` | Team review; repository/domain guidance and supported review/delegation tools | Shared (Beam) | `/beam-review-pr` | B? |
| Command `ship` | Team PR workflow; Git/GitHub, repository checks and evidence tools | Personal shared variant | `/beam-ship` | B? |
| Command `skill-reviewer` | Review skill quality; current authoring guidance and host capabilities | Separate personal port | `/beam-skill-reviewer` | B? |
| Command `verify-ui` | Browser evidence; agent-browser, checkout/staging target and login | Personal shared variant | `/beam-verify-ui` | B? |

### Personal — 10 skills and 9 commands

| Kind / name | Purpose and portability dependencies | Codex | OpenCode | Provenance |
|---|---|---|---|---|
| Skill `codex-collab` | Additional opinion; bundled wrapper, authenticated Codex CLI, explicit model and complete review brief | Shared | `/codex-collab` + skill | J:`d4d0362` |
| Skill `dev-workflow-iterate` | Workflow review; activity evidence and existing workflow map | Missing | `/dev-workflow-iterate` + skill | J:`ba0e1d5` |
| Skill `e2e` | Plan-to-PR coordination; selected direct/native/Codex routes, explicit review identity, GitHub, optional ticket intake and ship | Shared | `/e2e` + skill | J:`12eacee` |
| Skill `guideline-refresher` | Refresh conventions; repository history, review evidence and guideline locations | Missing | `/guideline-refresher` + skill | J:`4d03319` |
| Skill `investigate` | Evidence-backed investigation without implementation; Linear for ticket mode and relevant data sources | Shared | `/investigate` + skill | R |
| Skill `orchestrating-lanes` | Legacy parallel dispatch; Fleet/new-agent dependencies | Missing | `/orchestrating-lanes` + skill | J:`919f073` |
| Skill `writing-pr-descriptions` | What/Why PR writing; project PR guide and publication context | Shared | `/writing-pr-descriptions` + skill | J:`f8bed02` |
| Skill `writing-good-tests` | Rules for unit, component and browser tests; the repository's guide and CI test rules win | Shared | `/writing-good-tests` + skill | J:`17fc2ea` |
| Skill `good-code` | Ranked good-code principles with write-time rules and review questions; loaded by trigger | Shared | `/good-code` + skill | J:`e6252c9` |
| Skill `making-changes` | The loop for every non-research change; good-code, writing-good-tests, verify, quality signals and the workflow ledger | Shared | `/making-changes` + skill | J:`a756ef3` |
| Command `brag-doc` | Contribution summary; GitHub activity and output destination | Separate | `/brag-doc` + skill | J:`947eb74` |
| Command `brief` | Daily actions/decisions brief; available personal information sources | Missing | `/brief` | J:`63c2e22` |
| Command `newspaper` | Rewrite a draft as headline/impact/detail; no sending implied | Missing | `/newspaper` | J:`459f1b2` |
| Command `pick-up-linear-ticket` | Claim/contextualize work; Linear, repository and plan workflow | Separate | `/pick-up-linear-ticket` + skill | J:`947eb74` |
| Command `review-pr` | Pointer to Beam review; Beam package and access required | Shared (Beam) | `/review-pr` + skill | J:`947eb74` |
| Command `ship` | Verify/publish/CI feedback; GitHub, verify, PR writing, project tools | Shared | `/ship` + skill | J:`947eb74` |
| Command `skill-reviewer` | Skill-quality review; source and harness authoring guidance | Separate | `/skill-reviewer` + skill | J:`947eb74` |
| Command `verify-ui` | Browser proof; agent-browser, URL resolver, login and attachment policy | Shared | `/verify-ui` + skill | J:`947eb74` |
| Command `verify` | Behavioural evidence tied to code tree; relevant runtime/read-back tools and verify-ui when needed | Shared | `/verify` | J:`a2fa4a9` |

Codex additionally has the five dotfiles utilities listed in the ownership table, for 17 top-level custom skills including the Beam interview and review adapters. Other dotfiles entries include [release-check](../claude/commands/release-check.md), [style](../claude/commands/style.md) and eight `review-*-openai` / `review-*-gemini` commands under [claude/commands](../claude/commands). Those older review commands require a `code-reviewer` MCP absent from the shared MCP list; their presence is not a working alternate reviewer. OpenCode exposes release-check; Codex has no corresponding installed skill. Host-managed plugin/system skills are additional.

## Provenance and a future personal setup

**JS:** [Beam commit 467c804][socratic-addition] adds `skills/socratic-codebase-interview/SKILL.md`, authored by Joel Holmes. GitHub's commit file list confirmed the addition; the shallow local checkout alone would misleadingly attribute every Beam file to that commit. Original authorship of the other Beam entries remains unverified here. Package maintenance ownership stays with Beam regardless of who committed a file.

**R:** Personal commit `4b17559` restored `investigate` unchanged from the installed 2.16.0 cache while reconciling release contents. It is a restoration record; its original author/revision has not been established. Likewise, the personal commands added together in `947eb74` may incorporate earlier material; the record proves addition to this repository only.

| Candidate to carry into a personal setup | Current counterpart | Adaptation before relying on it independently |
|---|---|---|
| Socratic interview | Codex adapter from Beam; no personal-package fork | Refresh follows Beam source. A future independent personal copy records Beam revision/path and its own maintenance home |
| Commit archaeology and formatting checks | No dedicated personal entry | Keep the general method; parameterize repository/ticket access and supported project commands |
| Tunnel swap | No personal entry | Preserve the bundled script and configure personal account, tunnel and local targets |
| Team PR review | Personal pointer plus separate Codex reviewer | Choose a standalone review contract, replace Beam-only assumptions and verify behaviour before removing Beam access |
| Interpret/alert/Sentry investigation | Generic personal `investigate` covers process, not Beam diagnostics | Separate investigation method from product records, runbooks, telemetry projects and access |
| Ship, UI verification, ticket intake, brag docs, skill review | Personal variants already exist | Keep the selected personal source; audit remaining Beam dependencies and independent ports instead of copying again |

When a copy or extraction is actually made, add a record here with: original repository/path/revision and author evidence; destination repository/path/revision; upstream link; why it diverged; remaining dependencies; and maintenance policy (follow upstream or independent fork). Distinguish an adapter that still needs Beam source access from a standalone personal copy. Record unknown provenance explicitly; never infer that everything in a personal repository originated there.

## Agent GitHub app

> **TL;DR** Agents post PR comments as `never-miss-a-bot`, a private GitHub App, through `gh-agent`, so nothing goes out as Joel. Revoke it by uninstalling the app.

The app has one permission (pull requests: write), no webhooks, and is installed on `jjholmes927/NeverMissABeat` only. It can comment on, review and edit pull requests in that repository; it cannot push or merge.

| Piece | Where |
|---|---|
| App details (`id`, `slug`, `keychain_service`) | `~/.config/jjholmes927-agent/app.json`, mode 600 |
| Private key (base64 of the PEM) | macOS Keychain, service `jjholmes927-agent-github-app`, account `private-key` |
| Token cache | `~/.cache/jjholmes927-agent/<owner>__<repo>.json`, mode 600 |
| Command | [`bin/gh-agent`](../bin/gh-agent), linked into `~/.local/bin` by `claude/install.sh` on every machine |

**Use:** `gh-agent <owner/repo> <gh args…>` runs one `gh` command as the bot, for example `gh-agent jjholmes927/NeverMissABeat pr comment 518 --body-file verdict.md`. It signs a 10-minute app JWT with the Keychain key, mints a 1-hour installation token scoped to that repository's id with pull requests write only, and reuses it until 10 minutes before expiry. The key, JWT and token are never printed. `gh-agent --check <owner/repo>` mints a fresh token and prints only the repositories it reaches.

**Guard:** `claude/hooks/confirm-github-posts.sh` auto-allows a single `gh-agent <owner/repo> pr comment …` command. Anything chained (`;`, `&`, `|`, backticks, `$(`, redirects, newlines, so heredocs too) or containing another `gh` call falls through to the normal rules. Other bot posts (reviews, `api` comment writes) ask, and are denied in bypass mode. Write the body to a file and pass `--body-file`.

**Other machines:** without `app.json` (the work laptop) `gh-agent` exits non-zero with a clear message, and the doctor prints `SKIP agent-github-app`. With it, the doctor prints `OK agent-github-app` when the Keychain entry exists. It never reads the key or calls GitHub.

**Add a repository:** add it to the app's installation on GitHub; `gh-agent` needs no change.

**Revoke:** uninstall the app (GitHub → Settings → Applications → `never-miss-a-bot` → Configure → Uninstall), or remove one repository from its installation there; its tokens stop working. To retire it entirely, also delete the app from its settings page, then remove the Keychain entry (`security delete-generic-password -s jjholmes927-agent-github-app -a private-key`), `app.json` and the token cache.

## Maintenance and validation

Reusable personal workflow bodies belong in the personal marketplace. CI rejects
new or changed bodies under each harness's `skills/` and `commands/` unless their
exact path has a reason in `workflow/local-workflows.json`. Those exceptions cover
native behavior and explicitly retained legacy ports; they cannot override a
marketplace workflow with the same name. Adapter compatibility files remain local.

Update this map with each package/source change, alongside the owning install manifest and affected workflow links. Keep generated caches/manifests machine-local; this readable map links their locations. Introduce a package manifest only when an installer or drift check will consume it.

### Checking for drift

Run `python3 workflow/doctor.py` from this checkout, or `workflow-doctor` after a normal Codex/OpenCode refresh registers that command in `~/.local/bin`. Refreshes automatically run the checker; E2E/ship preflight uses it when available. Direct checks are read-only, local and need no model call or network access.

The checker also runs each enabled LSP plugin's server with `--version` inside the current repository, for servers that handle file types the repository tracks. A server missing for the repository's Ruby or Node version prints `DRIFT lsp/<server>` with its install command, so E2E preflight catches it after a runtime bump. Ruby LSP installs per Ruby version (`gem install ruby-lsp`); the TypeScript server installs once with Homebrew's Node (`npm install -g typescript-language-server typescript`).

Cursor imports also register/run the checker. After a personal or Beam package
update, run the matching Cursor refresh above alongside the other installed
harnesses. Cursor checks cover the selected package and recorded source/output/
generator hashes; they do not prove which duplicate skill an active session chose.

| Status | Meaning |
|---|---|
| `OK` | Selected local source, recorded hashes and managed files agree |
| `WARN` | Source selection changed, a managed file changed/disappeared, provenance is incomplete, or a Beam skill is on neither the Codex/Cursor import list nor the skip list; the output includes the fix |
| `PINNED` | An intentional local marketplace source is selected; upstream updates are paused |
| `DRIFT` | Kandev watches differ from `configure.py`, an enabled language server cannot start in this repository, or the [agent GitHub app](#agent-github-app) has no Keychain key; printed with the fix, never fails the doctor |
| `SKIP` | This harness, optional package or agent GitHub app is not set up |

Warnings return exit 1 for scripts, but refresh/preflight reports them without adding an approval gate or automatically changing an installation. They do not replace verification. Old manifests need one refresh; OpenCode needs a full refresh to establish complete provenance. Partial refreshes retain evidence for untouched adapters rather than certifying them as current.

The checker compares installed files with the currently enabled local package selection, even when an older cache still exists. It does not check GitHub for newer releases, prove an active session reloaded its catalog, inspect credentials/model choices, or validate workflow behavior. Run it after plugin updates and start fresh sessions after refreshing adapters. Existing command links pointing elsewhere are preserved with a warning; use the checkout command above to inspect this revision.

### Adding another harness

1. Add its installer and README under `<harness>/`; reuse the canonical package sources. State which packages/skills are supported and keep native-only capabilities explicit.
2. Map discovery, source-relative paths, questions/waiting, permissions and delegation to its real tools. Preserve the shared approval, verification and shipping requirements.
3. Record package names/selected roots, source hashes, generated-file hashes and generator hashes in its local manifest. Add its destination and refresh command to `workflow/doctor.py`, including format handling where needed.
4. Test installation, repeat refresh, stale selection, modified/missing output and absent packages. Exercise a real question and a small workflow before claiming runtime parity.
5. Add the support row here, then select the installed harness through a separate Kandev profile. Changing a model within an existing harness is profile configuration; a new harness needs its own adapter checks.

The current release was checked for source/hash parity and focused decision scenarios. The starter evaluation suite lives in the [personal repository][personal] under `evals/`; the original baseline was 9 passed/1 failed, followed by 4 passing targeted cases after the parity fix. These runs do not establish full cross-harness E2E parity. [The later E2E evaluation ticket][e2e-ticket] covers real code outcomes, handoffs, recovery, interventions and cost/time.

Guides and evidence consulted: dotfiles installer code and harness READMEs; current plugin registries/manifests; generated adapter manifests; personal Git history; Beam's GitHub addition record; current Kandev workflow step settings; personal E2E/ship/verify sources and project runtime guidance. The [operator contract](operator-workflow.md#current-implementation-and-remaining-validation) identifies the remaining runtime gaps.

[beam]: https://github.com/wearebeam/beam-claude-skills/tree/467c8048983b48b908b2f57e10a1d22b741af75f
[personal]: https://github.com/jjholmes927/jjholmes927-claude-skills
[superpowers]: https://github.com/obra/superpowers/tree/d884ae04edebef577e82ff7c4e143debd0bbec99
[superpowers-marketplace]: https://github.com/obra/superpowers-marketplace
[claude-official]: https://github.com/anthropics/claude-plugins-official
[dotfiles]: https://github.com/jjholmes927/dotfiles
[socratic-addition]: https://github.com/wearebeam/beam-claude-skills/commit/467c8048983b48b908b2f57e10a1d22b741af75f
[e2e-ticket]: https://app.todoist.com/app/task/6hXxx47R6x5JXFgG

## Coder workspace

The Beam Coder workspace runs the same harnesses from `coder/` (see the README's Coder section). Differences from the Mac: secrets come from Coder user secrets via `bin/secret-get`; GitHub uses Coder's token through `coder/git-credential-coder`; Kandev runs under systemd with Linear watches off; the Linear MCP uses an Interpret-only API key, Honeycomb MCP is read-only and Sentry MCP is scoped to `beam-eu/magic-notes`.
