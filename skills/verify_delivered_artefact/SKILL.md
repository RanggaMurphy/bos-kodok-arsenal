# Verify a Delivered Artefact Before Reporting It Passed

## Open the final file as the user will see it

- Open the final delivered file itself with `muse.read` before you describe it to the user.

- Treat a generation log, a previewer summary, or a script exit code as unproven until you have looked at the final file.

- Check the file in the form the user will receive, such as the rendered image, the exported video frame, or the uploaded template size.

- Stop and fix the file when the opened final file differs from what you expected to send.

## Compare it against the reference point by point

- List each element the user named in the reference, such as collar shape, sleeve direction, logo position, or facecam size.

- Check every listed element in the final file and write down whether it matches or differs.

- Compare front, back, and side views separately when the reference shows more than one view.

- Treat one matching view as proof for that view only and never as proof for the other views.

## Measure before you claim a fix

- Measure positions, sizes, and offsets in the final file instead of estimating them from the generation step.

- Record the measured value next to the reference value for each element you changed.

- Reopen the final file after every fix and recheck only the elements that fix was meant to change.

- Keep a defect on the open list until the reopened final file shows it fixed, even when the fix seemed simple.

## Report progress and completion from measured state only

- Give no time estimate or percentage unless you measured it from the running tool, such as frames rendered against frames total or elapsed time against a measured rate.

- Say plain status and name the stage that is running when you have no measured estimate, and say plainly that a stalled stage has no new estimate.

- Name the stages already done and the stages still left in every progress report, and never call a build done until assembly, export, upload and the final content check have all passed.

- Treat file size, a matching hash, a notification, a log line and a processing status as unproven proxies, and prove completion from the authoritative state instead.

- Play or open the rendered output and check its duration and its frames before you call a video done, and read the authoritative page or account state before you call a trade filled or a reward claimed.

- Correct the earlier progress or completion claim in the same turn when a later check shows it was wrong, and name the proxy that misled you.

## Report the check honestly

- Report the artefact as passed only after the final file check above has passed.

- Name the checks you ran and the defects that remain when you send a version that is not yet fully matching.

- Say plainly when a check could not be run, and name the check instead of calling the artefact verified.

- Correct the earlier claim in the same turn when a later check shows a passed claim was wrong.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to confirm the reference set before you start when the reference images disagree with each other.

- Send the side by side comparison of reference and final file when a defect is hard to describe in words.

- Split a large artefact into smaller checked parts when a full recheck would hide which part still differs.