# Stop Scope Clarification

## Recognize an ambiguous broad stop

- Treat a stop, pause, or skip as ambiguous when it uses a broad word such as all work or everything and it does not name the routines, watches, jobs, or tracked items it covers.

- Treat a stop as specific when it names one routine, one asset, one lead, or one window, and act on that named scope at once without asking again.

- Treat a clear scope exit as a different case from an ambiguous stop. When an asset leaves agent control, a window closes, or a lead is cancelled, follow the watch scope exit method instead of asking for scope.

- Read the stop in the same conversation before you act, and check whether an earlier instruction already names the routines the user means.

## Clarify scope before you disable anything

- Ask one short question in the same turn, listing the long-running routines, watches, and cron jobs that are currently active, so the user can pick which ones stop.

- Pause new work while you wait for the answer, and leave every long-running routine, watch, and cron job running until the user confirms its scope.

- Do not remove a cron job, close a tracked item, or change a job body before the user confirms that item is in scope.

- Do not report any routine as stopped, paused, or disabled before you have confirmed its scope and performed the removal.

- When the user answers with a narrowed scope, repeat the narrowed list back in your confirmation and name only those items as stopped.

## Apply only the confirmed scope

- Disable only the routines, watches, and cron jobs the user confirmed, and leave every other routine running exactly as before.

- Close only the tracked items that belong to the confirmed scope, and record the reason for each closure in the same turn.

- Confirm the change once, naming what stopped and what continues, without adding another routine update.

- Treat a later explicit instruction that names one more item as a separate stop for that item only, and do not widen the earlier scope from it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a short resume list when the user returns, so stopped routines can restart from the confirmed list without re-asking scope.

- Ask at watch creation which routines belong together, so a later broad stop has a ready list to confirm against.
