# Video Finishing and Publish Verification

## Check captions cover the whole video

- Compare the last caption end time against the full video duration before calling a build finished.

- Report the caption coverage in numbers, such as the covered seconds against the total seconds, when you hand the video over.

- Patch only the missing stretch when the user asks for a fix instead of a rebuild, and leave the approved rest of the video untouched.

- Match the existing caption style exactly in any patch, including wording size, placement, background and line count, so one video keeps one caption style from start to end.

## Align captions to the spoken words

- Build each caption from the actual speech timing for that line, never by dividing the video duration into equal slices.

- Check caption sync at sample points through the video, such as early, middle and late, and confirm the words on screen match the words being spoken at that moment.

- Check caption sync at scene and beat changes as well as at early, middle and late sample points, and fix any drift found at a change before upload.

- Report the sample points you checked when you hand the preview over, and fix the timing from the speech before upload when any sample drifts.

- When you patch captions, recheck the patched stretch against the speech, not only its end time against the total duration.

## Copy a thumbnail pattern from the actual reference

- Open the actual reference thumbnail before designing one in its style, and describe its layout, background, text and placement from what you see.

- Copy the pattern with the video's own title, numbers and character or subject, and never propose using the other creator's thumbnail itself.

- Prefer the simple pattern the reference uses over an elaborate illustrated scene when the two differ.

## Finish the metadata before upload

- Fill the tags field with tags specific to this video's topic, and check whether the box still holds only channel default tags.

- Keep hashtags in the description separate from the tags field, since one does not replace the other.

- Confirm the title, description, tags and thumbnail are all set before reporting the upload as ready.

## Verify the preview before handing it over

- Watch and listen to the whole preview file before calling a build ready, and never judge a video from still frames alone.

- Check the opening second by second before handing the preview over, and report the first voice time and the first caption time in numbers.

- Rebuild the opening captions from the actual first voice time when the first caption starts before the first spoken word, instead of shifting the audio alone.

- Save a corrected preview under a new filename, never by overwriting the file the user already received, and recheck the opening of the new file before sending it.

- Check that the preview duration matches the duration you claim, and that voice runs through the whole file without gaps, stutter, or a silent stretch.

- Check that the render runs at a steady frame rate with no concat break, and that the scene count and scene changes match the style approved for that channel.

- Check the picture quality in motion, not only in a still, and flag low quality artwork before handover.

- Report the checked duration, the voice check, and the scene count in numbers when you hand the preview over, and say plainly which check was skipped when you could not do it.

## Verify the publish state where it counts

- Treat a scheduling or publish dialog as an attempt, not as proof, and reopen the platform's content list afterwards to read the video's actual state.

- Report an unlisted video, a scheduled video and a public video as different states, naming the scheduled time and timezone only after the list view confirms them.

- Say plainly that the final check was skipped when you could not do it, rather than declaring the schedule certain.

- Complete the follow-on steps the user has approved, such as the pinned comment or a community post, only after the list view shows the video public, and confirm each one is live.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

### When available

- These connectors depend on the user's channel or devices. `muse.connector_search` shows which ones this session has.

- [vidIQ](/opt/hatch/connectors/vidiq_mcp/CONNECTOR.md) for YouTube titles, thumbnails and scripts.

## Websites

- [YouTube Studio](https://studio.youtube.com/) for uploading and scheduling videos. Carry the approved title, description, tags and thumbnail file into `browser.spawn_task` and have it verify the final state in the Content list before returning.

## Alternatives for better results

- Run this checklist as a single pass right before upload, while the caption file, thumbnail and metadata are still open and cheap to fix.

- Show the user the verified end state, such as the Content list status or the live link, instead of a summary of the steps you attempted.
