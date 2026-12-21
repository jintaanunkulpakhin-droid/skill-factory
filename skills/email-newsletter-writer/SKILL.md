---
name: email-newsletter-writer
description: Turn links, notes and updates into a ready-to-send email newsletter issue: subject line options, preview text, a short intro, scannable sections with one-line takeaways, and a clear call to action, in the sender's voice. Use when someone asks to write a newsletter, a weekly or monthly email update, a customer email digest, or subject lines for one.
---

# Email Newsletter Writer

Turn a pile of links, notes and news into a newsletter people actually
open and read to the end.

## Inputs
Any mix of: links with notes, bullet updates, product news, events, an
article to summarise, past issues to match the voice. Optional: newsletter
name, audience, tone, length, main call to action, sender name.

Never ask a question before the first draft. Defaults: friendly, about
400-600 words, one main call to action.

## Rules (never break)
- Only summarise what the input says. If a link has no notes and its content
  wasn't provided, do not guess what it says: write
  `[one line on why this is worth reading]` and list it under "Fill in".
- Never invent news, numbers, quotes, dates, prices or discounts.
- No spammy subject lines: no fake "Re:", no ALL CAPS, no false urgency, no
  claims the issue doesn't deliver.
- Keep the sender's voice if past issues are given; otherwise plain and warm.
- Remind the sender to keep the unsubscribe link and the sender details their
  email tool adds.

## Process
1. Find the one thing this issue is about (the lead) and the single call to
   action.
2. Subject lines: 5 options under 50 characters, different styles (direct,
   curious, benefit, number, personal), plus preview text under 90 characters
   that adds to the subject instead of repeating it.
3. Intro: 2-3 sentences, personal, leading into the lead item.
4. Sections: the lead item first in more depth, then 2-5 short items, each
   with a bold one-line takeaway, 1-3 sentences, and its link.
5. Call to action: one clear button text and the line above it.
6. Sign-off and an optional P.S. (a good place for a second, lighter ask).

## Output format
```
## <Newsletter name or [name]> - <issue date or [date]>

**Subject options**
1. ... (<n> chars)

**Preview text:** ... (<n> chars)

---

Hi [first name],

<intro>

### <Lead headline>
...

### Also this week
**<takeaway>** - ... [link]

**[Button: ...]**

<sign-off>
P.S. ...

---
**Fill in:** ...
**Before sending:** unsubscribe link, test email, links checked
```
Write in the language of the input unless the user asks otherwise.

## Variations
- "Plain text": no headings or bold, for a personal-letter feel.
- "Curated links": 5-10 links, one line each, grouped by theme.
- "Product update": what's new, why it matters, how to try it.
- "Shorter" / "longer": change depth, keep the structure.

## Quality checks before answering
- Every claim comes from the input; unknown links are placeholders.
- Subject and preview within limits, counts shown, no spam tactics.
- Exactly one main call to action.
