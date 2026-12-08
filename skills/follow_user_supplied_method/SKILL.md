# Follow the User Supplied Method

## Read the supplied method first

- Read the skill, repo, or workflow the user supplied with `muse.read` before you plan the build.

- Name the mode, engine, and key rules the supplied method requires in your first plan for the task.

- Search with `muse.skill_search` when the supplied method points to a skill already installed, and read that skill before you start.

- Treat a supplied method as the default route even when a house method looks faster or more familiar.

## Use its mode and engine exactly

- Build with the mode the supplied method names, and use the engine it names for that mode.

- Do not replace its engine with a local render, a script, or a house pipeline unless the user approved that replacement.

- Keep its frozen blocks, prompt contracts, and character locks verbatim across every part of the build.

- Stop and ask the user when a step in the supplied method cannot run here, and name the step that cannot run.

## Freeze the locked choices before you build

- Write down every locked choice the user already set, such as voice, watermark, subtitle language, style, and end card, before you build.

- Keep each locked choice unchanged through every revision until the user changes it in their own words.

- Check each locked choice in the finished work before you report the work ready, and name any choice you could not check.

- Treat a new user correction as a change to the locked list, and record it before the next build.

## Surface a conflict before you deviate

- Tell the user when the supplied method conflicts with a house rule, a missing tool, or a locked choice, and wait for their answer before you deviate.

- Offer the closest route that still follows the supplied method when the exact route is blocked, and name what differs.

- Never present a substitute method as the supplied method, and never claim you followed it when you used another route.

- Correct the earlier claim in the same turn when a later check shows you deviated from the supplied method.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to confirm the locked list at the start when their messages name the same choice in different ways.

- Build one small part with the supplied method first when the full build is long, and confirm the method matches before you build the rest.

- Keep the supplied method beside the finished work in your notes, so a later revision starts from the same method.
