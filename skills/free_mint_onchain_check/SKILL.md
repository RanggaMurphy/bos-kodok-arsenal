# Verify a Free Mint On Chain First

## Check the contract before the site

- Read the mint page only to find the contract address and the claimed terms.

- Read the page body before you claim a project site or source exists, and confirm the claimed material is actually present on the page.

- Never treat an HTTP status code alone as proof that a site or source exists, because a parked or empty page can also return 200.

- Treat a parked domain, an empty page, or a page that redirects to a registrar or parking page as an unverified source, and report it as unverified rather than as a published source.

- When a later check shows a cited site was unverified, correct the recommendation in the same turn and say plainly what was wrong.

- Query the contract for the open flag, the total supply, and the total minted before you describe availability.

- Query the free quota and the remaining free supply separately from the total remaining supply.

- Query eligibility for the agent wallet itself, including any per wallet mint count and any Agent ID gate.

- Treat a countdown, a front page claim, and a progress bar as unproven until the contract reads agree with them.

- Treat a stale front page as a warning sign and recheck the contract window and the contract address from the live page.

## Verify the exact price and token before you report

- Read the mint quote and the mint value from the contract for this wallet before you call a mint free.

- Check the agent gas balance before you promise a mint and state the shortfall plainly when gas alone does not cover it.

- Simulate the claim or mint call when a simulation is available and treat a revert as unavailable rather than as a retry signal.

- Read a token balance only from the token contract named by the claim itself and compare that address character for character with the address you checked.

- Correct a balance report in the same turn when a second check shows the first check used a different contract.

## Report a sold out lead once and stop

- Report a sold out supply, an exhausted free quota, or a failed eligibility check once with the contract reads that prove it.

- Do not set a continuing watch for a sold out lead and do not promise a later mint from the site display alone.

- Allow a dated recheck only when the user explicitly approves it and a stated reason exists, such as a possible contract change, and record that reason with the recheck.

- Keep a paid route out of a free mint report unless the user explicitly asks for the paid route and you have verified its price and balance separately.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Read the project rules for a gate that blocks later mints after a free quota ends, because a remaining paid supply does not mean an unminted wallet can still mint.

- Check an unverified contract with extra care and keep the preview gate before any signature or execution.

- Ask the user for a fresh contract address when the page and the contract disagree, rather than reusing an address from an earlier lead.
