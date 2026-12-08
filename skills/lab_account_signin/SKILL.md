# Sign In Lab Accounts in the Browser

## Sign in with Google through the account picker

- Click Continue with Google or Log in with Google when a site offers Google sign in.

- Pick the already signed in Google account from the chooser instead of typing anything.

- Never ask the user for a Google password when the account is already signed in to the cloud browser.

- Never present a secure sign in card for a Google sign in, because the card asks for a password the sign in does not need.

- Tell the browser task to click the Google button and pick the named account, and name the account in the task.

- Correct the browser task in the same turn when it asks for a password on a Google sign in, and send the corrected instruction at once instead of letting the task wait.

- Use the user takeover route only when the chooser does not list the account, and say plainly that the account is missing from the chooser.

## Give each lab account its own password

- Generate a fresh password for each lab account yourself when the user has told you to generate passwords.

- Save each password directly to that account hunt file with locked permissions, and never paste a password in chat.

- Use a different password for every test account, because one shared password across accounts can lock all of them as suspected credential stuffing.

- Verify that a password copies cleanly before you hand it to the user in any form, and regenerate it when special characters break the copy.

- Take activation codes and test passwords from the user email yourself instead of asking the user to pass them to you.

- Forward each generated password directly to the browser task through its question channel, and never present it through a secure vault card.

- Use the vault card only to correct a wrong autofill entry that the credential service put in the form, and never as the delivery route for a generated password.

## Keep two accounts in separate browser environments

- Park lab account A in one browser environment and lab account B in a second environment, and do not swap one login card between them.

- Remember that the vault holds one login per site, so a second account on the same site overwrites the first when you save it there.

- Keep the first session logged in when you create the second account, and accept that the first account cannot be logged in again later from the vault once it is overwritten.

- Check the Cloudflare or Turnstile gate on signup and login before you promise a lab, and stop and report the block when the gate rejects the cloud browser.

- Fetch an API token or key from the logged in session at once when the lane needs it, because a later login may be blocked by the same gate.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to create the account on their own device when the cloud browser gate blocks signup, and take over the live session from there.

- Build the lab through an API or shell signup when the site offers one, because that route avoids the browser gate and the password card entirely.

- Close a lane as environment blocked when neither the browser nor the user device can create the account, and record the gate instead of retrying it.
