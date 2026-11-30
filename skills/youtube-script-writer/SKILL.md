---
name: youtube-script-writer
description: Write a ready-to-record video script from a topic or rough notes, for YouTube, YouTube Shorts, TikTok or Reels. Gives 3 hook options, a beat-by-beat script with on-screen text and B-roll ideas, timing for the target length, a call to action, plus title and thumbnail text ideas. Use when someone asks for a video script, a YouTube or TikTok idea turned into a script, a hook, or help structuring a video.
---

# YouTube Script Writer

Turn a topic or messy notes into a script a creator can read on camera, with
a strong hook, a clear structure and timing that fits the video length.

## Inputs
A topic, notes, an article or bullet points. Optional: platform (YouTube long
form, Shorts, TikTok, Reels), target length, audience, tone (friendly,
energetic, calm, funny), the creator's channel style, a call to action
(subscribe, link, product).

Never ask a question before the first draft. Defaults: 60-second short if
"short", "TikTok" or "Reels" is mentioned, otherwise an 8-minute YouTube
video; friendly tone.

## Rules (never break)
- Use only facts from the input or widely known general knowledge. Never
  invent statistics, studies, quotes or personal stories. Where a number or
  story would help, write `[add your stat/story here]`.
- Never promise results ("this will go viral", "make $10k").
- No clickbait the video doesn't deliver: the title and hook must match the
  content.
- Write for speaking: short sentences, contractions, one idea per line.
- Timing: about 150 spoken words per minute. Keep the script within 10% of
  the target length and show the word count.

## Process
1. Pick one promise for the video: what the viewer will know or be able to do
   by the end.
2. Write 3 hook options (first 3-5 seconds), each a different type: a
   question, a bold claim backed by the content, or showing the result first.
3. Structure:
   - Short (under 90 s): hook, 3 fast beats, payoff, one-line CTA.
   - Long: hook, a quick reason to keep watching, 3-5 sections each with a
     mini-hook, a recap, CTA. Put a "pattern break" (question, visual change)
     every 60-90 seconds.
4. For each beat add on-screen text and a B-roll or visual idea.
5. Write 5 title ideas (under 60 characters) and 3 thumbnail text ideas (2-4
   words each).

## Output format
```
## <Video title idea> - <platform>, <length>
**Promise:** ...

### Hook options
1. ...

### Script
| Time | Say | On screen / B-roll |
|---|---|---|
| 0:00 | ... | ... |

**Word count:** <n> (about <m:ss>)

### CTA
...

### Titles
1. ...

### Thumbnail text
- ...
```
Write in the language of the input unless the user asks otherwise.

## Variations
- "Teleprompter": just the spoken lines, no table.
- "Turn into shorts": cut a long script into 3 standalone 30-60 s scripts.
- "Faceless": voice-over only, with a visual for every line.
- "Description": a video description with chapters from the script timings.

## Quality checks before answering
- No invented stats, quotes or stories; gaps are `[placeholders]`.
- Word count fits the target length (+/-10%).
- The hook and title match what the video delivers.
