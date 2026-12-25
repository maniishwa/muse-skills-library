# IPO Price and GMP Clarity

## Anchor the price before any premium figure

- Open every IPO update with the company name, the price per share or the price band, and the lot size with the lot total, all in the first lines of the update.

- Add the grey market premium only after that anchor, and label it in the same sentence as an unofficial estimate that is not the share price.

- Give any implied listing figure as price plus premium when you quote it, and label it an estimate rather than an expected price.

- Never let a premium figure stand alone as a headline or a one line update without the price anchor beside it.

## Keep the other figures separate

- Report subscription multiples, opening and closing dates and the funds blocked period as separate labelled figures, so none of them reads as the price.

- Repeat the price anchor in a follow up update when the premium changes, instead of reporting only the change in the premium.

- Answer a user question about the price with the price per share first and the lot total second, and name the premium separately only when it changes the picture.

- Leave the apply or skip decision to the user, and state that allotment and any listing gain are not guaranteed whenever you quote a premium.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [National Stock Exchange of India](https://www.nseindia.com/) for the official issue price band, lot size and subscription figures. Carry the company name into `browser.browse` and verify the band and dates there.

- [BSE India](https://www.bseindia.com/) for the official issue details and subscription figures as a second exchange source. Treat premium figures from other sites as unofficial, because neither exchange publishes them.

## Alternatives for better results

- Read the exchange issue page or the prospectus summary when a news report and a premium tracker disagree on the price band or the lot size.

- Give the one line version as price, lot total and premium in that order when the user asks for a short update.
