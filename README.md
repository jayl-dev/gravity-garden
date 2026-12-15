# Gravity Garden

Around late 2025, I asked Claude to “Write something interesting and demo it to me.” It made a [particle simulation](https://jayl-dev.github.io/gravity-garden/vibe-coded.html). I wasn’t too impressed. The rendering looked broken, so I spent a couple of hours fixing it and adding the glowing trails you see in [Gravity Garden](https://jayl-dev.github.io/gravity-garden/index.html).

Since then, I’ve been giving newer models the same description of Gravity Garden to see what they can build from scratch. Here’s the exact prompt, followed by the demos.

> an interactive cosmic playground where you click anywhere on the screen to place glowing stars, and thousands of tiny colored particles swirl and orbit around them just like planets and comets in space. The more stars you place, the more complex and beautiful the flowing patterns become — particles get pulled in different directions, spiral inward, slingshot around, and leave glowing trails behind them. It's part toy, part art — a living, breathing galaxy you create with your clicks.

| Model | First linked in README | Demo |
| --- | --- | --- |
| GPT-6.3 Astra | [Dec 14, 2026](https://github.com/jayl-dev/gravity-garden/commit/934fa50c9e30894264df483dc7115c10f52e8eec) | [Stardrift](https://jayl-dev.github.io/gravity-garden/gpt-6-3-astra-stardrift.html) |
| Claude Sonnet 5.5 | [Sep 29, 2026](https://github.com/jayl-dev/gravity-garden/commit/735b03dd4a426405ef09b4ad08e6788486a9ed18) | [Stardrift](https://claude.ai/artifact/QTSbdMffXL6Ro8ggxSMJh1) |
| Claude Fable 5.5 | [Sep 22, 2026](https://github.com/jayl-dev/gravity-garden/commit/f6beaea0b44cb231f9874683bb99b3d22aa68cc3) | [Stardust Loom](https://claude.ai/artifact/9qhRYUUDg5GdnqBJXr5Ddn) |
| DeepSeek V4 Pro | [Aug 15, 2026](https://github.com/jayl-dev/gravity-garden/commit/f8a6258d760b91b44809c3c5045291c41cb310d4) | [Galaxy (revised)](https://jayl-dev.github.io/gravity-garden/deepseek-v4-pro-galayx.html) |
| Kimi K3 | [Jul 16, 2026](https://github.com/jayl-dev/gravity-garden/commit/5f5c4cd20552113ad3a4ffe85b85b335ebcac282) | [Galaxy](https://62vxvioiu6azk.kimi.page) |
| GPT-5.6 Sol | [Jul 10, 2026](https://github.com/jayl-dev/gravity-garden/commit/af1d15ac21924bb0f2ca3b0c051d3146bf4d40c3) | [Cosmic Playground](https://jayl-dev.github.io/gravity-garden/cosmic_playground.html) · [Revised version](https://jayl-dev.github.io/gravity-garden/cosmic_playground(1).html) |
| Claude Fable 5 | [Jun 11, 2026](https://github.com/jayl-dev/gravity-garden/commit/11c47fae1a0b0839857429de95884f805f3df84a) | [Stellar Garden](https://jayl-dev.github.io/gravity-garden/stellar-garden.html) |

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
