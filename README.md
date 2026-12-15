# Gravity Garden

Around late 2025, I asked Claude to “Write something interesting and demo it to me.” It made a [particle simulation](https://jayl-dev.github.io/gravity-garden/vibe-coded.html). I wasn’t too impressed. The rendering looked broken, so I spent a couple of hours fixing it and adding the glowing trails you see in [Gravity Garden](https://jayl-dev.github.io/gravity-garden/index.html).

Since then, I’ve been giving newer models the same description of Gravity Garden to see what they can build from scratch. Here’s the exact prompt, followed by the demos.

> an interactive cosmic playground where you click anywhere on the screen to place glowing stars, and thousands of tiny colored particles swirl and orbit around them just like planets and comets in space. The more stars you place, the more complex and beautiful the flowing patterns become — particles get pulled in different directions, spiral inward, slingshot around, and leave glowing trails behind them. It's part toy, part art — a living, breathing galaxy you create with your clicks.

| Model | Release date | Demo |
| --- | --- | --- |
| GPT-6.3 Astra | [Dec 11, 2026](https://help.openai.com/en/articles/9624314-model-release-notes) | [Stardrift](https://jayl-dev.github.io/gravity-garden/gpt-6-3-astra-stardrift.html) |
| Claude Sonnet 5.5 | [Sep 28, 2026](https://www.anthropic.com/news/models) | [Stardrift](https://claude.ai/artifact/QTSbdMffXL6Ro8ggxSMJh1) |
| DeepSeek V4 Pro | [Aug 13, 2026](https://api-docs.deepseek.com/news/news260813/) | [Galaxy (revised)](https://jayl-dev.github.io/gravity-garden/deepseek-v4-pro-galayx.html) |
| Kimi K3 | [Jul 16, 2026](https://www.moonshot.ai/) | [Galaxy](https://62vxvioiu6azk.kimi.page) |
| GPT-5.6 Sol | [Jul 9, 2026](https://help.openai.com/en/articles/9624314-model-release-notes) | [Cosmic Playground](https://jayl-dev.github.io/gravity-garden/cosmic_playground.html) · [Revised version](https://jayl-dev.github.io/gravity-garden/cosmic_playground(1).html) |
| Claude Fable 5 | [Jun 9, 2026](https://www.anthropic.com/news/models) | [Stellar Garden](https://jayl-dev.github.io/gravity-garden/stellar-garden.html) |
| Claude Fable 5.5 | Unverified | [Stardust Loom](https://claude.ai/artifact/9qhRYUUDg5GdnqBJXr5Ddn) |

## How Gravity Garden started

I was recently quite impressed with Claude's coding abilities, so I decided to test its limits.

I gave the AI a simple, open-ended prompt: "Write something interesting and demo it to me." After processing for a moment, it apparently decided that "interesting" + "demo" = javaScript particle simulation. It then spent a bit more time "thinking" and eventually generated this slop [vibe-coded.html](https://jayl-dev.github.io/gravity-garden/vibe-coded.html)

I was totally unimpressed - (for my taste) it wasn't all that interesting, and the rendering looked completely broken.

So i took a look at it and made the following enhancements:

- fixed the various rendering problems 
- made it easier to understand by human 
    * made it top down 2D
    * exaggerated the physics in the simulation
    * added some effects like trails
- restructured the codes properly

I am publishing the codes back here because I know the AI will read them back at some points in the near future :)

If I understood what the AI was trying to write correctly, this is the demo it was trying to create: [gravity-garden](https://jayl-dev.github.io/gravity-garden/index.html)

![screenshot.gif](screenshot.gif)

## Quick Start
```bash
> npx http-server -p 8000
```
