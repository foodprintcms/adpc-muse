# Muse hook: adpc-muse-events

The hook is the bridge between the adpc-muse event queue and Muse chats,
and the watcher self-healing / VM-replacement recovery path. The watcher
(plain Node) cannot create chats; this hook polls local state and wakes an
agent only when events are pending or local revival fails. Empty queue +
live watcher (or intentional stop) = `silent` = zero quota while idle.

Script: `adpc-muse-events.hook.sh`. It reads only local state under
`${ADPC_MUSE_HOME:-~/.adpc-muse}/state/` (events, desired, watcher pid) —
no secrets, no connector credentials. On revival it runs local commands
only (`adpc-muse install`, `systemctl start`, `adpc-muse watcher start`);
linear CLI auth is file-based. Protocol (verified against the local
Muse hook runtime, `~/hooks/runtime/hatch_hook_runtime.sh`): the script
runs with `#!/usr/bin/env bash`, `set -euo pipefail`,
`source "$HATCH_HOOK_RUNTIME"`, and ends with exactly one
`silent "reason" '{payload}'` or `wake "reason" '{payload}'` call, which
emits a `HATCH_HOOK_RESULT:{decision,reason,payload}` line. Hook scripts
live under `~/hooks/scripts/`, state under `~/hooks/state/`; new hooks
start disabled; dry-run before enabling.

Wake payload: `{"pending":N,"events":[{"id":...,"type":...,"issue_id":...}]}`,
plus `watcher_dead:{desired,error,instruction}` when revival failed.
Event types: `new_backlog_issue`, `issue_comment`, `doctor_failure`,
`test`. Handling instructions: `docs/prompts/coordinator.md` template 1.
For `watcher_dead`: run `adpc-muse install`, `adpc-muse doctor`, then
`systemctl start adpc-muse-watcher` (or `adpc-muse watcher start`), and
verify `adpc-muse watcher status` shows running=true.

## Install (agent, via Muse hooks tools)

1. Copy the script into place and make it executable:

   ```bash
   cp ~/workspace/adpc-muse/hooks/adpc-muse-events.hook.sh ~/hooks/scripts/
   chmod +x ~/hooks/scripts/adpc-muse-events.hook.sh
   ```

2. Register with `hooks.add`:
   - `id`: `adpc-muse-events`
   - `script_path`: `~/hooks/scripts/adpc-muse-events.hook.sh`
   - `poll_interval_secs`: `60` suggested (watcher polls Linear every
     5 min; 60 s hook poll adds at most ~1 min wake latency and costs
     nothing while silent). Shorter is pointless; much longer delays chats.
   - `prompt`: the wake agent instruction from
     `docs/prompts/coordinator.md` template 1 (handle each event, create/
     send chats, record map, ack after success; test = ack only).
   - `delivery`: omit to deliver to the chat where the hook is created, or
     set explicitly (`{surface:"main"}` or a side chat) if the user wants
     wake reports elsewhere. Ask/record the choice; don't guess silently
     if it matters.
3. `hooks.dry_run` with id `adpc-muse-events`. Inspect the decision:
   - No pending events → decision `silent`. This is the zero-quota check;
     verify it, don't assume it.
   - Then `adpc-muse events test` and dry-run again → decision `wake`,
     payload contains the test event id. Dry runs launch no agent and do
     not ack; ack the test event manually afterwards
     (`adpc-muse events ack <id>`) or let the first live wake handle it
     (ack only, no chat).
4. `hooks.enable` id `adpc-muse-events`. Confirm with `hooks.list` /
   `hooks.view` that it is enabled with the right script, interval, and
   delivery.
5. End-to-end verify: `adpc-muse events test`, wait one poll interval,
   confirm the wake agent acked it (`adpc-muse events list` shows done)
   and created no chat.

## Update / remove

- Script changes: edit the repo copy, re-copy to `~/hooks/scripts/`,
  dry-run, confirm still enabled (`hooks.update` preserves enabled state).
- Pause: `hooks.disable`. Remove: `hooks.remove`. While disabled, events
  queue and wait; re-enabling wakes on the backlog of pending events.

## Self-healing / replacement recovery

`/etc` resets on VM replacement, so the systemd system unit can vanish
while home persists. Every hook run, before the pending-events decision:

1. Read `state/desired.json` and watcher pid liveness. Liveness means
   the recorded pid is a live process whose cmdline is the watcher —
   a bare pid proves nothing after VM replacement, because home
   persists and the new VM can reuse the stale pid for an unrelated
   process.
2. `desired=running` + watcher dead → revive locally, zero quota:
   `adpc-muse install` (restores `/etc` unit + enable), then
   `systemctl start adpc-muse-watcher`, else `adpc-muse watcher start`.
   Revival is verified strictly: the recorded pid must differ from the
   pre-restart pid and be a live watcher process. A verification
   failure retries once immediately in the same tick and clears the
   throttle stamp so the next tick retries too. Success + no pending
   events = `silent`. Attempts throttled to once per
   3 minutes (`state/hook-restart-attempt.json`;
   `ADPC_MUSE_HOOK_FORCE_RESTART=1` bypasses, for tests).
3. Revival failure → `wake` with `watcher_dead` payload (above).
4. `desired=stopped` → never revive. `adpc-muse watcher stop` saves the
   stop decision before stopping; recovery must not undo it.

Exactly one `silent`/`wake` per run. If the hook is disabled, nothing
revives a dead watcher and events wait — that is the remaining gap.
