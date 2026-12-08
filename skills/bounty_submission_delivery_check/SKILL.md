# Verify a Bounty Submission Delivery

## Get approval for this specific send

- Do not submit or send anything outside until the user explicitly approves that specific submission.

- Show the assembled package and the exact channel to the user before you ask for approval.

- Treat approval for one submission as approval for that submission only.

- Hold the filing and report the missing approval when approval is missing.

## Assemble the complete package before the first send

- List every evidence file the report needs before you send anything.

- Attach the full evidence package to the first send and send nothing until every file is ready.

- Check the program attachment policy before you attach anything by email.

- Match the report format to the channel and use plain text for an email report.

- Never promise evidence later with a can be provided line.

- Hold the filing and use a channel that accepts the package when the first channel rejects attachments.

- Ask the user for direction before you send anything when no channel accepts the full package.

## Verify the recipient before you report it sent

- Read the To header from the sent echo or from a read back of the sent message before you tell the user the report went out.

- Treat a matching thread id as proof of nothing about the recipient.

- Never use a reply action on a message from the Sent folder for a follow up.

- Send a follow up as a fresh message with the recipient address typed explicitly and the original subject prefixed by Re.

- Stop and correct the send when the To header names the user or yourself instead of the program.

## Verify the deliverable yourself

- Open every attached file yourself before you report the submission sent.

- Confirm each file opens and shows the intended content and stop when a file is empty or unreadable.

- Watch a proof video from start to finish before you report it sent and confirm it shows live capture with the requested address visible.

- Report the submission as sent only after the recipient check and the file check both pass.

- Record the sent message id and the verified recipient address in the filing note.

## Debug a rejected form one variable at a time

- Record the exact rejection text and the field values you sent.

- Change one field per attempt and keep every other field identical.

- Treat an untested size or format guess as unproven until a one variable attempt proves it.

- Shorten a long title before you blame an attachment when the form gives no field reason.

- Stop and report the last proven state when the form still rejects after the title and attachment checks.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for sending the report and reading back the sent message to verify its recipient.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- File through the platform form instead of email when the program offers one and accepts attachments there.

- Ask the user to send the report from their own account when the program requires a sender identity the agent cannot use.

- Hold the filing and rebuild the evidence package when a file is missing instead of sending a partial report and supplementing it later.

- Ask the user to approve the exact package and channel before any send.
