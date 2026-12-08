# Verify a Scheduled Job by Its Effect

## Define the observable effect

- Write the observable effect into the job definition before the job first runs.

- Name one checkable outcome for the job, such as a transaction, a balance change, a new file, or a verified record.

- Record the baseline for that outcome when the job starts, so a later run can tell change from no change.

- Keep the effect check separate from the job status, because a job can finish without producing its effect.

## Report the attempt honestly

- Report each run as attempted, skipped, or completed, using the word that matches what actually happened.

- Report a run as skipped when a precondition, a security check, or a missing service stops the attempt before it starts.

- Never report a skipped run as succeeded, even when the scheduler records the run as finished.

- State the reason for a skip in the same report and name the next manual step when a skip blocks a time sensitive outcome.

## Check the effect before you close the run

- Read the observable effect after the attempt and compare it with the baseline you recorded.

- Treat a run as incomplete when the effect is unchanged and the job promised a change, and say so plainly in the report.

- Check a service, a file, or a stock the job depends on when the effect is unchanged for two runs in a row.

- Offer the manual fallback the user has already used successfully when automated attempts keep skipping or failing.

## Verify the money side before you report a result

- Check the payout or balance change on chain before you report a draw as won or lost.

- Treat a winners list or a draw list as unproven until the payout agrees with it.

- Correct the result in the same turn when a payout check shows the list was wrong, and say plainly what was wrong.

- Read what a watched wallet paid before you call its claim free.

- Treat a claim event alone as unproven, and check the paid amount and the pool state before you label the claim.

- Report a claim as paid when the paid amount is above zero, and name the amount and the pool state in the same report.

- Do not follow a watched claim when the paid amount shows it was bought, and record it only when the user asks for a record.

## Treat a browser session as expired until you prove it is alive

- Check the login state first in a scheduled browser check before you run any substantive step.

- Treat a login wall, a logged out inbox or an expired session as a skip and report it as skipped in the same turn.

- Name the re-login step and who must do it in the same report, and do not burn the run time budget on retries against a login wall.

- Never promise that a browser session will persist overnight or across runs, and never report a session as alive from an earlier run.

- Offer the manual re-login the user has already used successfully when the check keeps meeting a login wall.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Shorten the retry interval only after a skip reason is known, because faster retries of a blocked attempt add runs without adding effects.

- Pause the schedule and report the block plainly when the same skip repeats, rather than letting a healthy looking schedule hide a stalled job.
