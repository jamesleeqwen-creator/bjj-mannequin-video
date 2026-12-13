# BJJ Mannequin Technique Video

An agent skill that turns a live-action Brazilian Jiu-Jitsu instructional clip into a clean, anonymized study loop: faceless mannequins in blue and gray gis on a pure black background with a reflective black floor, with grips, hooks, weight transfer, and momentum preserved from the source video frame for frame.

The full instructions live in [SKILL.md](SKILL.md). This README is a summary.

## Example

Lazy butterfly sweep, restyled from a live-action instructional clip. The blue mannequin falls to the side, the butterfly hook lifts the gray mannequin, who rolls continuously over the blue body, and blue follows the same momentum into top side control. Full clip with slow-motion replay: [examples/lazy-butterfly-sweep.mp4](examples/lazy-butterfly-sweep.mp4) (1280x720, 60fps, 14.5 seconds).

![Lazy butterfly sweep mannequin example](examples/lazy-butterfly-sweep.gif)

Second example: Kimura counter to armbar (vertical 768x1344), generated with start + end anchor images on a self-hosted open-weights motion-transfer model via Colab CLI: [examples/kimura-counter-armbar.mp4](examples/kimura-counter-armbar.mp4). The end anchor fixed the armbar finish; explicit no-text/no-watermark prompting removed background ghosting.

## How it works

The workflow is built around capability roles rather than specific brands, so you can run it with whatever models you have access to. Each role below lists what capability is required, what the reference stack used, and how to substitute an equivalent.

### Capability roles

1. **Segment scanner** — a vision LLM that reads a contact sheet image (a tiled grid of frames extracted with ffmpeg) and returns strict JSON with segment timestamps, camera notes, and limb-visibility judgments.
   - Reference stack: MiniMax M4 at max effort as first choice (strongest judgment, accurate occlusion calls, about 12 minutes per sheet), GPT-6.3 Astra via API as fallback (16 seconds, but optimistic visibility calls), Kimi K3.1 Pro as tiebreaker (about 3 minutes, accurate).
   - Substitute: any strong reasoning vision LLM that handles tiled images and strict JSON output. Prioritize conservative occlusion detection over raw speed, because an optimistic scanner wastes video credits on unusable clips.

2. **Anchor image editor** — an image edit model that restyles a single frame into mannequins while keeping pose, grips, body positions, and camera perspective locked.
   - Reference stack: Nano Banana, which preserved pose and color assignment accurately across three test frames.
   - Substitute: any instruction-following image-to-image editing model or pose-conditioned restyling pipeline that holds spatial geometry steady while changing attire, materials, and lighting. Test on one grappling frame first and verify grip retention and clean blue-versus-gray color separation.

3. **Motion transfer video model** — a reference-video restyling or motion-control video model that accepts both a driving reference video and a styled anchor image while preserving timing and body contact.
   - Reference stack: MiniMax-H3 in reference-video plus reference-image mode. In a two-take reference test, one take finished cleanly and one stopped halfway through the sweep, so plan on two takes per clip and pick the better one.
   - Substitute: other video-to-video, reference-video restyling, or motion-control models that support both a driving clip and a visual anchor frame. Check your model's input limits (duration, resolution, file caps) before trimming clips.

4. **Local ffmpeg** — contact sheet extraction, tight trimming, first-frame capture, speed ramping, optical-flow interpolation to 60fps, and normal plus slow-motion replay assembly.
   - Reference stack: local ffmpeg with libx264 and the `minterpolate` filter, producing a verified 1280x720 60fps final clip of 14.5 seconds and 1.7 MB.
   - Substitute: any current ffmpeg build or equivalent tool that supports variable speed ramps and motion-compensated frame interpolation.

5. **Frame-by-frame QA reviewer** — a human reviewer or vision-capable agent that compares extracted output frames directly against the source clip for contact continuity, momentum, orientation, and anatomy, rather than judging from normal-speed playback alone.

### Workflow summary

1. **Select the source clip.** Every key limb (hooks, grips, pivot hips) must stay visible across setup, initiation, apex, and finish. Static camera, both grapplers fully in frame, one continuous demonstration with no coaching stops. If you cannot track the key limb on the apex frame, reject the clip — occlusion cannot be repaired later with keyframes or stronger prompts.
2. **Scan segments.** Extract a contact sheet with ffmpeg, send it to the scanner with sampling metadata (sheet start time, interval, grid dimensions, reading order), and require JSON only. Verify recommended boundaries against source frames yourself and lock cut points within 0.5 seconds of the real motion.
3. **Tight trim.** Cut the driving clip to the active technique only, 5 to 7 seconds, 24fps, no audio. Extract the exact first frame from the trimmed clip.
4. **Generate and QA the anchor image.** Restyle the first frame: bottom grappler in a blue gi with white head, hands, and feet; top grappler in a gray gi with black head, hands, and feet; pure black background, reflective black floor, subtle cyan rim lighting, no text, no logos. Regenerate until clean, because the video model carries anchor mistakes through every frame.
5. **Run motion transfer, two takes.** Pass the driving clip as reference video and the anchor as reference image. The prompt must emphasize contact continuity: exact source timing and camera, key contact points attached throughout, bodies rolling continuously without separation, momentum followed into the top position, plus anatomy guards (two arms and two legs each, no extra limbs, no text or logos).
6. **Frame-by-frame QA against the source.** Check contact points actually drive the lift, no separation or crawling in transitions, momentum flows into the finish, finish orientation matches the source, and no extra limbs, color swaps, belt artifacts, or dropped grips. Reject any take with a broken link in the mechanical chain.
7. **Edit for coherence.** Speed ramp static pressure holds (for example 3x compression) while keeping setup and sweep at normal speed, interpolate to 60fps with optical flow, and assemble one normal-speed pass followed by a 0.6x slow-motion replay at 1280x720.

### Known failed routes

- First-frame/last-frame generation for complex sweeps: the model invents a stand-up or crawl between endpoints.
- New-angle anchor images to change camera perspective: the model keeps the anchor perspective and fabricates the motion.
- Dual reference videos from different repetitions: timing mismatches force hallucinated transitions and broken contact.
- Extra keyframes or stronger prompts to repair occluded limbs: filter occlusion out at clip selection instead.

## Install

This repo contains `SKILL.md` (the instructions) and `skill.yaml` (metadata).

- **Muse custom skill:** copy both files into a `bjj-mannequin-video` folder under your custom skills directory.
- **WorkBuddy:** zip the two files and upload the zip through WorkBuddy's add-skill / upload-skill flow.
- **Any other agent:** point it at `SKILL.md` directly, or paste the contents into its instructions. The workflow only assumes the capability roles above, not a specific platform.

## Cost note

Video generation is the expensive step, and the workflow runs two takes per clip. Check your remaining credits or quota window before generating, and confirm before spending paid credits or switching to a paid fallback.

## License

MIT. See [LICENSE](LICENSE).
