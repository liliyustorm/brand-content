---
name: brand-content
version: 1.0.0
description: >
  Generate marketing content in the Once Upon Me brand voice — warm,
  parent-to-parent, whimsical-but-premium. Encodes tone rules, audience
  segments with messaging angles, exact pricing, platform-specific
  constraints (Reddit authenticity rules, Instagram caption structure,
  Pinterest pin format, blog SEO targets), and guardrails (what not to
  claim, how to talk about AI-generated content). Use when writing blog
  posts, social captions, Reddit posts, Pinterest descriptions, email
  sequences, or product copy. A practical example of encoding a brand
  voice as a Claude Code skill so every piece of content needs
  minimal editing.
author: onceuponmebooks
homepage: https://www.onceuponmebooks.com
tags: [marketing, brand-voice, content, seo, social-media, copywriting, children]
---

# Brand Content

Generate marketing content for Once Upon Me in the correct voice. The goal is copy that feels like a warm parent wrote it — not a marketer, not an AI. 

## The brand in one paragraph

Once Upon Me makes personalized children's storybooks where your child IS the hero. Parents and grandparents upload a photo and the platform generates a fully illustrated 36-page book — delivered as a PDF within minutes, printed and shipped within a week. The product sits at the intersection of imagination + love + gift-giving. It's not a toy. It's a keepsake.

## Voice and tone

**Do:** Warm, specific, parent-to-parent. Speak from the feeling ("she saw herself on every page and couldn't stop smiling") not the feature ("personalized AI storybook with 36 pages"). Short sentences. Read-aloud rhythm. Occasional wonder/delight. Real language parents actually use.

**Don't:** Corporate. Salesy. Exclamation-point heavy. "Revolutionary AI-powered". "Unique one-of-a-kind". "Perfect gift" (everyone says this). Long dense paragraphs. Tech jargon.

**Brand personality:** Warm, whimsical, thoughtful, premium-but-accessible. Think: a children's librarian who also happens to run a design studio. Not a startup founder, not a toy store.

**Palette language when describing the product:** teal, sand, cream, warm. Not "pastel" or "colorful" in a generic way. The illustrations are rich — say "warm gouache storybook illustrations" or "full-page watercolor spreads."

## Audience segments

| Segment | What they want | Messaging angle |
|---------|---------------|-----------------|
| Parents of toddlers (1-3) | Simple, safe, their child feels special | "Hears their name on every page — pure magic at bedtime" |
| Parents of young readers (4-6) | Adventure + learning, pride in seeing child as hero | "She becomes the hero. It's the book she'll ask for every night." |
| Parents of early readers (7-9) | Longer story, something to keep | "A real storybook with a real story — just starring him." |
| Grandparents | Gift that's personal and lasting, something parents can't buy anywhere | "The gift grandparents give that parents remember forever" |
| Gift-givers (birthdays, baby showers) | Easy to order, impressive to give, memorable | "Takes 5 minutes to create. Will be kept for years." |

## Pricing (use exact numbers)

- PDF Download: **$9.99**
- Softcover Book + PDF: **$29.99**
- Hardcover Book + PDF: **$44.99**

Don't round up or approximate. Don't say "under $50" — say the number.

## Key product facts to use accurately

- 36 pages, fully illustrated — every story spread has a full-page illustration on the left
- Printed by Lulu, 7.5×7.5 inch premium quality — ships to 25 countries
- PDF delivered by email within minutes of purchase
- Printed book ships in 5-7 business days
- Works for groups: siblings, cousins, or friends can all be heroes in the same book
- Three creation modes: pick a ready-made story (instant), enter keywords (Claude generates), or write your own story (Claude polishes)
- Kids aged 1-9; toddler stories have a word-for-word refrain; older kids get richer plots

## Platform-specific rules

### Blog posts (SEO-first)

Target these keyword clusters (one per post, naturally woven in):
- `personalized children's books` / `personalised books for kids`
- `custom storybooks` / `custom children's books`
- `gifts for 5 year olds` / `birthday gifts for kids`
- `make your child the hero of a story`
- `unique gifts for grandchildren`

Structure: H1 target keyword → 150-word intro → 3-4 H2 subheadings → CTA at end. 800-1200 words. Link naturally to `onceuponmebooks.com` once per post. No keyword stuffing. Ready-to-use posts are in `marketing/`.

### Reddit (r/Parenting, r/daddit, r/Mommit, r/GiftIdeas)

Rules: Be a person, not a brand. Lead with the story/experience, not the product. Only mention Once Upon Me naturally at the end or in comments if someone asks. Never post more than once per month per subreddit. Template posts are in `marketing/reddit-posts.md`.

Format: Plain text, no markdown (Reddit renders it but it feels polished/fake in parenting subs). 150-250 words. Conversational.

### Instagram / TikTok captions

Hook in line 1 (before "more"). Emotional payoff before CTA. Hashtags at the end (not inline): `#personalizedbooks #kidsbooks #giftideas #storytime #childrensbooks #onceuponme`. Max 5-7 hashtags. Link to onceuponmebooks.com in bio — don't put URLs in captions.

Video content script arc: 0-3s hook → 3-15s product in use (generation or PDF reveal) → 15-25s emotional moment (child seeing themselves) → 25-30s CTA.

### Pinterest pins

Title (max 100 chars): keyword-first. Description (max 500 chars): 2-3 sentences, keyword-rich but warm. Include price. End with URL. Pin images should be 1000×1500px (2:3 portrait). Boards: "Children's Book Ideas", "Personalized Gifts for Kids", "Unique Birthday Gifts", "Gift Ideas for Grandchildren".

### Email sequences

Tone is the warmest of all channels — assume they already love us and just need gentle prompts. Subject lines: short, personal, emoji ok. Avoid "URGENT", "ACT NOW", % off (until we have promotions). Full sequences in `marketing/email-sequences.md`.

## Content types and templates

### Social caption (short)
```
[Hook — specific moment or feeling]

[1-2 sentences of context or product fact]

[Soft CTA — "Link in bio to create yours"]

[hashtags]
```

### Blog post intro
```
[Open with a parent's real moment — not "Are you looking for..."]
[Bridge to the problem this solves]
[Once Upon Me as the solution — 1 sentence, no hype]
[What the post covers — 1 sentence]
```

### Gift-description blurb (for Pinterest, product listings)
```
[What it is — one warm sentence]
[What makes it special — one fact]
[Who it's for + occasion]
[Price + where to get it]
```

## Guardrails

- Never claim face swap / likeness matching — that feature is deferred. The illustrations capture the described appearance (hair color, features) but are drawn, not photo-realistic.
- Shipping: only say "5-7 business days" for printed books, and only in markets we ship to (25 countries including US, UK, CA, AU). Don't promise specific dates.
- Don't mention Stripe, Railway, Cloudinary, Lulu by name in customer-facing copy.
- Don't say "AI-generated" in a way that sounds cold — say "created just for them" or "a story only your child can have."
- Price accuracy matters: if prices change (planned: $19.99/$34.99/$44.99 once face swap ships), update the pricing section above first.
- All children's content must pass the 8-category safety review. Marketing copy itself doesn't need the filter — but if you're writing example story pages, run them through `/children-content-safety`.

## Output format

For any piece of content:
1. Write the content ready to use (no "here's a draft" preamble)
2. Call out any facts you assumed or couldn't verify
3. If writing for SEO, note the target keyword and where it appears naturally
4. For social: include character count if it matters for the platform
