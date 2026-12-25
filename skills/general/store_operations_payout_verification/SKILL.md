# Store Operations Payout and Feature Verification

## Check the authoritative settings surface first

- Open the settings area that owns payouts before reporting payout status, rather than relying on an earnings overview, a sales page or a support helper answer.

- Check a second surface that should agree with the first, such as the earnings or payments list, and name both surfaces in the report.

- Search the settings, services and profile areas that could hold a feature before reporting that the platform removed it or that it cannot be enabled.

## Report absence only after that check

- Phrase an intermediate result as not found on the named surface, and hold any claim that a payout method is missing until the authoritative surface confirms it.

- Treat a prior recorded connected state as a reason to recheck the authoritative surface, not as a record the first incomplete check can overturn.

- Ask the user for bank, tax or other sensitive setup details only after the authoritative surface confirms the method is actually missing.

- Admit the earlier incomplete check in the same report when a fuller check reverses the status, and state the corrected status plainly.

## Confirm the masked destination safely

- Read only the masked account ending when you verify which account will receive payouts, and never open or repeat the full account number.

- Ask the user to confirm that the masked ending matches the account they expect before changing anything.

- Leave the payout method unchanged when the masked ending cannot be verified, and report that gap instead of guessing.

## Available connectors

- [Shopify](/opt/hatch/connectors/shopify/CONNECTOR.md) for store settings, payments and payouts for a Shopify store.

- [Stripe](/opt/hatch/connectors/stripe/CONNECTOR.md) for payment, balance and payout records where Stripe is the processor.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Reopen the live settings page after any payout change and report the status shown there, instead of reporting the form submission alone.

- Stop after the authoritative check when it confirms the setup is already complete, so the user is not led through a setup they do not need.
