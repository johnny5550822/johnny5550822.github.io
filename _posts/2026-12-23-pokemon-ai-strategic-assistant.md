---
title: "From a Pokémon AI on a MacBook to a Real-Time Strategic Assistant!"
description: "Exploring human–AI collaboration beyond the simulator"
tags: [Human–AI collaboration, Transfer learning, Pokémon]
# doi: "10.5281/zenodo.NNNNNNNN"   # add after Johnny reserves it (docs/zenodo/README.md, Part III)
---

*Part III of the Team LittleStar series · Featuring the work of Hayden Chiu*

> **This is Part III.** [Part I](/blog/pokemon-ai-on-a-macbook/) covers how I trained the agent in Gen 9 OU on a MacBook, and [Part II](/blog/pokemon-ai-champions-transfer/) covers how it transferred to Pokémon Champions. **If you find this useful, please cite it** (a BibTeX entry is in [How to cite](#how-to-cite)).

---

## Table of contents {#table-of-contents}

- [From a simulator agent to a strategic partner](#from-a-simulator-agent-to-a-strategic-partner)
- [Seeing the assistant in action](#seeing-the-assistant-in-action)
- [A brief observation from the earlier competitive exploration](#a-brief-observation-from-the-earlier-competitive-exploration)
- [The bigger vision: beyond Pokémon](#the-bigger-vision-beyond-pokemon)
- [How to cite](#how-to-cite)
- [References](#references)

---

In [Part I](/blog/pokemon-ai-on-a-macbook/), I wrote about training a compact Pokémon AI on my MacBook Pro and a small CPU server in less than two months. In [Part II](/blog/pokemon-ai-champions-transfer/), I explored how that model's battle intelligence could transfer from Gen 9 OU to a different competitive format. Both chapters were about building an agent that could make its own strategic decisions inside Pokémon Showdown.

This time, I wanted to ask something different: **what if the same AI could become a strategic partner, instead of an autonomous player?**

Imagine playing a friendly Pokémon battle, with an AI assistant beside the game suggesting a move you might not have considered. You can weigh its suggestion against your own judgment, try a new tactic, or ignore it entirely. The game is still yours to play.

That is the idea my collaborator **Hayden Chiu** brought to life. He built Champions Bridge, a macOS tool that allows our LittleStar agent to provide real-time suggestions while a person plays Pokémon Champions on a phone. For me, seeing a model that started as a small-compute research project become part of a human–AI system is incredibly exciting. Pokémon Champions is just one example of where this kind of strategic assistant could be explored.

## From a simulator agent to a strategic partner {#from-a-simulator-agent-to-a-strategic-partner}

Hayden led the design, implementation and testing of Champions Bridge. I contributed the trained LittleStar model, helped formulate the idea, and provided technical advice and feedback. He built the initial assistant in nine days, working with Claude Code as his coding partner. I highly recommend his [technical write-up](https://haydenchiu.github.io/blog/pokemon-champions-assistant/) ([DOI](https://doi.org/10.5281/zenodo.24848399)), which describes the fascinating engineering challenges in much more detail.

The key challenge was that LittleStar had learned to reason about Pokémon battles in an open-source simulator. It did not know how to interpret the screens of a mobile game. Rather than train an entirely new model, Hayden built a bridge between the two.

<figure>
  <a href="/assets/img/posts/littlestar-part3/fig01_human_in_the_loop.svg" title="Open full size"><img src="/assets/img/posts/littlestar-part3/fig01_human_in_the_loop.svg" alt="Conceptual workflow: game display, bridge, LittleStar suggestions and human decision" width="920" height="278" loading="lazy"></a>
  <figcaption><strong>Figure 1.</strong> The human-in-the-loop architecture. The bridge connects visible game information to LittleStar's existing strategic model and search system. The player remains responsible for every action.</figcaption>
</figure>

The Mac observes the mirrored phone display, interprets visible battle information and reconstructs a representation that LittleStar understands. The model and its search system suggest possible actions, displayed alongside the game. The player then decides what to do. The initial prototype used iPhone Mirroring, and the bridge subsequently gained Android support.

What I like about this design is the separation of responsibilities. The interface translates observations, the AI reasons about the strategic position, and the human is firmly in control. This is a different way to reuse a trained model: we are adapting the way it interacts with the world, rather than retraining it to recognize pixels from scratch.

## Seeing the assistant in action {#seeing-the-assistant-in-action}

The demonstrations in Hayden's [article](https://haydenchiu.github.io/blog/pokemon-champions-assistant/), recorded during our earlier prototype exploration, show what it looks like to play alongside the AI. The game is displayed together with the assistant, so the player can consider its recommendation before choosing an action.

The assistant can suggest moves or switches and display agreement between independent searches. When the system cannot reliably reconstruct part of the battle, it also surfaces a warning. Neither a shared recommendation nor search agreement guarantees a correct decision.

For me, the fun part is that the AI gives a player something to think about. It may suggest setting up rather than attacking, switching rather than staying in, or looking beyond the most obvious move. Those suggestions are a starting point for human reasoning, not a substitute for it.

The engineering feedback also flowed in both directions. Hayden's work exposed a problem in LittleStar's live-state reconstruction involving the duration of an opposing Aurora Veil. We corrected the screen-duration handling in the v3.0.1 patch without changing the learned weights. Integrating the agent with a different interface gave us another way to discover and investigate real engineering limitations.

## A brief observation from the earlier competitive exploration {#a-brief-observation-from-the-earlier-competitive-exploration}

Hayden's [December 2 report](https://haydenchiu.github.io/blog/pokemon-champions-assistant/) also documents an earlier Regulation M-C ranked singles exploration. On December 1, he recorded a human-assisted season-high placement of **approximately #3,700 worldwide (Top 4,000), Master Ball Tier, Rank 2**, and a rating of 1,977. That is an exciting historical observation for a collaboration built on a compact model lineage originally trained without a large GPU cluster.

The same historical study reported suggestions at 97% of live decisions (1,308 of 1,350), with a median wait of six seconds; 252 suggestions were flagged as incomplete. These are useful observations about the prototype's operation under a decision deadline, not evidence that its advice was accurate or that it improves a player's performance.

**Disclaimer:** This project is an independent, noncommercial research exploration. The assistant is designed for human-in-the-loop strategic exploration, not automated gameplay or unfair competitive advantage. LittleStar was trained on Pokémon Showdown and publicly available research data, not recordings of the official game. Its use must comply with applicable game rules and fair-play policies. This project is not affiliated with or endorsed by Nintendo or The Pokémon Company.

## The bigger vision: beyond Pokémon {#the-bigger-vision-beyond-pokemon}

What began as a childhood hobby has become a much more interesting machine learning question. Can we build a model that learns strategic knowledge once and reuses it across many environments, even when the rules, uncertainty and available actions change?

My longer-term ambition is to explore a **foundation model for strategic games**: a shared model that learns broadly useful concepts such as long-term planning, anticipating opponents, reasoning under hidden information and adapting to new rules, rather than training an entirely separate model for every game.

Building on our earlier work, I see several promising ingredients: **imitation learning from strong teachers and search-improved policies, reinforcement learning through self-play, Gumbel search [4], and MuZero-style Reanalyse [5]** to revisit previously collected simulator states and improve their training targets as the agent develops. AlphaZero's approach [6] — pairing neural policy and value networks with tree search and self-play — is a particularly inspiring precedent: the same learning algorithm achieved remarkable results in chess, shogi and Go. I want to explore a further step: can a single learned model share strategic representations across games and adapt efficiently when introduced to a new one? That remains an open research question, but imagine integrating such a model into different games as a strategic partner that helps people explore new ideas and understand alternative decisions.

Pokémon is our first testbed, not the destination. I am excited to see where this research takes us.

---

## How to cite {#how-to-cite}

If you found this post interesting, please cite it. For the assistant's engineering and the live observations, please also cite [Hayden Chiu's article](https://doi.org/10.5281/zenodo.24848399). For the underlying agent, please cite [Part I](https://doi.org/10.5281/zenodo.24435628) and [Part II](https://doi.org/10.5281/zenodo.24829468).

```bibtex
@misc{ho2026littlestar3,
  author       = {Ho, Johnny},
  title        = {From a Pok{\'e}mon {AI} on a {MacBook} to a Real-Time Strategic Assistant! Exploring Human--{AI} Collaboration Beyond the Simulator},
  year         = {2026},
  month        = dec,
  howpublished = {Blog post, \url{https://johnny5550822.github.io/blog/pokemon-ai-strategic-assistant/}},
  note         = {Team LittleStar, Part III. Featuring the work of Hayden Chiu}
}
```

## References {#references}

1. Ho, K. C. (2026). [How I Trained a Competitive Pokémon AI Agent Using a MacBook in Less Than 2 Months!](https://johnny5550822.github.io/blog/pokemon-ai-on-a-macbook/). [DOI 10.5281/zenodo.24435628](https://doi.org/10.5281/zenodo.24435628).
2. Ho, K. C. (2026). [Can My Pokémon AI Play a Different Game?](https://johnny5550822.github.io/blog/pokemon-ai-champions-transfer/). [DOI 10.5281/zenodo.24829468](https://doi.org/10.5281/zenodo.24829468).
3. Chiu, H. (2026, December 2). [Building a live AI assistant for Pokémon Champions](https://haydenchiu.github.io/blog/pokemon-champions-assistant/). [DOI 10.5281/zenodo.24848399](https://doi.org/10.5281/zenodo.24848399).
4. Danihelka, I., Guez, A., Schrittwieser, J., & Silver, D. (2022). [Policy improvement by planning with Gumbel](https://openreview.net/pdf/4f2c0c813d0fbe127329c69b1ba216fbcd95d52c.pdf). *ICLR*.
5. Schrittwieser, J., et al. (2021). [Online and Offline Reinforcement Learning by Planning with a Learned Model](https://arxiv.org/abs/2104.06294). *NeurIPS*.
6. Silver, D., et al. (2018). [A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play](https://doi.org/10.1126/science.aar6404). *Science*, 362(6419), 1140–1144.
