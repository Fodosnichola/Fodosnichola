# Christmas reel series: QA report

Reviewed 2026-12-10. Each clip was checked with a Higgsfield video analysis in glance mode: a full transcript and visual pass, plus a second audio-only pass to rate Peggy's voice on borderline clips (Days 1, 4, 5, 6, 11, 12A). I also checked contact sheets of frames (1-8 fps) and audio levels with ffmpeg myself. Scripts were compared against `series-plan.v2.json`.

**Result: 6 PASS, 7 RETAKE** (Days 01, 04, 06, 11, 12A, 12B, 13C).

Not reviewed: day03, day09, day12C and day13A. They appeared after the review started. The original brief said to ignore new clips, and my upload of them was blocked by the permission system, so they still need a review.

## Problems across the series (no RETAKE on these alone)
1. **Catalina has no Argentine accent in any clip.** Every analysis pass rated her accent as "none / General American". Her lines are otherwise correct, warm and well delivered. The cheapest fix is to apply one fixed Catalina voice with Higgsfield `create_voice` + `voice_change` across all clips. For future generations, put the accent first in the prompt: "speaks English with a noticeable Argentine (Rioplatense) Spanish accent".
2. **Peggy's voice changes between clips.** It ranges from a near-male bass (Days 1, 6, 13C) to a smooth mid-pitch socialite (Days 4, 11, 12A). The Peggy RETAKEs below could be fixed in post without regenerating video: clone one approved Peggy take (Day 5 or Day 7 are best: low, smoky and clearly female) and run the other Peggy lines through `voice_change`. In prompts, use: "a low, husky, smoky elderly WOMAN's voice (female contralto, never a man's voice), dry American".
3. **Catalina's look varies between episodes** (skin tone and face shape, e.g. Day 5 against Day 6). This comes from the start images, not from drift within a clip, so it is noted but not failed.

## Results

| Clip | Verdict | Transcript (as heard; C = Catalina, P = Peggy) | Reason / suggested fix |
|---|---|---|---|
| day01 | **RETAKE** | C: "A budget? Grandma, it's Christmas!" / P: "Twelve challenges, darling. Pass them all, and you get the real present." + soft chuckle | Lines, speakers and lip-sync are correct. **Peggy sounds like an older man**: both passes rated her naturalness for an elderly woman at 1.5/5 ("distinctly like an older man's voice"). The BUDGET notebook blurs for a moment while moving (minor). **Fix:** apply `voice_change` to Peggy's line (4-10s) using an approved Peggy voice, or regenerate with "low, husky, smoky elderly woman's voice, female contralto, not a man's voice". |
| day02 | PASS | C: "Grandma, fifty dollars for Christmas dinner... and I spent forty on champagne." / P: "Forty, darling? Amateur. I'd have spent fifty." + light chuckle | Lines, order and lip-sync are correct. Peggy is lower and slightly husky. Small finger warping on the bill (lenient). |
| day04 | **RETAKE** | P: "Higher, darling, higher." / C: "Grandma, I'm literally on the top step!" / P: "Then grow." | Lines and speakers are correct, and Catalina stays on the ladder. **Peggy is not low or husky**: rated pitch 2/5 and husk 2/5, "smooth, cultured, not raspy". Catalina's hands tangled in the lights morph a little (acceptable). **Fix:** use `voice_change` on Peggy's two lines (0-3s, 8-9s), or regenerate with the voice description first and stronger: "very low, gravelly, smoky, cigarette-and-martini voice". |
| day05 | PASS | C (sung): "Jingle bells, jingle bells..." / P: "Twelve friends, darling, every one would bring a lawyer. For this, they'd bring two." + dry chuckle | Peggy is the lady on the left of the sofa in emerald green. Only she speaks, and the other ladies stay silent. Voice pitch 4/5 and husk 3.5-4/5, which is the best Peggy voice in the set. There is minor jaw stretch on the sung notes. Catalina's start-image look differs from other days (see above). |
| day06 | **RETAKE** | C: "They're... rustic." / [cookie clunk] / P: "Harold had teeth like these, darlin'. God rest him." + soft chuckle | **Peggy sounds male**: both passes said "deep, gravelly, distinctly masculine", naturalness 2/5. **Visual glitch:** at about 4-6s Peggy's fingers merge with the cookie, and it reappears in her hand with a new shape and angle. **Fix:** regenerate. In the prompt, keep the single tap and add "the same one cookie stays in her fingers the whole time; she never puts it down". Use the female-voice wording above, or fix the voice afterwards with `voice_change`. |
| day07 | PASS | P: "Twenty-four hours without the phone, darling." / C: "How did you even survive the sixties?" / P: "Beautifully." + soft chuckle | Lines and order are correct. Peggy is low and husky. She takes the sunglasses fully off instead of lowering them, and her hand and frames blur for a moment at about 5-7s. Viewers will barely notice, so this is acceptable. |
| day08 | PASS | C: "Grandma, it's eighty-two degrees... and there's a reindeer on me." / P: "Darling, I've worn worse to my own weddings. ... All three." + chuckle | Correct. Peggy is lower and somewhat husky or smoky. Her mouth opens a little wide on "All three" and background extras are frozen (lenient). |
| day10 | PASS | C: "Grandma, this is Marco. He has a boat." / P: [dry scoff] "So did husband number three, darling. ... Is it in his own name?" | Correct. Marco never moves his lips. Peggy is lower and slightly husky or gravelly. The chuckle comes before her line instead of after (fine). Small finger blending on the gesture. |
| day11 | **RETAKE** | C: "To Grandma, who taught me that love is free." / P: [scoff] "And everything else, darlin', stays in my name." | Lines and speakers are correct, with no clinking or drinking. **Peggy is not husky**: both passes said "crisp, refined, sharp, not husky", pitch 3/5, husk 2/5. There is no chuckle after the line. Pass 1 mentioned faint music, but pass 2 and my level check (gaps at about -52 dB) show none. **Fix:** use `voice_change` on Peggy's line (5-10s) with the approved Peggy voice, or regenerate with "...ending with a soft wicked chuckle AFTER the last word". |
| day12A | **RETAKE** | P: "Last challenge, darling. Up off the floor. No hands. ... I did it this morning. Twice." / C: "Twice?" | Lines, pause, order and speakers are correct, and Catalina stays seated. **Peggy's voice is the furthest from the brief**: husk 1/5 and pitch 2/5, "very smooth, clear, polished". Catalina's "Twice?!" comes with a stiff, overly wide grin (minor). **Fix:** use `voice_change` on Peggy's line (0-7s). This is the cheapest fix because the visuals are fine. |
| day12B | **RETAKE** | (silent: no audio track, correct) | Her hands never touch the floor and Peggy keeps her arms folded (good). **The rise is glitchy:** at about 3.9-4.6s Catalina goes from a deep forward lean to fully standing in about 0.6s, as a jump. Her face becomes a heavy blur with no features. Her crossed legs twist through each other and snap into a parallel stance with no foot placement, and she lands about a body-length closer to camera, beside Peggy instead of in front of her. Her face also changes between the seated and standing frames. **Fix:** (a) make the end frame match the start: same spot on the rug, Peggy still directly behind, and Catalina's face copied from the start image. (b) Use the full 10s instead of 6s so the rise is slower. (c) Add to the prompt: "she first uncrosses her legs and plants both feet flat on the rug close to her hips, then rocks forward and stands up slowly over about 3 seconds, no jump, face stays sharp and in focus, she does not move toward the camera". |
| day13B | PASS | (silent: no audio track, correct) | Clean close-up. The lid opens smoothly and reveals the key on a tan fob and the card "Petrol not included, darling." in legible script. No faces and no hand glitches. |
| day13C | **RETAKE** | C: "The convertible?! ... Petrol not included?!" / P: "Never Botox, never a surgeon, never sorry." (deep, male-sounding) / P: "Merry Christmas, darling." + chuckle (different, warmer female voice) | **Peggy's voice changes mid-line:** her first sentence sounds male or synthetic, then switches to a different female voice at about 7s. **At about 7s both women snap back to their start pose:** Catalina's face jumps to camera with a changed face, like a crossfade. **There is no note card:** Catalina reads "Petrol not included" from nothing, because she only holds the key. **Peggy does not wink.** The key also warps at about 2-4s. **Fix:** regenerate. Fix the start image so Catalina holds the key in one hand and the cream note card visibly in the other. Shorten the prompt to one action beat per character, and add "Peggy speaks in one consistent low, husky, smoky elderly woman's voice throughout" and "no cut, no reset to the starting pose". If the wink still fails, drop it rather than risk the snap again. |

## Method notes
- Day 12B and Day 13B have no audio stream, as intended.
- The pitch estimates and analysis ratings are approximate. The masculine-voice calls on Days 1 and 6 were made independently by two passes each, so they are reliable. Please listen to Days 4, 11 and 12A before paying for a retake, because "not husky enough" is partly a matter of taste.
- Frames and contact sheets are in /tmp/claude-0/s/799260493270/scratchpad/qa/.

---

## Retake round 1 (lead editor, after this review)

| Clip | Retake job | Result |
|---|---|---|
| day01 | d09fff36 → ddf94715 | 2nd retake PASS: clearly female, consistent, correct lines |
| day04 | ab0e7a61 → 3eecd9d2 | 2nd retake PASS: clearly female, consistent, correct lines |
| day06 | 71b3f95e | PASS: Peggy clearly female, consistent. Brief finger/cookie blend at ~3s as it drops (minor) |
| day11 | 7c37554c | PASS: female, consistent, chuckle present |
| day12A | 16a18011 | PASS: female, consistent (smooth rather than husky) |
| day12B | 2acb0ce6 | PASS (visual): squat → slow rise in place, no hands, no jump, face stable |
| day13C | 57c94787 | PASS: new start frame with legible "Petrol not included, darling." note; correct lines; consistent voice; brief pose shift ~2s |

Rejected first versions are kept in clips/v1_rejected/.
Not audio-reviewed (upload was blocked for the reviewer): day03, day09, day12C, day13A. Visual check only: faces correct, no glitches.

## Round 2 — after the user's review

- **Catalina's voice**: the user said Catalina's voice was wrong (Peggy's was right). Cloned her real voice from the user's video (element 62499edd…). Ran voice_change on every clip where she speaks, then spliced the converted audio back in **only during her lines** (timestamps from per-clip audio analysis), with 60 ms crossfades and level matching. Peggy's audio is untouched. Fixed clips are in `clips_vc/`. Splice edges checked: no level jumps beyond what the original audio already had.
- **Day 5 remade**: the old version had four near-identical silver-haired ladies and faces warping at the end. New start frame: Peggy front and centre in emerald silk, only two friends (copper-red curls, jet-black bob) who look nothing like her. New clip checked frame-by-frame: faces stable, full dialogue, correct lip-sync, Peggy's voice female. Old one kept in `clips/v1_rejected/day05_four_ladies.mp4`.
- **Day 13C**: Peggy's last words "Merry Christmas, darl—" were cut off by the end of the clip. Trimmed to end cleanly on "…never sorry." Finale is now 23.7 s.
- Previous finals moved to `final/old_v1/`.
