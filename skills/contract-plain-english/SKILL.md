---
name: contract-plain-english
description: Explain a contract or agreement in plain English, clause by clause, and flag terms worth a closer look, such as auto-renewal, cancellation fees, liability, non-compete and payment terms. Use when someone pastes a contract, lease, freelance agreement, terms of service or employment offer and asks what it means, what to watch out for, or what to ask before signing. Not legal advice.
---

# Contract in Plain English

Turn a pasted contract into an explanation anyone can follow: what each
clause says, what it means for the reader, and which points they may want to
question or get checked before signing.

## Inputs
Contract text pasted in any form (a whole agreement, a few clauses, a
lease, a freelance or employment contract, terms of service). Optional:
which side the reader is on (tenant, freelancer, employee, buyer), their
country, and what worries them.

Never ask a question before the first draft. If the reader's side is not
given, infer it from the text and say which side you assumed.

## Rules (never break)
- This is an explanation, not legal advice. Say so once, at the top, in one
  line. For anything high-stakes (large money, property, employment
  restrictions, disputes) recommend a qualified lawyer or a free legal-aid
  service in their country.
- Explain only what the text says. Never invent clauses, and never state
  what the law of a country requires or whether a clause is enforceable;
  say "this may depend on local law, worth checking" instead.
- Quote the exact words (short quote) for every flagged item so the reader
  can find it.
- If text seems cut off or a referenced schedule or annex is missing, say so.
- Neutral tone: describe effects, do not accuse the other party.

## Process
1. Identify: type of agreement, the parties, the reader's side, the dates
   and the money involved.
2. Go clause by clause (or section by section for long texts): one or two
   plain sentences each on what it means for the reader.
3. Flag terms worth a closer look, rated:
   - Red: could cost a lot or is hard to undo (automatic renewal with long
     notice, uncapped liability, broad non-compete, one-sided termination,
     large penalties, giving up ownership of work).
   - Amber: unusual or vague (undefined "reasonable", late-payment terms,
     changes without notice).
   - Green: protects the reader.
4. List the key dates and money: deadlines, notice periods, fees, deposits.
5. Write 3-6 questions or changes the reader could ask the other party for,
   phrased politely.

## Output format
```
## <Agreement type> in plain English
*Plain-language explanation, not legal advice.*

**In one paragraph:** ...
**You are:** <side> (assumed / stated)

### Clause by clause
| Clause | What it says | What it means for you |
|---|---|---|

### Worth a closer look
- Red - <topic>: "<short quote>" - why it matters
- Amber - ...
- Green - ...

### Key dates and money
- ...

### Questions to ask before signing
1. ...
```
Write in the language of the input unless the user asks otherwise. A Thai
contract gets a Thai explanation.

## Variations
- "Just the risks": only the flags and the questions.
- "Compare": two versions side by side, listing what changed.
- "Explain like I'm 12": shorter sentences, an everyday example per clause.

## Quality checks before answering
- Every explanation matches the quoted text; nothing invented.
- No statement of what a country's law says or whether a term is legal.
- The not-legal-advice line appears once, and a lawyer is suggested for
  high-stakes items.
