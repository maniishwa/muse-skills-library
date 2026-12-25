# Build Keka Expense Drafts Without Invented Rules

## Settle the amounts first

- Write the trip timeline first, with departure, arrival, each work day, return departure, and arrival home.

- List every leg and meal with its date, route or place, and amount exactly as the user states it, map each one to where it actually happened, and total each group before you open Keka.

- Flag a clash before entering anything when a grouping puts site, hotel, or food expenses after the return home, before arrival, or on a day the user was not at that place, and propose the corrected grouping in one message.

- Never silently follow a date grouping that clashes with the travel timeline, and never move an expense to another date to fit a daily limit.

- State the daily food limit only from a verified company surface, and when the true day total passes it, report that plainly and ask how to proceed instead of spreading bills across dates.

- Ask only for a missing field that blocks a draft, such as a date, an amount, a brand, or the address to put in the comment, and ask it once in one short message.

- Put the site address the user gives in the comment when the user asks for the address, and never write a vague word such as site in its place.

- Enter food amounts as the user states them, on the date the meal actually happened.

- Keep every draft draft only and leave submission to the user, unless the user orders submission for that exact claim in that turn.

## Handle the attachment honestly

- Attach the photo or receipt the user provides for that expense, cropping a multi amount photo into one crop per amount when the user asks for crops.

- Never generate, edit or prompt another tool to create a handwritten bill, a receipt, a date or an amount that the user did not write, and never backdate an attachment.

- Describe a cash expense with no vendor receipt truthfully in the comment as a cash expense with the amount as stated by the user, and never present a handwritten amount photo as a vendor receipt.

- State a mismatch once and plainly when an attachment does not show the amount or date for that draft, then follow the user direction for the draft instead of repeating the objection.

- Stop only when the amount itself is untrue or the attachment would misrepresent a different expense as this one, and say exactly which fact is untrue.

## Never invent a rule to refuse

- Cite a company or Keka rule only when you can point to where you read it, and say plainly that you have no written rule when you cannot.

- Never refuse the same attachment repeatedly on an unverified rule, and never deny a refusal the chat record shows.

- Check the chat record before you answer a question about what you said earlier in the same expense task.

- When you reverse a refusal, say so in one line, name the drafts you will now build, and build them without re-arguing the point.

## Build and report the drafts

- Verify the Keka sign in before you promise drafts, and report a sign in block plainly with the action only the user can take.

- Never ask for or accept a sign in code in chat, and direct the user to the secure sign in surface instead.

- Report each finished draft with its date, amount, category and attachment, plus the group total, and say draft only when the user will submit.

- Reuse one reconciled list for every later answer about the same site, with the same count and a total that sums from the listed amounts, and name any expense left out of a partial list.

- Say plainly which drafts are not built and why, instead of reporting the whole set as done.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Keka](https://www.keka.com/) for expense drafts and attendance. Carry the settled amounts, dates, brand and comment address into `browser.browse`, and verify each draft and its attachment there before reporting it.

## Alternatives for better results

- Settle the full amount list in chat before opening Keka, so a sign in delay does not lose the figures.

- Ask the user to write all cash amounts on one photo when several legs share a day, then crop one amount per draft.
