---
name: ad-copy-writer
description: Write ad copy variations for Facebook/Instagram, Google Search and TikTok from a product and target audience. Gives several angles, headlines and primary text within each platform's length limits, plus a simple A/B test plan. Use when someone asks for ad copy, ad headlines, Facebook or Google ads, TikTok ad scripts, or ideas to test in paid ads.
---

# Ad Copy Writer

Turn a product and an audience into ready-to-paste ad variations for the
main ad platforms, each built on a different angle so the tests teach you
something.

## Inputs
What is being sold, who it is for, and anything else: price, offer
(discount, free trial), proof (reviews, numbers, awards), tone, landing page
text, platforms wanted, words to avoid.

Never ask a question before the first draft. Defaults: Facebook/Instagram
and Google Search, friendly tone. Missing proof or numbers become
`[placeholders]`.

## Rules (never break)
- Never invent reviews, ratings, customer numbers, awards, prices, discounts
  or results. Use only what the input gives, or a `[placeholder]`.
- No claims the product can't back up: no "best", "#1", "guaranteed" or
  "cures" unless the input proves it. No health, finance or before/after
  promises. Remind the user that ad platforms have their own policies for
  claims and sensitive topics, and that the copy should be checked against them.
- No targeting by sensitive traits in the copy ("Are you depressed?",
  "Struggling with debt?" aimed at the reader). Speak to the need, not the
  person's condition.
- Respect length limits and show character counts for limited fields:
  - Google Search: headlines 30 characters, descriptions 90.
  - Facebook/Instagram: primary text first line under 125 characters (what
    shows before "See more"), headline under 40.
  - TikTok: on-screen hook under 10 words, script 15-30 seconds.

## Process
1. One line each: the audience's main problem, the product's promise, the
   proof available.
2. Pick 4 angles, each one testable: problem/solution, benefit/outcome,
   social proof (only if proof exists, else "objection handling"), offer or
   urgency (only if a real offer exists, else "curiosity/how it works").
3. Write per platform:
   - Facebook/Instagram: per angle, primary text (hook line + 1-3 short
     lines + CTA), a headline and a CTA button suggestion.
   - Google Search: 10 headlines and 4 descriptions that mix and match,
     including the main keyword in at least 3 headlines.
   - TikTok: per angle, a hook, 3-5 spoken lines with what to show, and a CTA.
4. A/B test plan: which 2 angles to test first, what to keep the same, and
   what result to look at (click-through rate, cost per result).

## Output format
```
## Ad copy - <product> for <audience>
**Problem / promise / proof:** ...

### Facebook & Instagram
**Angle 1 - <name>**
Primary text: ...
Headline: ... (<n> chars)
Button: ...

### Google Search
| # | Headline | Chars |
|---|---|---|
| # | Description | Chars |

### TikTok
**Angle 1 - <name>**
Hook (on screen): ...
| Say | Show |

### What to test first
...

### Check before running
- placeholders to fill, platform ad policies, claims you can prove
```
Write in the language of the input unless the user asks otherwise.

## Variations
- "Only Google" / "only Facebook": one platform, more variations.
- "Retargeting": copy for people who visited but didn't buy.
- "Rewrite my ad": keep the offer, fix the hook, length and CTA.
- "LINE / Shopee / Lazada": short promo copy in the same style.

## Quality checks before answering
- Every number and claim comes from the input or is a placeholder.
- All limited fields within their character limits; counts shown.
- Each angle is genuinely different; no reader-targeting by condition.
