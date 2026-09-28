---
name: outfit-swap
description: "Change ONLY the clothing in a person's photo while keeping the same face, pose, hands, framing, background and lighting — e.g. swap a blazer for a football (soccer) kit, tracksuit, thobe, suit, lab coat or uniform. Built on the banana (Gemini) image-edit skill with a strict identity-preservation prompt. Use whenever the user asks to change, replace or try on clothes/outfit/uniform/kit/jersey in an existing photo, 'put me in a …', 'dress me as …', 'same pose different clothes', or virtual try-on."
argument-hint: "<photo path(s)> --to \"<outfit description>\" [--variants N]"
compatibility: Needs the banana skill and a Google Gemini API key (GOOGLE_AI_API_KEY or ~/.claude/settings.json nanobanana-mcp env).
metadata:
  version: "1.0.0"
  author: Team SmartGuard360
---

# Outfit Swap

Replace what a person is wearing without touching who they are or how they stand. The whole trick is the prompt: describe the new garment precisely, then lock every other attribute explicitly.

## Workflow
1. **Look at the photo first.** Note pose, hands, crop, background, lighting, and what they currently wear (you must name the old garment so the model knows what to remove).
2. **Build the prompt** from `references/prompt-template.md`: new outfit block + preservation block. Never omit the preservation block.
3. **Run** `banana/scripts/edit.py --image <photo> --prompt "<prompt>" --api-key <key>` once per photo (and once per variant).
4. **Check** the result against the original: same face and expression, same hand/arm position, no extra limbs, garment folds follow the pose, background untouched. Regenerate if any drift — do not deliver a drifted image.
5. **Deliver** originals-sized PNG/JPG; name files `<original>_<outfit>.png`.

## Garment presets (use as the "new outfit" block)
- **football kit** — fitted short-sleeve match jersey, `<colours>`, plain chest (no crest, sponsor, numbers or text unless the user supplies them), ribbed collar, matching shorts if legs are in frame.
- **tracksuit** — zip-up training jacket with collar, `<colours>`, subtle piping, matching trousers if in frame.
- **business suit** — tailored `<colour>` two-button jacket, white shirt, `<tie or open collar>`.
- **saudi thobe** — crisp white thobe with collar, optional shemagh/ghutra with black igal.
- **lab coat / uniform** — describe cut, colour, pocket, badge (no real logos).

## Rules
- Real club/national-team crests and sponsors are trademarks — leave the chest plain unless the user owns the rights or explicitly asks for their own logo file.
- Do not change body shape, skin, hair, beard, age, or expression. If the user wants those changed, that's a different request — ask.
- Keep the same aspect ratio and resolution as the source; do not add text or watermarks.
