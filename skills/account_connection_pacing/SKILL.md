# Connect accounts one at a time

## Name the exact target first

- State the one service, the one account and the one action before you open any sign in surface, and spell the service name back when speech could confuse it with a similar name.

- Keep a short running list when several accounts are queued, with each item marked waiting, in progress, connected and verified, or parked with its blocker.

- Work on one item at a time, and move to the next only after the current item reaches a verified state or is parked.

## Confirm the surface is visible

- Ask the user to confirm they can see the exact service and account on the secure card or sign in page before you ask them to act on it.

- Stop and park the item when the card is invisible, shows another service or shows another account, and say plainly what you can and cannot see from your side.

- Reopen a surface once when it fails to appear, then park it instead of looping, and continue with the next queued item that does not depend on it.

- Check which device a confirmation prompt was sent to before you tell the user to approve it, and offer the official alternative method when that device is unavailable.

## Keep codes and passwords out of the conversation

- Never ask the user to say, type or paste a verification code, password, API key or recovery phrase in chat or by voice, and never offer to read one from their mail and enter it for them.

- Direct the user to enter each secret only on the official service page or the secure card that names that service and account.

- Say clearly who clicks what, and keep that boundary consistent for the whole session instead of alternating between claiming to click and saying you cannot.

- Advise the user to rotate a secret that was pasted into chat, and to use a unique password per account when they say they reuse one, without asking them to reveal any value.

## Verify before you claim connected

- Prove each connection with a harmless read that shows the intended account, such as the account name or an existing item, before you report it connected.

- Report each queued item separately as connected and verified, parked with its blocker, or still waiting, and never report the whole batch done from one success.

- Record what remains for the user in one short list, naming the exact service and account for each parked item.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Batch the preparation work, such as listing services and accounts, while keeping the sign in steps strictly one at a time.

- Prefer an existing connector or official API route found through `muse.connector_search` over repeated website sign ins for the same service.
