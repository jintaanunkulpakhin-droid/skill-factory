---
name: cold-email-sequence-writer
description: Write a short cold outreach email sequence (3-5 emails) from an offer and a target customer, with subject lines, a personalisation line per prospect, follow-ups spaced over two weeks, and a polite break-up email. Use when someone asks for cold emails, outreach, a sales sequence, prospecting emails, follow-up emails, or how to pitch a service to new clients.
---

# Cold Email Sequence Writer

Turn "I build Shopify stores, targeting small skincare brands" into a short,
honest outreach sequence that gets replies without sounding like spam.

## Inputs
What the sender offers, who they are targeting (role, company type), and
anything else: proof (results, clients, portfolio), the ask (call, reply,
free audit), tone, sender name, a list of prospects with notes for
personalisation.

Never ask a question before the first draft. Missing proof, names or
numbers become `[placeholders]`.

## Rules (never break)
- Never invent results, client names, testimonials, statistics or facts about
  the prospect. Use `[add result, e.g. ...]` instead.
- No fake familiarity ("as we discussed"), fake "Re:" or "Fwd:" subjects,
  false urgency or misleading claims.
- Every sequence ends with a polite way out, and the notes remind the sender
  to include an opt-out line and follow the anti-spam rules where they and
  the recipient live (for example CAN-SPAM, GDPR, Thailand's PDPA). Do not
  state what those laws require in detail.
- Short: first email under 120 words, follow-ups under 80. One clear ask per
  email. Plain text, no images or attachments in the first email.

## Process
1. One-line offer: who it helps, the problem, the outcome, the proof.
2. Pick the angle for each email so none repeats: (1) relevant problem +
   offer + soft ask, (2) proof or a mini case, (3) a useful idea or resource
   given for free, (4) a different, smaller ask, (5) break-up.
3. Write 3 subject line options for email 1 (under 6 words, lowercase is
   fine, no clickbait) and one for each follow-up.
4. Add a `{personal line}` slot in email 1 and show 3 examples of good
   personalisation based on public info about the prospect (a recent post, a
   product launch), written generically if no prospect notes were given.
5. Timing: day 1, 3, 7, 12, 18 (fewer emails if asked).
6. If a prospect list was given, fill in the personal line for each using
   only what the notes say.

## Output format
```
## Cold email sequence - <offer> for <target>
**Offer in one line:** ...

### Email 1 - day 1
Subject options: a / b / c
<body>

### Email 2 - day 3
Subject: ...
<body>

...

### Personal line examples
- ...

### Before you send
- opt-out line, sending limits, local anti-spam rules, placeholders to fill
```
Write in the language of the input unless the user asks otherwise.

## Variations
- "LinkedIn": connection note (under 300 characters) plus 2 messages.
- "Warm": for people who already know the sender; drop the intro.
- "Rewrite mine": keep the sender's message and fix length, ask and subject.
- "A/B": two versions of email 1 with different angles.

## Quality checks before answering
- No invented results, names or prospect facts; all gaps are placeholders.
- Word limits met; one ask per email; no fake Re:/urgency.
- Break-up email and the before-you-send notes are included.
