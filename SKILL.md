# BJJ Mannequin Technique Video

## When to use

- Use this workflow when you want to turn a live-action Brazilian Jiu-Jitsu instructional clip into a clean, anonymized study loop featuring faceless mannequins in blue and gray gis on a pure black background with a reflective black floor.

- Use it when mechanical accuracy matters as much as visual polish, so grips, hooks, weight transfer, and momentum match the source video frame for frame.

- Skip generation and reject the clip whenever the source footage hides key limbs, moves the camera mid-rep, or interrupts the technique with coaching pauses.

## Capability roles

- Segment scanner: requires a vision LLM that reads a high-resolution contact sheet image and returns strict JSON with segment timestamps, camera notes, and limb visibility judgments. Our reference stack used MiniMax M4 at max effort as first choice (strongest judgment, detailed camera notes, accurate occlusion calls, and leg-cropping warnings in about 12 minutes), GPT-6.3 Astra via API as fallback (16 seconds and 4545 tokens, accurate rep count, but optimistic visibility calls and a weaker rear-angle pick), and Kimi K3.1 Pro as tiebreaker (about 3 minutes with accurate occlusion calls and rep selection). Substitute any strong reasoning vision LLM that handles tiled images and strict JSON output, paired with a faster vision model as fallback and a second vision model as tiebreaker.

- Anchor image editor: requires an image edit model that restyles a single frame into mannequins while keeping pose, grips, body positions, and camera perspective locked. Our reference stack used Nano Banana via agy, which preserved pose and color assignment accurately across three test frames. Substitute any instruction-following image-to-image editing model or pose-conditioned restyling pipeline that holds spatial geometry and camera angle steady while changing attire, materials, and lighting.

- Motion transfer video model: requires a reference-video restyling or motion-control video model that accepts both a driving reference video and a styled anchor image while preserving timing and body contact. Our reference stack used MiniMax-H3 in reference-video plus reference-image mode, which produced one complete and one incomplete take in our two-take reference test, so plan on two takes per clip. Substitute other video-to-video, reference-video restyling, or motion-control models that support both a driving clip and a visual anchor frame.

- Local ffmpeg: requires a local ffmpeg build with libx264 and the minterpolate filter for contact sheet extraction, tight trimming, first-frame capture, speed ramping, optical-flow interpolation to 60fps, and normal plus slow-motion replay assembly. Our reference stack used local ffmpeg and produced one verified 1280x720 60fps final clip of 14.5 seconds and 1.7 MB. Substitute any current ffmpeg build or equivalent video tool that supports variable speed ramps and motion-compensated frame interpolation.

- Frame-by-frame QA reviewer: requires a human reviewer or a vision-capable agent that compares extracted output frames directly against the source driving clip for contact continuity, momentum, orientation, and anatomy. Our reference stack paired agent frame-by-frame inspection with human final review. Substitute any disciplined reviewer who inspects source and generated frames side by side rather than judging only from normal-speed playback.

## Select the right source clip

- Confirm that every key limb for the technique, including hooks, grips, and pivot hips, stays visible across setup, initiation, apex, and finish.

- Reject the clip immediately if you cannot track the key limb on the apex frame, and do not spend generation quota trying to rescue it.

- Require a static camera with both grapplers fully inside the frame and clear margin around the apex of the sweep or transition.

- Choose one continuous demonstration with no coaching stops, mid-rep explanations, or camera cuts.

- Prefer footage with clear color separation between the gis and the mat so body edges stay distinct.

- Prefer a 45-degree front-side or open-side camera angle positioned slightly above the mat so you can see into the space between hips and legs.

- Treat occlusion as fatal at clip selection time, because extra keyframes and stronger prompts cannot restore hidden mechanics and only introduce extra limbs or broken timing.

## Extract a contact sheet and scan segments

- Extract a contact sheet locally with ffmpeg using a command such as `ffmpeg -i src.mp4 -vf "fps=1/2,scale=320:180,tile=7x7" -frames:v 1 sheet.jpg` for one sheet, or an output pattern such as `sheet-%03d.jpg` for multiple sheets, adjusting frame rate and tile dimensions to match the source duration.

- Send the contact sheet image to your segment scanner instead of raw video, because some vision APIs reject direct video uploads outright (our fallback API rejected three video formats in testing).

- Pass the scanner the sampling metadata with the image, covering sheet start time in seconds, sampling interval, grid dimensions, row-major reading order, and sheet number, because the cells carry no burned-in timestamps. Require JSON only, with explicit keys per segment for rep, start_s, end_s, camera_angle, segment_type (instruction or demonstration), hook visibility fields, occluded_intervals, and recommended_segment with start_s and end_s, all timestamps in seconds from the source start.

- Run slower high-reasoning scanners asynchronously in the background so scanning does not block other preparation work.

- Verify every recommended boundary against extracted source frames yourself, because scanners often include setup or explanation padding, and lock cut points within 0.5 seconds of the real motion.

- Run your tiebreaker vision model or inspect apex frames directly whenever a fast fallback model reports a borderline visibility call such as partially visible.

## Tight trim and extract the first frame

- Trim the driving clip down to the active technique only, cutting out verbal explanation and long motionless holds, and target a 5 to 7 second duration.

- Encode the trimmed clip at 24fps with no audio using ffmpeg, for example `ffmpeg -ss <start> -i src.mp4 -t <dur> -vf fps=24 -an -c:v libx264 -pix_fmt yuv420p driving.mp4`.

- Extract the exact first frame of the trimmed clip for anchor editing using ffmpeg, for example `ffmpeg -i driving.mp4 -frames:v 1 f0.png`, taken from the trimmed clip itself so frame selection matches exactly.
- Always extract and restyle the exact last frame as a second anchor image. The finish pose (armbar lock, sweep top position) is where generated motion most often fails to form; a fixed end anchor constrains it. Verified 2026-12-13: a Kimura-counter clip without an end anchor ended without the armbar formed; with the end anchor the trapped arm, wrist control, and leg pin matched the source.
- For complex moves, add mid-action keyframe anchors (grip established, lift apex, mid-roll) up to the model's reference-image limit. Keyframe anchors constrain visible poses only; they cannot recover occluded limbs.
- For longer or multi-phase techniques, generate in steps: split the driving clip by phase, fix start and end anchors per segment, feed each segment's generated last frame as the next segment's start anchor, verify contact per segment, then concatenate.

## Generate and QA the anchor image

- Prompt your anchor image editor to preserve the exact pose, body positions, grips, and camera angle from the source frame without drift.

- Specify exact mannequin styling in the anchor prompt: make the bottom grappler a faceless mannequin in a blue gi with a white head, white hands, and white feet, and make the top grappler a faceless mannequin in a gray gi with a black head, black hands, and black feet.

- Specify the studio look and integrity rules in the anchor prompt: pure black background, reflective black floor, subtle cyan rim lighting, clean anatomy, no text, and no logos.

- Inspect the generated anchor image before spending video generation credits, checking specifically for swapped hand or foot colors, wrong grips, anatomical defects, or pose and camera shifts.

- Regenerate the anchor image until every detail is clean, because the motion transfer model will faithfully carry anchor mistakes across the entire generated video (such as a miscolored hand persisting in every frame).

## Run motion transfer with two takes

- Pass the trimmed driving clip as the reference video and the verified anchor image as the reference image, targeting settings such as 6 seconds, 768p, and 16:9 as supported by your model.

- Emphasize contact continuity in the motion transfer prompt: instruct the model to reproduce exact source timing and camera framing frame by frame, keep key contact points attached throughout (for example, keeping a hook foot pressed against the inner thigh while lifting), roll bodies continuously without separation, and follow the same momentum into the top position.

- Add explicit motion and anatomy guards to the prompt: forbid movements that are known failure modes for this technique but absent from the source (for a butterfly sweep, sitting up, crawling, or standing up), require two arms and two legs per grappler with no extra limbs, and forbid text or logos.

- Submit each generation job and retain its task ID or handle when the API provides one, poll asynchronous jobs to completion instead of blocking on a synchronous wait that can time out and lose the job reference, then download or retrieve every completed take and verify each file plays and matches the requested duration before QA.

- Run two takes per clip and pick the better one, since our two-take reference test produced one take that stopped halfway through the sweep and one that finished cleanly.

## Run frame-by-frame QA against the source

- Evaluate every take by comparing extracted output frames against the source driving clip on contact continuity and momentum transfer, never just by checking the start and end frames.

- Check contact points to verify that key hooks, grips, and pivot hips stay connected and actually drive the lift, rather than the opponent kicking up or falling over on their own.

- Check transition frames for separation, and fail any take where bodies pull apart, sit upright, or crawl across the floor.

- Check momentum flow to confirm the finish rides the same continuous roll into top control rather than stopping and rising back up.

- Check finish orientation to confirm both grapplers end with the same facing direction and body angle as the source video.

- Check for extra limbs, color swaps on heads or hands or feet, belt artifacts, and dropped grips.

- Reject any take with a broken link in the mechanical chain, and reroll or drop the source clip rather than trying to hide mechanical errors during editing.

## Edit for visual coherence

- Speed ramp static pressure holds while keeping setup and sweep execution at normal speed (for example, normal speed setup, 3x compression across static pressure, and normal speed sweep) by splitting and rejoining segments with ffmpeg `trim` and `setpts` filters.

- Interpolate the speed-ramped video to 60fps with optical flow in ffmpeg using `minterpolate=fps=60:mi_mode=mci:mc_mode=aobmc:me_mode=bidir:vsbmc=1`.

- Assemble the final loop as one normal-speed pass followed by a 0.6x slow-motion replay, normalizing timestamps on each pass with `setpts=PTS-STARTPTS` for normal speed and `setpts=(PTS-STARTPTS)/0.6` for the slow pass, keeping codec, resolution, and frame rate identical so the concat joins cleanly.

- Export at 1280x720 and 60fps for crisp playback and compact delivery (a verified final clip ran 14.5 seconds at 1.7 MB).

## Avoid known failed routes

- Do not use first-frame and last-frame generation for complex sweeps, because the model invents a stand-up or crawl between endpoints and negative prompts do not block it.

- Do not create a new-angle anchor image to change camera perspective, because when the anchor angle conflicts with the driving video angle, the model keeps the anchor perspective and fabricates the motion.

- Do not feed dual reference videos taken from different repetitions, because timing mismatches force hallucinated transitions and broken contact (multi-reference only applies to true time-synchronized multi-camera footage, which remains unverified).

- Do not rely on extra keyframes or stronger prompts to repair occluded limbs, because occluded mechanics must be filtered out during clip selection.

## Check reference-mode limits on your model

- Review your chosen motion transfer model's input limits before trimming clips so every clip fits inside its duration, resolution, and file caps.

- Use MiniMax-H3 reference-mode limits as an example checklist of constraints to verify on your own model: up to 3 reference videos at 2 to 15 seconds each with 15 seconds combined video duration maximum, up to 9 reference images, and up to 12 mixed files total.

- Check whether multi-angle inputs reduce per-clip duration limits on your model, as MiniMax-H3 caps two-angle inputs at 7 seconds per clip and three-angle inputs at 5 seconds per clip.

- Verify supported input formats on your scanner and video endpoints before running a batch so you know whether video files are accepted or contact sheets are required.

## Manage cost and quota

- Check your remaining credits, rate limits, or quota window before running anchor edits or motion transfer takes, keeping in mind that two takes double video spend.

- Confirm with the user before spending paid credits, topping up an account, or switching to a paid fallback API.

- Pause and wait for the quota window to reset or ask the user how to proceed when quota runs out rather than charging a paid route automatically.

## Model substitution guide

- When swapping the segment scanner, test candidates on one 7x7 contact sheet first and prioritize conservative occlusion detection over raw speed, because an optimistic fast scanner wastes video credits on unusable clips.

- When swapping the anchor image editor, test on one grappling frame and verify locked pose geometry, exact grip retention, and clean blue-versus-gray mannequin color separation before using it on a batch.

- When swapping the motion transfer model, confirm it accepts both a driving video and an anchor image, lets you retain and retrieve each take reliably, and holds contact continuity across two test takes on one clean 5 to 7 second sweep.

- Keep local ffmpeg processing and strict frame-by-frame QA constant across every model stack, because tight trimming, contact-first QA, and 60fps normal-plus-slow assembly carry the quality bar regardless of vendor.


- Prefer a CLI/runtime API over notebook web UI when available (e.g. official google-colab-cli: new --gpu, upload, exec, download, stop, usage). Notebook cells can hang after generation and burn GPU units; CLI sessions terminate cleanly. Verify the actual GPU model in-session before long runs, and stop the session immediately after download.
- Prompt explicitly for a clean studio: pure black background, reflective black floor, absolutely no text, captions, watermark, letters, or wall. Verified: background wall/text ghosting disappeared after adding this.
- Mid-action keyframe anchors help transitions but do not fix finish details. Verified: adding a leg-over-head mid anchor did not change the end pose; the finish is governed by the end anchor plus reference video.
- Review with a second independent vision model and discuss disagreements before declaring success; a stricter second reviewer catches half-formed finishes (arm trapped but leg not pinning, arm not straight).

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
