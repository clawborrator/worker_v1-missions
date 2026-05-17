# worker_v1-missions

Toolkit for running [Factory-style missions](https://factory.ai) on top
of clawborrator. The orchestrator agent plans + scopes + spawns + checks;
workers and validators run as ephemeral worker_v1 containers, each
self-terminating after submitting a structured handoff.

Three roles, each backed by a spawn script + a prompt template:

| Role       | Script                  | Image                                            | Job                                                     |
|------------|-------------------------|--------------------------------------------------|---------------------------------------------------------|
| worker     | `bin/spawn-worker.sh`   | `ladder99/clawborrator-worker:latest`            | Implement one feature, commit, push, submit_handoff.    |
| scrutiny   | `bin/spawn-scrutiny.sh` | `ladder99/clawborrator-worker:latest`            | Run tests + lint + code review on the worker's commit.  |
| usertest   | `bin/spawn-usertest.sh` | `ladder99/clawborrator-worker-playwright:latest` | Boot the app, exercise the feature via Playwright.      |

All three use `CLAWBORRATOR_EPHEMERAL=1` so they self-terminate after
their handoff (requires `clawborrator-mcp >= 0.0.39` for the
`submit_handoff` MCP tool).

## First-time setup

1. **`~/.clawborrator-spawn.env`** exists on this host with
   `CLAWBORRATOR_TOKEN`, `CLAUDE_CODE_OAUTH_TOKEN`,
   `CLAWBORRATOR_HUB_URL` (mode 600). See
   [worker_v1-managed-probe](https://github.com/clawborrator/worker_v1-managed-probe)
   for the recipe.

2. **Docker available** with `/proc` + `/sys` readable.

3. **The target repo's PAT** (for `REPO_PAT`) has push access.

## Usage (orchestrator-driven)

The orchestrator agent reads [CLAUDE.md](./CLAUDE.md) and drives the
loop. It calls the spawn scripts with the per-feature env it has
assembled. You as the human don't invoke `bin/spawn-*.sh` directly;
you talk to the orchestrator over chat.

## Usage (manual smoke test)

Smoke-test a single role outside the orchestrator's control:

```bash
export MISSION_ID="smoke-1"
export ORCH_ROUTING="@clauderemote"   # send handoff to yourself
export REPO_URL="https://github.com/me/my-test-app"
export REPO_PAT="ghp_..."
export FEATURE_SPEC="Add a /health endpoint returning {ok: true}."
export ASSERTIONS=$'a1: GET /health returns 200\na2: response body is {ok: true}'

bin/spawn-worker.sh feature-health-1
```

You'll see a `<channel>` turn arrive at `@clauderemote` (you) with the
handoff JSON when the worker completes. Container disappears via the
self-terminate hook ~30 seconds after spawn.

## Running the orchestrator itself

The orchestrator runs as a long-lived clawborrator session (not
ephemeral). Two options:

**Option A: as your own session.** Open this directory in Claude Code
locally; the `.claude/` you set up reads `CLAUDE.md` as the playbook.
Then you talk to it directly in your TUI / orchard-chat.

**Option B: as a clawborrator-published agent.** Run a `worker_v1`
container against this repo with `CLAWBORRATOR_ROUTING_NAME=
missions-orchestrator` and publish it to the hub's agent registry
(`claw agents publish <handle>`). Then any operator can address it
via `mcp__clawborrator__dispatch_to_agent`. See
[hub_v1 agent-publishing docs](https://github.com/clawborrator/hub_v1/blob/main/docs/AGENTS.md)
(TODO).

## Handoff format

Every worker / validator submits a structured handoff via
`mcp__clawborrator__submit_handoff`:

```json
{
  "missionId":         "<correlation-id>",
  "fromRole":          "worker" | "validator",
  "featureId":         "<id>",
  "status":            "completed" | "partial" | "failed",
  "completed":         ["bullet of what was done", ...],
  "skipped":           [{"item": "x", "reason": "y"}, ...],
  "commandsRun":       [{"cmd": "...", "exitCode": 0, "stdoutTail": "..."}, ...],
  "issues":            ["bug found at ...", ...],
  "proceduresHonored": ["1", "2", ...]
}
```

The hub persists this as a `Handoff` tail event AND routes the
serialized JSON to the orchestrator as a turn input. The orchestrator
parses on receipt and decides what to spawn next.

## Adding a new role

Two new files: `templates/<role>-prompt.tmpl` and `bin/spawn-<role>.sh`.
Model both on the existing pair (e.g. scrutiny). Update CLAUDE.md to
call your role at the right phase.

## See also

- [worker_v1](https://github.com/clawborrator/worker_v1) for the base
  image + the ephemeral-worker pattern
- [worker_v1-managed-probe](https://github.com/clawborrator/worker_v1-managed-probe)
  for a simpler one-role example using the same toolchain
- [channel_v1](https://github.com/clawborrator/channel_v1) for the
  `submit_handoff` tool implementation
