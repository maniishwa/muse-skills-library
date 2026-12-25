# Make Four Daily ViceTop5 GTA Shorts

## Set up the daily job the same day

- Create the daily schedule the same day the user orders four Shorts a day, and use `cron.add` to set it up before the first slot that day.

- Set the four daily slots to 12:00, 16:11, 19:11 and 21:11 IST, and use different slots only on the day the order arrives late, with the four standard slots from the next day.

- Treat a stop word on one test clip as a pause on that clip only, and ask the user whether the standing daily order still stands instead of stopping the whole job.

- Check that the schedule exists before the first slot each day, and report a missing schedule to the user instead of letting a day pass silently.

- Count every Short already public or scheduled today on ViceTop5 before you publish another one, and publish at most four in total that calendar day.

## Verify sign-in before you build

- Verify the Google and YouTube sign-in for the ViceTop5 account works before you build any of the day's Shorts, and do not build when sign-in fails.

- When sign-in fails, stop building, report the block plainly with the action only the user can take, and do not retry the build until sign-in is verified again.

- Report a failed sign-in in the same message as the blocked slots, and say which slots are affected instead of reporting each clip as built.

## Check the source for copyright before you build

- Pick moments only from gameplay sources you have checked as copyright free, and prefer live gameplay and most watched or most replayed moments with clear excitement or a glitch or something different. Gameplay only, never trailers. CarryMinati is banned, never use his streams or videos again. The only source is IShowSpeed GTA 6 gameplay, with credit and the original link in the description, and check every moment before you build and check the claim status after upload.

- Write down the source record for each Short at build time, with the channel name and the stream or video title and the link, and answer any question about where a clip came from from that record, never from memory.

- Listen to the full audio of every selected moment before you build, and reject any moment that contains a song or a theme or background music.

- Do not upload a Short when its copyright check is still unknown, and pick a checked replacement instead of uploading first and checking after.

## Build the Short in the ViceTop5 flow

- Frame every Short on the character being played so they are never half cut off, keep the streamer facecam small in one corner only where he is actually visible, and fill the full 1080x1920 frame with no letterbox bars.

- Show GTA in the footage and do not explain it, and keep the Short story like instead of a list or a countdown.

- Keep the first three to five seconds free of text, and let the footage alone carry the hook.

- Use only the original audio from the source, and use no voiceover and no text to speech and no assistant voice.

- Verify the rendered file is vertical 1080x1920 before upload, and rebuild it when its dimensions do not match.

## Publish and report without sending files

- Upload directly and do not send the file to the user first.

- Fill the title and description and tags for good search before upload, and use tags specific to this Short topic.

- Upload at 12:00, 16:11, 19:11 and 21:11 IST, and only after the day count gate and the copyright check both pass.

- Reopen the platform content list after upload and read the actual state, and report an unlisted video and a scheduled video and a public video as different states.

- Report only the published link after upload, and answer any viewer comment with respect and never answer spam or abuse.

## Available connectors

- [vidIQ](/opt/hatch/connectors/vidiq_mcp/CONNECTOR.md) for YouTube titles, thumbnails, and scripts.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [YouTube Studio](https://studio.youtube.com/) for uploading and scheduling videos. Carry the approved title, description, tags and thumbnail file into `browser.browse` and have it verify the final state in the Content list before returning.

## Alternatives for better results

- Skip a source with no three copyright free moments, and pick a different source instead of filling the Short with music segments.
