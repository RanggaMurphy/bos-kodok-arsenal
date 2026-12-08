# Verify a Payout Contact Before You Set It

## Use only a payout contact the user confirmed

- Ask the user for the payout email, wallet address or account name when you do not already have a user confirmed record for that payment rail.

- Never infer a payout contact from the login email, the account email or a similar looking address.

- Treat two addresses that differ by one word or prefix as different contacts and stop to ask which one is the payout contact.

- Record the source of the payout contact in the setup note with the date you confirmed it.

## Read the profile back before you report it set

- Open the payout or profile page after you save the contact and read the stored value back.

- Compare the stored value character by character with the confirmed contact and correct it before you report anything.

- Report setup as complete only after the read back matches and name the payment rail in the report.

- Keep a payout contact out of any skill, template or shared note and read it from the user confirmed record each time you need it.

## Check the account identity first in a shared lab

- Read the profile email or account id that a pasted token or session belongs to before you use it.

- Treat a failed call as a connection or revocation problem only after the profile identity matches the account you meant to use.

- Stop and ask when the profile identity names a different account from the one in your plan.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for reading a payout confirmation the user sent by email.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to enter the payout contact themselves when the platform hides the stored value after saving.

- Leave the payout field blank and record it as pending when the user has not confirmed a contact for that rail.

- Use a platform form instead of email when the platform offers one and shows the stored payout contact on screen.
