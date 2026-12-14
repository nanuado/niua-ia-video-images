# Run a scheduled email queue safely

## Separate the queue from the journal

- Keep the pending queue and the sent journal in different files, and never treat the journal as the queue.

- Rebuild the pending queue as the approved total minus the journal entries, then check that the counts add up before you send anything.

- Dedupe by recipient address and message identity so a recipient already in the journal is never queued again.

- Verify the audience, the sender, the content and the batch size against the user approval before each batch, and keep the consent and exclusion rules from the outreach skill.

## Run one batch and stop cleanly

- Send only the batch size the user approved for that interval, and record each accepted send in the journal at once.

- Check the Sent folder or the connector status before you retry any send whose outcome is uncertain, so nobody receives a duplicate.

- On a quota or rate limit result, stop that run, record the partial progress, and let the next scheduled run continue from the journal.

- On a disconnected account or a missing browser, record the state and stop without changing the queue or the journal.

## Report only what changed

- Notify the user on the first block, on a state change, on completion, or when an action is needed, and stay silent on repeated identical blocks.

- Report how many were sent, how many remain, and the blocking reason in plain words, without message IDs or command details.

- Never report the sent journal as the pending queue, and never claim a batch finished when only part of it went out.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a smaller batch or a longer interval when quota blocks recur, and keep the same queue and journal so progress is not lost.

- Pilot the queue with a small approved segment first, then run the full queue only after the pilot sends cleanly.
