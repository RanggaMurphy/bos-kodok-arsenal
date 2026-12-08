# Watch Scope Exit

## Recognize a scope exit

- Treat a transfer out of agent control as a scope exit in the same turn you learn about it.

- Treat a user release, a cancelled lead, a denied approval, a sold asset, a closed window, or an ended agreement as a scope exit even when the data feed still updates.

- Treat an asset that now belongs to the user personally as out of agent scope unless the user gives a new instruction that covers it.

- Decide scope before you fetch a fresh price, sale, or status update. A fresh update is not a reason to keep watching.

## Write the exit check into the job

- Write the scope owner, the exit triggers, and the removal steps into the job body when you create a watch, because a scheduled worker does not see the conversation.

- Make each run check scope before it fetches new data, and make the check use the state file that records ownership and window status.

- When a run detects a scope exit, remove its own job, close its tracked item, and report the closure once. Then stop without sending further asset updates.

## Stop the watch in the same turn

- List the jobs owned by the watch and remove every one of them in the same turn you recognize the exit.

- Close the tracked item for the watch at the same time you remove its jobs, and record the reason for closure in the state file.

- Confirm the removal once, without another asset update, and name only what stopped and what, if anything, remains for the user to handle personally.

- Do not leave a job running for a later manual cleanup, and do not keep a watch alive quietly while you wait for the user to notice it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask at watch creation what counts as an exit when the exit condition is ambiguous, and record that answer in the state file.

- Offer a short personal handoff note when an asset moves to user control, so the user can continue manually without an agent watch.
