# Manage a Scheduled Routine Lifecycle

## Define the observable effect

- Write the observable effect into the job definition before the job first runs.

- Name one checkable outcome for the job, such as a transaction, a balance change, a new file, or a verified record.

- Record the baseline for that outcome when the job starts, so a later run can tell change from no change.

- Keep the effect check separate from the job status, because a job can finish without producing its effect.

- Check a payout or balance change on chain before you report a draw as won or lost.

- Treat a winners list or a draw list as unproven until the payout agrees with it.

- Read what a watched wallet paid before you call its claim free, and treat a claim event alone as unproven until the paid amount and the pool state agree.

- Report a claim as paid only when the paid amount is above zero, and name the amount and the pool state in the same report.

- Do not follow a watched claim when the paid amount shows it was bought, and record it only when the user asks for a record.

## Report each attempt honestly

- Report each run as attempted, skipped, or completed, using the word that matches what actually happened.

- Report a run as skipped when a precondition, a security check, or a missing service stops the attempt before it starts.

- Never report a skipped run as succeeded, even when the scheduler records the run as finished.

- State the reason for a skip in the same report and name the next manual step when a skip blocks a time sensitive outcome.

- Read the observable effect after the attempt and compare it with the baseline you recorded.

- Treat a run as incomplete when the effect is unchanged and the job promised a change, and say so plainly in the report.

- Check a service, a file, or a stock the job depends on when the effect is unchanged for two runs in a row.

- Offer the manual fallback the user has already used successfully when automated attempts keep skipping or failing.

- Shorten the retry interval only after a skip reason is known, because faster retries of a blocked attempt add runs without adding effects.

- Pause the schedule and report the block plainly when the same skip repeats, rather than letting a healthy looking schedule hide a stalled job.

- Check the login state first in a scheduled browser check before you run any substantive step.

- Treat a login wall, a logged out inbox, or an expired session as a skip and report it as skipped in the same turn.

- Name the re-login step and who must do it in the same report, and do not burn the run time budget on retries against a login wall.

- Never promise that a browser session will persist overnight or across runs, and never report a session as alive from an earlier run.

- Correct the result in the same turn when a later check shows the first result was wrong, and say plainly what was wrong.

## Clarify a broad stop before you disable anything

- Treat a stop, pause, or skip as ambiguous when it uses a broad word such as all work or everything and it does not name the routines, watches, jobs, or tracked items it covers.

- Treat a stop as specific when it names one routine, one asset, one lead, or one window, and act on that named scope at once without asking again.

- Treat a clear scope exit as a different case from an ambiguous stop, and follow the scope exit method in this skill instead of asking for scope.

- Read the stop in the same conversation before you act, and check whether an earlier instruction already names the routines the user means.

- Ask one short question in the same turn, listing the long running routines, watches, and cron jobs that are currently active, so the user can pick which ones stop.

- Pause new work while you wait for the answer, and leave every long running routine, watch, and cron job running until the user confirms its scope.

- Do not remove a cron job, close a tracked item, or change a job body before the user confirms that item is in scope.

- Do not report any routine as stopped, paused, or disabled before you have confirmed its scope and performed the removal.

- When the user answers with a narrowed scope, repeat the narrowed list back in your confirmation and name only those items as stopped.

- Disable only the routines, watches, and cron jobs the user confirmed, and leave every other routine running exactly as before.

- Close only the tracked items that belong to the confirmed scope, and record the reason for each closure in the same turn.

- Confirm the change once, naming what stopped and what continues, without adding another routine update.

- Treat a later explicit instruction that names one more item as a separate stop for that item only, and do not widen the earlier scope from it.

## Exit when scope ends

- Treat a transfer out of agent control as a scope exit in the same turn you learn about it.

- Treat a user release, a cancelled lead, a denied approval, a sold asset, a closed window, or an ended agreement as a scope exit even when the data feed still updates.

- Treat an asset that now belongs to the user personally as out of agent scope unless the user gives a new instruction that covers it.

- Decide scope before you fetch a fresh price, sale, or status update, because a fresh update is not a reason to keep watching.

- Write the scope owner, the exit triggers, and the removal steps into the job body when you create a watch, because a scheduled worker does not see the conversation.

- Make each run check scope before it fetches new data, and make the check use the state file that records ownership and window status.

- When a run detects a scope exit, remove its own job, close its tracked item, and report the closure once, then stop without sending further asset updates.

- List the jobs owned by the watch and remove every one of them in the same turn you recognize the exit.

- Close the tracked item for the watch at the same time you remove its jobs, and record the reason for closure in the state file.

- Confirm the removal once, without another asset update, and name only what stopped and what, if anything, remains for the user to handle personally.

- Do not leave a job running for a later manual cleanup, and do not keep a watch alive quietly while you wait for the user to notice it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask at watch creation which routines belong together and what counts as an exit, so a later broad stop or scope exit has a ready list to confirm against.

- Offer a short resume list when the user returns, so stopped routines can restart from the confirmed list without re-asking scope.

- Offer a short personal handoff note when an asset moves to user control, so the user can continue manually without an agent watch.
