# Informal Loan Ledger Verification

## Verify each payment from a dated source

- Re-read the loan ledger before giving payoff advice, and list each lender with principal, rate, interest accrued, amount actually paid, and the dated source for each payment.

- Treat a tracker entry, a note, or a monthly interest figure as interest accrued, not as a payment made, until a dated source confirms the payment.

- Never state that the user paid a lender when no dated source shows the payment, and say the payment is unconfirmed when the source is missing.

- Ask the user to confirm a payment before using it to change a payoff order or a pending balance.

## Keep competing totals separate

- Show each total with its source beside it when the notes total and the tracker total disagree, and do not merge them into one figure.

- Recompute monthly interest from principal and rate for each lender, and show the arithmetic beside the result so a wrong rate stays visible.

- Leave the choice of which total is authoritative to the user, and record that choice before the next payoff plan.

## Available connectors

- [Finances (Plaid)](/opt/hatch/connectors/plaid/CONNECTOR.md) for bank transactions that may confirm a payment.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Work from a simple worksheet with one row per lender when no statement exists, and update the paid column only after a dated source confirms the payment.

- Revisit the ledger after each confirmed payment, and recheck the payoff order before giving new advice.
