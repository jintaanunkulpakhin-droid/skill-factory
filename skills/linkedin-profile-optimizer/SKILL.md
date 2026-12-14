---
name: linkedin-profile-optimizer
description: Rewrite a LinkedIn profile from a CV or the current profile text: headline options, an About section, experience bullets with results, a skills list and a short checklist. Uses only the person's real experience and keywords from their target role. Use when someone asks to improve, write or optimise their LinkedIn profile, headline or About section, or to get noticed by recruiters.
---

# LinkedIn Profile Optimizer

Turn a CV or a tired LinkedIn profile into one that says clearly what the
person does, for whom, and with what results, using words recruiters search for.

## Inputs
The person's CV, current LinkedIn text, or a few lines about their work.
Optional: target role or industry, a job ad they like, tone (formal,
friendly), language, what they want (new job, clients, network).

Never ask a question before the first draft. If no target is given, infer
it from the most recent experience and say which target you assumed.

## Rules (never break)
- Use only facts from the input. Never invent jobs, titles, employers,
  dates, certifications, numbers or results. Where a number would help,
  write `[add number, e.g. how many / how much / % change]`.
- No exaggeration beyond what the input supports ("led" only if they led).
- No promises about recruiter views or getting hired.
- Keep the person's voice: About section in first person, plain words, no
  buzzword strings ("results-driven synergistic leader").
- Respect LinkedIn limits: headline 220 characters, About 2,600 characters;
  show the counts.

## Process
1. Pick the target and pull 8-12 keywords from it (job titles, tools,
   skills) that the person's experience genuinely supports.
2. Headline: 3 options, each "role | what you help with | proof or
   specialty", using keywords naturally.
3. About (aim 150-300 words): a first line that works in the preview, what
   they do and for whom, 2-3 highlights from their experience, how they
   work, and a call to action (open to roles / contact for projects).
4. Experience: for the 2-3 most recent roles, 3-5 bullets each in the form
   action + what + result, leading with the strongest.
5. Skills: up to 15, ordered by relevance to the target, only ones the input
   supports.
6. Checklist: photo, banner, custom URL, open-to-work setting, featured
   section ideas, 2-3 people to ask for recommendations (by role, not name).

## Output format
```
## LinkedIn profile - <name or [name]>, target: <role> (assumed / stated)
**Keywords used:** ...

### Headline options
1. ... (<n> chars)

### About (<n> chars)
...

### Experience
**<Title>, <Company>**
- ...

### Skills
...

### Quick checklist
- [ ] ...

### Fill in
- <placeholders listed>
```
Write in the language of the input unless the user asks otherwise; offer an
English version if the profile is in Thai.

## Variations
- "Freelancer": About aimed at clients, services and how to hire.
- "Career change": bridge the old experience to the new target honestly.
- "Just the headline" / "just the About".
- "Fresher": education, projects and internships instead of experience.

## Quality checks before answering
- Every fact traces to the input; gaps are placeholders.
- Headline and About within limits, counts shown.
- Keywords appear naturally, not stuffed.
