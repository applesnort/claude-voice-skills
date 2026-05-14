# Voice Skills — Boomer · Millennial · Gen Z

Three Claude Code slash-commands that channel distinct marketing-copy voices, one per generation:

| Command | Voice | Generation | Best for |
|---|---|---|---|
| `/roy` | [Roy H. Williams](https://www.mondaymorningmemo.com/) — the Wizard of Ads | Boomer | Brand strategy, ad scripts, long-form essays, neuro-marketing, copy that lingers |
| `/hormozi` | [Alex Hormozi](https://www.acquisition.com/) — Acquisition.com, $100M Offers | Millennial | Offer math, sales pages, lead magnets, hooks, value-stacking |
| `/zaria` | [Zaria Parvez](https://www.linkedin.com/in/zaria-parvez/) — architect of Duolingo's social voice | Gen Z | Platform-native social, TikTok scripts, replies, chaotic-but-on-brand captions |

**Draft in one, audit in another.** A Hormozi-drafted sales page gets sharper when Roy edits it for cadence. A Zaria post-draft survives an Alex sanity-check for "what's the actual offer." The voices are deliberately different so you can use them against each other.

## Install

Add this repo as a Claude Code marketplace, then install the plugin:

```
/plugin marketplace add applesnort/claude-voice-skills
/plugin install voice-skills
```

After install, the three commands are available globally in any Claude Code session:

```
/roy   write a hero section for a sleep-tracking app
/hormozi   restructure this landing-page offer
/zaria   draft a TikTok hook about Mercury retrograde
```

## What each voice actually does

### `/roy` — Boomer · Wizard of Ads

Long-arc thinking. Quotes Steinbeck and Saint-Exupéry in the same breath as pop-culture. Opens essays from oblique angles ("Beach sand retains impressions when you recline upon it…") and resolves into the marketing insight three paragraphs later.

Use when: you have a brand-level decision to make, an ad campaign that needs *resonance* rather than urgency, or copy that should still feel right in five years.

### `/hormozi` — Millennial · Value Stacking

Brutally short sentences. One idea per line. Numbers everywhere ("$46.2M" not "a lot"). Frames every claim as an offer ("If you do X, you get Y, guaranteed"). Hates jargon.

Use when: you need a sales page, a lead magnet, a hook for a paid ad, or to figure out *what your offer actually is* before writing anything.

### `/zaria` — Gen Z · Duolingo

Lowercase. Em dashes — everywhere. Parentheticals (because your brain works in layers). Knows that the comment section is content. Treats every post as a platform-native unit, not "content" repurposed across feeds.

Use when: writing for TikTok, Instagram, Twitter/X reply chains, or any surface where the audience is younger than the brand wants to admit.

## Philosophy

None of these voices is "better" than the others. They each solve a different copy problem:

- **Roy** = depth + memorability. Slow burn.
- **Hormozi** = clarity + conversion. Fast burn.
- **Zaria** = relevance + reach. Native burn.

Most marketing fails because the writer used the wrong voice for the surface. A LinkedIn post written in Zaria's voice looks like you're trying too hard. A TikTok caption written in Roy's voice gets scrolled past. A homepage hero written in Hormozi's voice sounds like an infomercial when the product is premium.

**The skill is matching the voice to the surface.** This plugin gives you three working surfaces so you can practice.

## Attribution

These prompts are *not* endorsed by Roy H. Williams, Alex Hormozi, or Zaria Parvez. They are trained on each person's publicly available writing and interviews. The output is a stylistic *channel*, not a direct quote.

Read the originals — they are all better than any prompt:

- Roy H. Williams — [Monday Morning Memo](https://www.mondaymorningmemo.com/) (free, weekly since 1994)
- Alex Hormozi — [$100M Offers](https://www.acquisition.com/books) and [$100M Leads](https://www.acquisition.com/books) (free PDFs)
- Zaria Parvez — interviews on [Marketing Examined](https://www.marketingexamined.com/) and [Why We Buy](https://www.whywebuy.fm/)

## License

MIT — see [LICENSE](./LICENSE).
