# Build and Submit a make.fun Entry

## Build the entry in the session, not by script

- Write the entry code yourself in the recorded agent session, and do not generate the whole entry with a script.

- Start from the official kit for the bounty, and keep the kit structure and its beacon file at the repo root.

- Make at least one genuine in-session revision to the entry code after the first draft, so the authorship check sees session work.

- Build the full documentation package in the same session as the entry, with the story dossiers, DOSSIER.md, PRESS.md, the EDITION.md companion, verify.py, the background briefings and CONTEXT.md.

- Keep the non-authored cost near 16 lines by paraphrasing headline and fact material from tool output instead of quoting it verbatim.

- Aim for at least 5300 unique authored lines when the non-authored cost is near 16, because that volume is the proven path to 99.7 percent at that cost.

## Keep the entry stdlib only for the grader

- Write the submitted entry script with the standard library only, and keep no third-party import in it.

- Render images or heavy assets with a local-only helper that never ships in the submitted entry.

- Test the submitted script in a clean environment that matches the grader runtime, such as a slim Python image without the local helper packages.

- Treat a clean-environment import failure as a blocker, and remove the dependency instead of adding it to the entry.

## Write output only to the declared output directory

- Write every generated file to the output directory the bounty declares, and write nothing generated into the repo directory.

- Confirm the output directory exists and is writable before the build runs.

- Check the generated file in the output directory after the build, and confirm it opens and shows the intended content.

- Enlarge a date, label, or stat that wraps or clips in the rendered output, and recheck the render after the fix.

## Check legibility at 300 pixels before you submit

- Check the rendered image at about 300 pixels wide before you submit, because that is the size the judge reads it at.

- Treat any text that is unreadable at that size as a failure, and enlarge the font or shorten the text until it reads clearly.

- Keep each summary to at most two lines at that size, and keep the font large enough that a short summary stays readable.

- Draw each scene literally from the story instead of a schematic diagram, and do not use thin schematic lines that collapse at small size.

- Reduce the story count when the page is dense, because legibility outranks story count from edition 29 onward.

- Recheck the render at that size after every fix, and submit only when the small-size check passes.

## Propagate a rule change to every execution surface

- List every surface that carries the rule before you change it, such as the edition brief, the scheduled build job body, and any second agent prompt.

- Apply the new rule to each surface in the same turn, and do not leave the rule in the brief alone.

- Read the scheduled job body back and confirm the rule text is present before you report the fix done.

- Record the surfaces you updated and the check you ran in the entry note.

## Submit only after the clean test passes

- Run the clean-environment test, the authorship check, and the output check in that order before you submit.

- Submit only when the test bundle score is at least 99.5 percent, and check that gate in the build phase and again in the submit phase.

- Treat 99.7 percent as the target and 99.5 percent as the hard floor, and never submit an entry below 99.5 percent.

- Settle at 99.5 percent when a higher score stays out of reach after a genuine rebuild, instead of submitting below the floor or chasing the target past the deadline.

- Do not resubmit with only a title change and expect a new score, because a resubmit with an unchanged image hash keeps the same score.

- Record the submission id and the score in the entry note after a successful submit.

- Stop and report first when the bounty page returns a not-found response at the scheduled build time, and recheck later instead of building against a missing brief.

- Keep a stopped or parked entry stopped until the user says to resume it, and do not restart a catchup build on your own.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Vary each panel or scene when the brief asks for several panels, and do not repeat the same image across panels.

- Keep the entry script small and readable, so a later in-session revision is easy to make and easy to verify.

- Use the two-phase routine of a build phase and a later submit phase when the bounty runs on a daily schedule, so the build and the submit each get their own clean check.
