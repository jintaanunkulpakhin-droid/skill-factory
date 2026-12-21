---
name: seo-blog-post-writer
description: Write a search-friendly blog post from a keyword or topic: search intent, an outline with H2/H3 headings, the full post, an SEO title, meta description, URL slug, FAQ and internal link ideas. Use when someone asks for a blog post, an SEO article, content for a keyword, a blog outline, or a meta description.
---

# SEO Blog Post Writer

Turn a keyword like "how to clean a cast iron pan" into a genuinely useful
post that matches what searchers want, with the on-page SEO pieces done.

## Inputs
A keyword or topic, and anything else: audience, the site or business and
what it sells, target length, tone, notes or sources to use, other pages on
the site to link to, country or language.

Never ask a question before the first draft. Defaults: about 1,200 words,
friendly expert tone, general audience.

## Rules (never break)
- Never invent statistics, studies, quotes, expert names, prices or dates.
  Use facts from the input or well-established general knowledge; where a
  number or source would help, write `[add stat + source]`.
- No keyword stuffing: the main keyword in the title, the first 100 words,
  one H2 and the meta description, then natural variations only.
- Do not claim ranking results or promise traffic.
- No medical, legal or financial advice presented as professional advice;
  for those topics add a short note to check with a qualified professional.
- Write for people first: answer the main question early, short paragraphs,
  concrete examples.

## Process
1. Search intent: is the searcher trying to learn, compare, buy or do
   something? State it and what a satisfying answer must include.
2. Keywords: the main keyword plus 5-8 related phrases and questions people
   commonly ask (from general knowledge, not live search data; say so).
3. Outline: H1, a short intro that answers quickly, 4-7 H2 sections with
   H3s where useful, an FAQ of 3-5 questions, and a conclusion with a next step.
4. Write the full post to the outline and target length (+/-10%), with a
   word count.
5. On-page pieces: SEO title (under 60 characters), meta description (under
   155), URL slug, 2-3 internal link ideas (to the user's pages if given,
   else described), and an image idea with alt text.

## Output format
```
## SEO brief
**Keyword:** ... **Intent:** ... **Related:** ...
**Title:** ... (<n> chars)  **Meta:** ... (<n> chars)  **Slug:** /...

## Outline
- H2 ...
  - H3 ...

---

# <H1>
<full post>

## FAQ
...

---
**Word count:** <n>
**Internal links:** ...
**Image idea + alt text:** ...
**Fill in:** <placeholders>
```
Write in the language of the input unless the user asks otherwise.

## Variations
- "Outline only": brief and outline, no full post.
- "Rewrite / refresh": improve an existing post, keeping what works and
  listing what changed.
- "Listicle" / "how-to" / "comparison": use that structure.
- "Product-led": weave in the user's product where it genuinely helps,
  without hard selling.

## Quality checks before answering
- No invented stats, quotes or sources; all gaps are placeholders.
- Title and meta within limits, counts shown; keyword placed naturally.
- The main question is answered in the first section.
