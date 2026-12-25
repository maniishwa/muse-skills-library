# Clean Up a Social Account in Bulk

## Verify the exact profile first

- Open the exact profile the user named and confirm it from the live screen before accepting, leaving or unfollowing anything, since one login can hold several profiles.

- Count each list before starting, friend requests, groups joined and pages or accounts followed, and report those counts so the scale is known before any promise about speed.

- Send no sign in code to a number or address the user says is not theirs, and use only the route the user approves, such as their own password entry in the live browser or a code to an address they own.

## Check for a bulk route before promising one

- Look for a select all or bulk option in the list itself and in settings before starting, and use it when it truly covers the whole list.

- Say plainly at the start when no bulk option exists and the work must go one by one, instead of promising everything at once and reporting the limit only after the user pushes for speed.

- Work in the order the user set, such as friend requests first, then groups, then pages, and keep going through the whole list without stopping between items.

- Leave untouched whatever the user did not name, such as friends already accepted or people followed, when only pages and groups were ordered out.

## Report counts, not assurances

- Report progress in counts per list, done and remaining, and name the list still running instead of a general assurance that work is going on.

- Confirm a list is empty from the live screen before calling that part finished, and say which part is still pending and what blocks it, such as a security check only the user can pass.

## Available connectors

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for reading the profile, friends, groups and pages before cleanup.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Facebook](https://www.facebook.com/) for friend request, group and page lists the connector cannot change. Carry the exact profile and the ordered lists into `browser.browse` and have it verify each list empty or report the remaining count.

## Alternatives for better results

- Finish one whole list and confirm it empty before starting the next, so progress stays countable and a block on one list does not hide the state of the others.
