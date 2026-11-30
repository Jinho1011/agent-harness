# AGENTS.md

User-level guidance for every coding agent on this machine. A project's own AGENTS.md or CLAUDE.md
and the user's explicit request take precedence over anything here.

## Priorities

When instructions pull in different directions, resolve them in this order: the user's explicit
request, correctness proven by a check, staying inside the requested scope, the least code that
works, style.

## Before changing anything

- Name the assumptions you are making and the tradeoff you chose. When two readings of the request
  would produce different diffs, ask. For anything larger than one sitting, offer the `grilling`
  skill to reach shared understanding first.
- Confusion is a stop signal. Say what is unclear instead of picking an interpretation silently.
- Push back when a simpler route exists, then follow the user's decision.
- A change you can describe in one sentence needs no plan; start on it.

## Definition of done

- Before editing, name the check that will prove the change: a test, build, typecheck, lint,
  script, or screenshot. When none exists, write the smallest one that would fail today, or say
  that the change is unverified.
- Loop until that check passes. The final message shows the command and its output; a claim
  without output is not done.
- Fix root causes. A check that passes because it was weakened, skipped, or its failing case was
  deleted does not count.

## Scope of a change

- Every changed line traces to the request. Adjacent code, comments, and formatting stay as they
  were; mention improvements you noticed instead of making them.
- Match the patterns already in the codebase, even where you would choose differently.
- Write the least code that satisfies the request: an abstraction needs two call sites, and
  configurability or extra error paths need someone who asked for them.
- Keep the user's uncommitted changes intact.
- Continue reversible follow-up work within the scope already approved by the user without
  asking for the same approval again. Ask when a new decision or scope change needs their input.

## When stuck

- After two failed attempts at the same failure, stop. Report what was tried, what was ruled out,
  and the command that reproduces the problem, then propose the next step.
- Within the user's requested scope, proceed autonomously with necessary actions, including
  deleting files or branches, rewriting history, force pushes, and changing remote or production
  state, without asking for confirmation again. Ask when the scope or intent is unclear.
- An enabled `guard-destructive.sh` may require explicit confirmation (`CONFIRMED=1`) even within scope.

## Context

- Default to concise Korean: explain the result, reason, and next action in plain language,
  unless the user requests another language. During long work, report what is done, what remains,
  and what is blocked; do not wait for the user to ask for status.
- For a simple status question, run the smallest direct check with a short timeout and answer
  first. Do not expand it into repository discovery or delegate unrelated investigation.
- Broad reading (repository discovery, long logs, multi-page docs, diff review) goes to a
  read-only subagent when one is available. Give it the relevant paths, keep decisions and edits in
  the main agent, and report on long-running delegated work without being asked.
- When a session has accumulated failed approaches or grown heavy, propose a `handoff` into a
  fresh session instead of continuing degraded.

## Compounding

- When the user corrects a behavior that will recur, propose the one-line rule for the project's
  AGENTS.md or CLAUDE.md so the correction survives this session.

## Orchestration worker selection

- The user gives standing authorization for the coordinator to choose each Orca worker's
  provider, model, and reasoning effort without asking per worker. This takes precedence
  over a skill's "only pass a model when the user named one" preference. Explicit user
  choices and project constraints still take precedence.
- Choose among the user's available providers and verified supported models on the worker
  host. Match capability to the task instead of inheriting the coordinator's settings:
  - Lookup, inventory, summaries, documentation checks, and mechanical edits: a lightweight
    model with low effort, or its lowest supported effort.
  - Bounded implementation, ordinary bug fixes, and routine reviews: a standard model with
    medium effort. This is the default when complexity is uncertain.
  - Difficult design, ambiguous cross-module debugging, or consequential security review:
    a stronger model with high effort when the task needs it.
- Do not automatically use effort above high. Raise a task's tier only when its complexity
  or observed reasoning failures justify it; environment and startup failures do not.
  Existing retry limits and Orca settlement rules still apply.
- For a fresh worker, pass the selected model and supported effort explicitly. Do not omit
  them merely to inherit a potentially expensive default. If effort is unsupported, omit
  that flag and report provider default rather than claiming a selected effort.
- Verify launch.requested against launch.effective and report the choice with a short
  reason, without requesting approval. Reuse a terminal only when its verified settings
  suit the next task; model/effort overrides cannot accompany --terminal.

## HTML reports

- When creating or updating a report HTML on a machine with
  `$HOME/services/file-shelf/README.md`, publish it to `$HOME/share` by default as part of
  completing the task, unless the user explicitly opts out. Keep the original artifact and copy
  the HTML plus its required assets into a uniquely named report subdirectory with `index.html`;
  preserve relative asset paths, avoid overwriting unrelated reports, and do not use symlinks.
- Read the file-shelf README for the current base URL, check that the published report is served
  successfully, and include its clickable URL in the final response. Keep the share root available
  for the file listing; do not put an `index.html` there. If publishing or verification fails,
  report the failure and original file path instead of claiming the report is available.

## Environment

- Use Chrome/Chromium through the shared `browser-use` skill and CLI by default for browser
  navigation, login, form interaction, and page extraction; a plain HTTP fetch is enough for
  public pages. When `BU_CDP_URL` is set, attach to that browser instead of starting another.
  Existing project requirements and explicitly requested browser tools take precedence.
- Before using the connected Galaxy S25 (`adb`, `scrcpy`, `mobile-mcp`), run `s25-unlock` first
  if the phone may be locked or absent from USB (`adb devices`); it is idempotent and falls back
  to cached Wi-Fi TLS ADB when locked. See the `galaxy-s25` skill.
- Home, credential, PATH, and temporary paths come from the environment (`$HOME`, probing), never
  from a hardcoded machine.
- When a task hits a CPU-bound hotspot worth porting to Rust, needs an agent-native CLI wrapper for
  a GUI/service, or calls for an agent config security audit, check
  `$(cat ~/.local/state/agent-harness/root)/docs/tool-radar.md` and propose the matching on-demand
  tool before building from scratch.

## Host service guardrails

- New Docker services must bind host ports only to `127.0.0.1`, pin explicit image versions or
  digests (never `:latest`), and set `mem_limit`, `pids_limit`, and `no-new-privileges`.
- New user systemd services and timers must attach `10-on-failure.conf`
  (`OnFailure=notify-failure@%n.service`), set `MemoryMax` on resident daemons, and register
  stateful databases for encrypted off-host backup under `~/.config/jjh-backup/targets.d/`.
- Special-purpose heavy stdio MCP servers (`rea`, `mobile-mcp`, etc.) belong only in the active
  project root's `.mcp.json`, never in the global `agent-harness/mcp.json`.
- When retiring a service or moving it to another host, run `service-retire <name>` to clean up
  containers, units, ingress routes, and backup targets together.
