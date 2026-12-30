# Desktop Pet Media Packaging

## Lock the constraint list first

- Extract every user constraint into a checklist before generating anything. Record the exact clip count, language, audio source, duration target, visual form, named attributes, motion, sound or silence, background treatment, and final file format.

- Treat stated counts as exact. Deliver exactly the number of clips the user asked for, with no bonus clip, alternative take, or extra line inside the pack unless the user asks for one.

- Record the visual form exactly as the user states it, such as head only or full body. Do not substitute a different form, and regenerate in the corrected form only when the user corrects it.

- Verify every quoted line against a transcript, quote page, or source file before calling it a classic or original line. Label an invented paraphrase as invented, never as a quotation.

- State the copyright level before downloading copyrighted audio or imagery for personal use. Name the rights holder when known, and say that personal noncommercial use carries no licence and low practical risk rather than zero risk. Set the red lines against commercial use and public distribution, and get the user go-ahead before packaging.

## Source and cut the voice clips

- Prefer the source the user named. When the user asks for original recordings and no synthesis, search character wikis, file pages, and transcripts for a real audio file or a video passage containing the exact line.

- Say plainly when only a video source exists and no standalone audio file can be found. Ask the user for the video link or file instead of claiming the clip is ready.

- Cut clips to trigger length with `ffmpeg` through `muse.exec`. Aim for short clips of a few seconds or less unless the user states a different range.

- Honour a user-reported speech start time. Cut from that second, remove any preceding speaker or silence the user identified, and keep only the requested speaker.

- Verify the content of every cut clip before packaging. Check the duration with `ffprobe` and transcribe the clip to confirm the spoken words match the requested line. A correct filename is not evidence, because a mis-cut clip can carry the right name.

- Use synthetic voice only as an explicitly labelled placeholder when the original recording is not found. Never mix a synthetic clip into a pack silently, and never use a language the user has rejected.

## Generate and verify the visuals

- Pass the user request verbatim to `media.generate_image` or `media.generate_video` as those tools require. Take every constraint from the user wording itself, and add no preservation clauses, style words, or constraints of your own.

- Treat an animated requirement as a format requirement. Deliver a multi-frame GIF or a video file, never a static image, and confirm the frame count is greater than one before reporting success.

- Treat a silent requirement as a stream requirement. Strip the audio track with `ffmpeg` and confirm with `ffprobe` that no audio stream remains, because generated video can contain speech in a language the user rejected even when silence was requested.

- Treat a transparent background as an alpha requirement. Confirm with `python3` and PIL that transparency is present, through an alpha channel or GIF transparency, that corner pixels are transparent in the first, middle, and last frames, and that background pixels stay stable across frames so the background does not flash.

- Inspect the final visual with `muse.read` and confirm every named attribute is present and recognisable. A generic substitute for a named weapon, garment, or feature fails the checklist.

- Report technical checks as technical checks only. Leave qualities such as majestic, fierce, or lifelike to the user judgement, and present the result for acceptance instead of declaring those qualities verified.

## Verify the whole pack before reporting

- Run the full checklist item by item with real command output before reporting completion, using the checks named in the sections above.

- Report done only when every checklist item passes. When any item fails, report a partial result, name the failing item and its exact deviation, and state the next fix.

- Never substitute one passing dimension for a missing one. A transparent static image does not satisfy an animated requirement, and an animated opaque file does not satisfy a transparency requirement.

- Recount the package after every repack. Remove superseded versions and any file in a rejected language, then list the zip contents again so the delivered count matches the checklist.

- Deliver the finished files in the same reply and list each clip duration and each verification result concisely next to it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to supply the video link or file that contains a missing line, then cut the exact seconds the user reports.

- Offer a simpler silent pose chosen by the user when a requested action generates unwanted speech or unconvincing motion. Strip the audio and verify the result before delivering it.

- Transcribe a doubtful clip with the route in [Transcribe Recordings](/opt/muse/skills/transcribe-recordings/SKILL.md) and recut it when the words do not match the requested line.
