# India Rail Tatkal and Running Day Checks

## Compute the Tatkal date from the train origin

- Find the date the train leaves its origin station before you state any Tatkal opening date or time.

- Use one day before that origin departure date as the Tatkal opening date when the user boards at a later station, even when the boarding date falls on a later calendar date than the origin departure.

- State the origin departure date, the boarding date and the resulting Tatkal date together in the report, with AC opening at 10:00 AM IST and Sleeper opening at 11:00 AM IST named separately when both classes are in play.

- Correct any earlier Tatkal date in the same turn you discover that the origin date differs from the boarding date, and name the trains whose window has already opened.

## Check the train on the exact travel date


- Check whether the train runs on the exact boarding date before presenting it as an option, rather than relying on a weekly running pattern alone.

- Treat waitlist figures as live and date specific, and name the class when you report them.

- Note that a boarding station quota can differ from the general quota, and say that the booking site gives the final figure for that station.

## Prepare the booking prerequisites


- Tell the user before the Tatkal window opens that online Tatkal booking needs an IRCTC account authenticated with Aadhaar, and give the exact menu path when you know it.

- Set any reminder for a time before the relevant Tatkal opening for the fallback train, not for the opening itself.

- Leave the booking itself to the user order for that specific train and date, and report only the trains and windows you actually checked.

## Available connectors


- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for existing rail confirmations and booking mails.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [IRCTC](https://www.irctc.co.in/) for live Tatkal availability and booking. Carry the train number, the boarding station, the travel date and the class into `browser.browse`, and verify the origin departure date and the quota shown there.

## Alternatives for better results

- Check a boarding at an earlier station on the same train when the preferred station quota is exhausted, and compare the extra road or local train leg it needs.

- Line up one fallback train with a later Tatkal window before the first window opens, so a missed window does not end the search.
