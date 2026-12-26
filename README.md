# Content Atlas Reels

Five skills that help Claude study Instagram reels and plan your next one. They compare a reel with the same creator's ordinary reels, because a big view count means little until you know what's normal for that account.

The figures come from our own counts of reels, including 3,217 posted by 38 creators between September and November 2026. You don't need a Content Atlas account.

## What it does

| Skill | Ask it |
|---|---|
| `check-reel-outlier` | Did this reel really beat the creator's usual, or does it only look that way? |
| `explain-viral-reel` | Why did this one do well when their others didn't? |
| `read-early-views` | It's a day old. Where will the views end up? |
| `write-reel-hook` | Write me five openings, or tell me what's wrong with this one. |
| `plan-reel` | Turn this idea into a shot list, built like these examples. |

## Try it

> Here are the views on this creator's last 24 reels. Which ones are outliers? 12400, 9800, 88000, …

> My reel has 6,200 views after one day and I usually get about 4,000. How is it doing?

> Here's the transcript of a reel that got 900k and three by the same person that got about 40k. What did the big one do differently?

> I'm filming a reel about fixing a wobbly table. I have a phone, a screwdriver and the table. Give me five hooks.

## What to give it

Claude can't watch a reel from its link. Paste the view counts, a transcript, or screenshots of the shots. A screenshot of the Reels tab on someone's profile has all the view counts you need to work out their median.

## What it can't tell you

- Why a reel did well for certain. Only the account's owner sees watch time, reach and saves, so an explanation is a guess to test.
- Which hook type is best. We compared ten types and [none was reliably better](https://contentatlas.ai/guides/which-instagram-hook-works-best).
- What your next reel will get.

We chose the creators in our figures, and many of them make videos about AI, software or gadgets. Other subjects may differ. The guides say how each figure was counted: [how often reels break out](https://contentatlas.ai/guides/how-often-do-reels-break-out) and [how fast they get their views](https://contentatlas.ai/guides/how-fast-do-reels-get-their-views).

## Data and privacy

The plugin is only instructions. It has no scripts, hooks or connectors, sends nothing to us, and doesn't sign in to Instagram. What you paste goes to Claude, like anything else in your chat.

## Install in Claude Code

```bash
git clone https://github.com/subhan-io/content-atlas-reels
claude --plugin-dir ./content-atlas-reels
```

## Help

Something wrong or confusing? [Open an issue](https://github.com/subhan-io/content-atlas-reels/issues).

Made by [Content Atlas](https://contentatlas.ai), a searchable library of creators' posts. MIT licence. Not affiliated with Instagram or Meta.
