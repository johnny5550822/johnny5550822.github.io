---
title: "Can My Pokémon AI Play a Different Game?"
description: "Zero-Shot Transfer from Top 25 in Gen 9 OU to Top 50 in Pokémon Champions, and Beyond"
tags: [Transfer learning, Game theory, Search, Pokémon]
doi: "10.5281/zenodo.24829468"
---

*Part II of the Team LittleStar series · Regulation M-C retrospective*

> **This is Part II.** [Part I](/blog/pokemon-ai-on-a-macbook/) covers how I trained the agent in Gen 9 OU on a MacBook, from imitation learning to search-guided distillation. **If you find this useful, please cite it** (a BibTeX entry is in [How to cite](#how-to-cite); DOI: [10.5281/zenodo.24829468](https://doi.org/10.5281/zenodo.24829468)).
>
> **Part III is out:** [*From a Pokémon AI on a MacBook to a Real-Time Strategic Assistant!*](/blog/pokemon-ai-strategic-assistant/) explores the agent as a strategic partner for a human player.

---

## Table of contents {#table-of-contents}

- [Executive summary](#executive-summary)
- [Back to the game I originally wanted to play](#back-to-the-game-i-originally-wanted-to-play)
- [A new battlefield](#a-new-battlefield)
- [The plan: three research approaches](#the-plan-three-research-approaches)
- [Approach I: Zero-shot transfer — same brain, different battlefield](#approach-i-zero-shot-transfer--same-brain-different-battlefield)
- [Approach II: Domain adaptation through repertoire optimization and game-theoretic planning](#approach-ii-domain-adaptation-through-repertoire-optimization-and-game-theoretic-planning)
- [Approach III: Supervised fine-tuning and recursive self-play](#approach-iii-supervised-fine-tuning-and-recursive-self-play)
- [Bonus: Exploring the limits of the adapted agent](#bonus-exploring-the-limits-of-the-adapted-agent)
- [Closing out Regulation M-C](#closing-out-regulation-m-c)
- [What I discovered](#what-i-discovered)
- [Next steps](#next-steps)
- [How to cite](#how-to-cite)
- [References](#references)

## Executive summary {#executive-summary}

On November 23, 2026, my Pokémon AI, **`fantastic_slowbro`**, crossed 1500 Elo on Pokémon Showdown's Pokémon Champions Battle Stadium Singles (BSS) Regulation M-C ladder. An archived official leaderboard captured it at **#42, with an Elo of 1503.58**.

The part I was most excited about was not just the rating. It was the neural networks behind it: **the policy and critic were still the ones I had trained for Gen 9 OU. Neither had received a single target-format weight update in this deployment.**

In machine learning, **transfer learning** is the idea of reusing knowledge learned in a source task or domain rather than starting from scratch in the target domain [2]. I wanted to begin with an especially interesting setting: **zero-shot format transfer**, where the pretrained neural networks are used in a new competitive environment without additional weight training. Could the battle intelligence learned in six-versus-six OU generalize to three-versus-three Champions BSS?

My answer came in two stages. First, I adapted the bot to play legally in BSS and immediately began evaluating and deploying the frozen model. Then I optimized the agent for the new domain using target-format benchmark games, repertoire screening, opponent usage statistics and a new game-theoretic preview planner. That second stage required experimentation and simulation, but **no supervised fine-tuning or self-play training of the deployed SD2.4 weights**. A separate Mega-aware training pilot was explored, but was not used for the Top-50 result. Only in the later learning track did I update the inherited networks.

In [my previous blog](/blog/pokemon-ai-on-a-macbook/) [1], I described how I went from imitation learning to reinforcement learning and search-guided distillation on a MacBook Pro and a small CPU server. My original ambition had been to make the Top 500. I ended up with two documented Top-25 appearances in Gen 9 OU, at #21 and #22. This time I wanted to ask a different question: if I changed the environment, how much of what the AI had learned would still be useful?

<figure>
  <a href="/assets/img/posts/littlestar-part2/fig01_transfer_overview.svg" title="Open full size"><img src="/assets/img/posts/littlestar-part2/fig01_transfer_overview.svg" alt="Two documented milestones, under different ladder rules" width="960" height="340" loading="lazy"></a>
  <figcaption><strong>Figure 1.</strong> Two competitive milestones in distinct formats. The October OU games were played before bot opt-in matchmaking; the November Champions capture is from the official bot-inclusive list. Ranks and Elo are not comparable measures of absolute strength across these environments. SD2.4 is a descendant of the SD2.3 OU ladder checkpoint, not the identical checkpoint that reached #22.</figcaption>
</figure>

The short version:

**Table 1. Research roadmap and findings.**

| Approach | What I tried | What I learned |
|---|---|---|
| I. Transfer | Reuse the OU policy and critic with a new simulator interface and search adapter | The frozen agent could compete in BSS; official captured rank #237 |
| II. Adapt the system | Select eight suitable teams and plan which three Pokémon to bring | Combined controlled gain of +11.3 percentage points; frozen agent captured at #42 |
| III. Learn | Fine-tune on BSS search targets, then repeat the search-and-distill loop | Better greedy head-to-head play; external searched gains remained uncertain |
| Bonus investigations | Explore alternative repertoires and inference-time computation | A later agent reached a reported 1513 peak Elo, but added complexity did not consistently help |

There is an important qualification: this is **frozen-weight transfer**, not a demonstration that the network can infer entirely new rules with no help. I adapted the rules interface, search, team selection and opponent beliefs. The later research also involved substantial target-domain training. Nor did I train a matched BSS agent from scratch, so I cannot put a number on the time or compute saved by transfer.

## Back to the game I originally wanted to play {#back-to-the-game-i-originally-wanted-to-play}

I grew up playing Pokémon. When I started LittleStar, the idea of building an AI that could play Pokémon Champions was one of my original motivations. In September I had already explored BSS with a hand-written agent. It was useful as a starting point, but it was not yet the learned policy-and-value system I wanted to build.

I spent the next chapter working in Gen 9 OU, where I could iterate on imitation learning, PPO, search and distillation. Each approach taught me something about making a small model stronger. The October 20 change to Pokémon Showdown's bot matchmaking policy ended my last unrestricted OU ladder run. I continued developing the agent, and on November 19 returned to Champions with a considerably more mature learned model.

As before, I directed the research with ChatGPT as research collaborator, Claude as engineer and Grok as an analyst. My role was to choose the research questions, challenge conclusions, prioritize experiments and decide what to deploy. The point of the project was not just to make a Pokémon bot. It was also to learn how to conduct applied AI research with a small, human-led team of AI agents.

This second chapter is about the difference between learning a skill and deploying that skill somewhere new.

## A new battlefield {#a-new-battlefield}

Pokémon battles are simultaneous-action games: both players choose moves before the turn resolves. The result depends on speed, move priority, accuracy, damage rolls and information neither player fully observes. Even within the same franchise, changing the rules changes what constitutes a good decision.

In OU, I bring six Pokémon and can use all six. In Champions BSS, I register six but choose only three before the battle starts. A seemingly excellent switch is useless if the Pokémon I want to switch to is sitting outside the battle.

**Table 2. Source and target domain comparison.**

| | Gen 9 OU | Champions BSS Reg M-C |
|---|---|---|
| Registered team | Six | Six |
| Pokémon available in battle | Six | Three |
| Battle level | Typically 100 | 50 |
| Signature mechanic | Terastallization | Mega Evolution |
| Preview decision | Choose a lead | Choose a trio and lead |
| Hidden information | Opponent sets | Sets and selected trio |
| Legal teams | OU rules | Regulation-specific rules |

Consider a team with a defensive core, a fast attacker, a setup sweeper and two specialized counters. In OU I can build a plan around switching among all six. In BSS I must decide before turn one which pieces of that plan to leave behind. There are 20 ways to choose three of six, and three choices of lead within each trio: 60 distinct preview decisions per player.

This is both a domain shift and a new planning problem. But it is not a completely unrelated game. Type matchups, switching incentives, preserving a useful Pokémon and many tactical patterns still matter. That shared structure gave me a reason to try transfer before training another network.

## The plan: three research approaches {#the-plan-three-research-approaches}

<figure>
  <a href="/assets/img/posts/littlestar-part2/fig02_research_roadmap.svg" title="Open full size"><img src="/assets/img/posts/littlestar-part2/fig02_research_roadmap.svg" alt="Three research approaches" width="960" height="355" loading="lazy"></a>
  <figcaption><strong>Figure 2.</strong> The research roadmap. The first two approaches keep the deployed neural weights frozen. Repertoire screening and preview planning use BSS data and simulation, but not neural training; the third approach updates weights. This is a conceptual roadmap, not a strict chronology. The ~#33 estimate inserts 1513 Elo into the archived November 23 bot-inclusive ladder; Superb reached 1513 later, so its actual peak rank is unknown.</figcaption>
</figure>

I organized the research around three ML questions: zero-shot generalization, agent-level domain adaptation, and supervised target-domain learning followed by recursive self-play. Once those were established, I explored a few additional deployment-time optimizations as a bonus investigation.

These were successive research questions, not one large randomized experiment. The distinction matters when interpreting the ladder.

## Approach I: Zero-shot transfer — same brain, different battlefield {#approach-i-zero-shot-transfer--same-brain-different-battlefield}

### Starting with the network I already had {#starting-with-the-network-i-already-had}

The source checkpoint was OU **SD2.4**, a descendant of the earlier SD2 search-distillation lineage. The policy had 12.76 million parameters; a separate critic used the same architecture. The policy provides a prior over actions, and the critic estimates the value of a battle position.

My first goal was to preserve both networks. A transfer experiment becomes harder to interpret if I change the model, the environment and the planner at once. Here I kept the model weights fixed while adapting the bot to operate in the new competitive environment.

<figure>
  <a href="/assets/img/posts/littlestar-part2/fig03_frozen_agent.svg" title="Open full size"><img src="/assets/img/posts/littlestar-part2/fig03_frozen_agent.svg" alt="Frozen networks and format-specific planning" width="960" height="380" loading="lazy"></a>
  <figcaption><strong>Figure 3.</strong> Conceptual architecture. The policy and critic are inherited from OU; legality, hidden-world sampling, preview selection and the Mega rule are target-format engineering. Search uses the external simulator, not learned MuZero dynamics.</figcaption>
</figure>

A few changes were unavoidable. The agent needed to obey the BSS action space, operate at the target level, represent the smaller selected team and handle Mega Evolution. I initially used a simple Mega activation rule rather than claiming that a network trained for Terastallization had automatically learned the new mechanic.

Search was another important piece. In OU the registered six form the battle team. In BSS the opponent's three selected Pokémon are unknown at preview and become revealed during battle. The adapted search, called F-C, samples plausible legal worlds consistent with public information, simulates candidate moves and evaluates the resulting positions. It does not read the actual hidden trio from the opponent.

Think of the policy as suggesting where to look and the critic as assessing how good the positions look. The simulator supplies the consequences of possible decisions. This division makes transfer practical: I can retain learned judgment while adjusting how the agent interacts with the new environment.

### Roadblock #1: Is search actually making my agent stronger? {#roadblock-1-is-search-actually-making-my-agent-stronger}

I compared the frozen model with and without search against Foul Play, a reference Pokémon agent [7]. The initial numbers were encouraging.

**Table 3. Frozen-weight baseline evaluation against Foul Play.**

| Agent | Win rate against Foul Play | 95% interval |
|---|---:|---|
| Archived heuristic | 42.6% | 36.7–48.7% |
| Frozen greedy policy | 44.4% | 39.1–50.0% |
| Greedy rerun | 42.5% | 37.0–48.0% |
| Frozen policy + F-C | 54.2% | 48.5–60.1% |

The first result looked exciting: F-C won 54.2%, compared with 42.5% for the greedy rerun, a gain of 11.72 percentage points. But I needed to answer one question before attributing this gain to search: **was my opponent equally strong in both experiments?** In the F-C arm, both my agent and Foul Play were running computationally expensive searches on shared CPU resources. Foul Play completed 13.8% fewer search iterations against F-C than against the greedy rerun, exceeding our prespecified 10% tolerance. Resource contention is a plausible explanation, not a separately established cause. So I could not distinguish the improvement from the possible effect of a weaker opponent search. This is why the Phase 1 win-rate contrast is descriptive, rather than confirmatory evidence. The problem was experimental fairness, not that the transferred agent failed to play.

The engineering outcome was more encouraging: the tests completed without game-ending illegal actions or timeout losses, and the hidden-world legality tests passed. The learned agent was operating in the new format. Whether its search made it stronger was a separate question.

### My first zero-shot transfer milestone: Top 250! {#my-first-zero-shot-transfer-milestone-top-250}

It worked! After adapting my pretrained OU bot to Pokémon Champions, I deployed it on the public competitive ladder as `agents_slowbro`. It reached **#237 with an Elo of 1407.8**, with an archived official record of 223–188 across 411 games.

I was genuinely excited. Just think about what had changed: the network had learned to play six-versus-six OU at level 100, yet it was now competing in three-versus-three battles at level 50 under a different metagame, with Mega Evolution instead of Terastallization. And I had not updated either neural network's weights.

How did I get the bot to that point? I focused on six engineering and inference-time adaptations:

1. **Observation space:** accommodate the smaller battle team, check level-50 state encoding and legal species, moves, items and abilities.
2. **Action space:** handle three-of-six selection, legal moves, switches and a rule-based Mega action.
3. **Team preview:** reuse the pretrained OU lead logits to rank six Pokémon, then select the top three.
4. **Inference-time planning:** adapt F-C search and the simulator rollouts to BSS.
5. **Opponent belief model:** sample plausible opponent selections and sets using target-format usage statistics, without reading private selections.
6. **Repertoire and validation:** use legal Reg M-C teams and validate replay, legality, latency and information boundaries.

<figure>
  <a href="/assets/img/posts/littlestar-part2/agents_slowbro_elo_407games.png" title="Open full size"><img src="/assets/img/posts/littlestar-part2/agents_slowbro_elo_407games.png" alt="Agents baseline Elo trajectory" width="1200" height="500" loading="lazy"></a>
  <figcaption><strong>Figure 4.</strong> Existing 407-game diagnostic trajectory. The 411-game official capture is a separate record; the counters differ and should not be pooled.</figcaption>
</figure>

This was an important demonstration of zero-shot neural transfer, not just a compatibility test. I now had a competitive agent in a new domain and a starting point for systematic adaptation. The rank is from the official bot-inclusive list; I did not train a matched BSS model from scratch.

## Approach II: Domain adaptation through repertoire optimization and game-theoretic planning {#approach-ii-domain-adaptation-through-repertoire-optimization-and-game-theoretic-planning}

### Roadblock #2: the battle starts before turn one {#roadblock-2-the-battle-starts-before-turn-one}

A good Pokémon player is not necessarily good at playing every team. I learned that lesson in OU while selecting Champion-8, and it became even more important in BSS.

Imagine that my policy is particularly good at managing a defensive team over long games. If a three-Pokémon subset removes the defensive backbone, that strength may never materialize. A strong battle policy can lose much of its advantage at team preview.

There were two opportunities: find teams the inherited agent plays well, and improve which three it chooses against an opponent.

### Finding eight teams {#finding-eight-teams}

I started with 100 candidates, derived from existing legal teams, ladder replay information and newly constructed teams. Rather than run the most expensive search on every candidate, I used a staged screening procedure.

<figure>
  <a href="/assets/img/posts/littlestar-part2/fig04_team_selection.svg" title="Open full size"><img src="/assets/img/posts/littlestar-part2/fig04_team_selection.svg" alt="Team selection funnel" width="960" height="380" loading="lazy"></a>
  <figcaption><strong>Figure 5.</strong> Screening proceeded from 100 candidates to 32 and then 16, followed by selection of eight using shrinkage and a diversity rule. The separate confirmation panel did not supply outcome labels for selection, but there was overlap in team construction and inferred set sources.</figcaption>
</figure>

**Table 4. Staged candidate screening.**

| Screening stage | Candidates | Additional games per candidate |
|---|---:|---:|
| Initial greedy | 100 | 16 |
| Additional greedy | 32 | 32 |
| Searched evaluation | 16 | 48 |
| Selected repertoire | 8 | Confirmation evaluated separately |

The goal was not to build the eight objectively best Pokémon teams. It was to identify eight teams that fit this particular agent and provide coverage across different situations. The selected repertoire became **BSS-8-v1**.

**Table 5. The eight selected BSS-8-v1 teams.**

| Team identifier | Registered Pokémon (preview species) |
|---|---|
| u60_47 | Lucario, Baxcalibur, Hippowdon, Glimmora, Gyarados, Rillaboom |
| regmc_cons_lucario | Lucario, Baxcalibur, Salamence, Primarina, Gholdengo, Golisopod |
| u60_46 | Hippowdon, Absol, Gyarados, Glimmora, Lucario, Archaludon |
| u60_69 | Hippowdon, Dragonite, Archaludon, Mimikyu, Metagross, Primarina |
| u60_21 | Floette, Corviknight, Starmie, Mamoswine, Hydreigon, Bellibolt |
| regmc_cons_golisopod | Golisopod, Gholdengo, Primarina, Salamence, Garchomp, Archaludon |
| u60_58 | Raichu, Corviknight, Garchomp, Primarina, Meowscarada, Delphox |
| regmc_demiru09_6167 | Dragonite, Floette-Eternal, Glimmora, Hippowdon, Kingambit, Starmie |

<figure>
  <a href="/assets/img/posts/littlestar-part2/fig08_u60_69_roster.svg" title="Open full size"><img src="/assets/img/posts/littlestar-part2/fig08_u60_69_roster.svg" alt="Example BSS-8 team u60_69" width="960" height="320" loading="lazy"></a>
  <figcaption><strong>Figure 6.</strong> One of the eight selected teams, u60_69. The six preview species are shown; Dragonite and Metagross are configured for Mega Evolution, but only one can Mega Evolve during a battle. Base-form sprites from the <a href="https://github.com/PokeAPI/sprites">PokeAPI sprite collection</a>; Pokémon artwork belongs to its respective rights holders.</figcaption>
</figure>

This is an example of a repertoire selected for the agent, not a claim that it is universally the best team. Notice that the bot still has to decide which three of these six to bring to each matchup.

### JPP-1: Game-theoretic joint preview planning {#jpp-1-game-theoretic-joint-preview-planning}

**Game theory was the inspiration behind JPP-1.** In a simultaneous-move game, the value of my strategy depends on the strategy chosen by my opponent. Team preview in BSS is exactly this kind of strategic decision: both players must commit to a trio and lead without observing the other's choice. I drew directly on the Pokémon team-selection framing of Reis et al. [9] and the imperfect-information planning ideas of Sokota et al. [10], using quantal response equilibrium (QRE) [8] as inspiration for modeling strategic responses and conditional value-at-risk (CVaR) [11] for risk-sensitive optimization. My contribution was to integrate these established ideas with the pretrained OU policy and critic and targeted simulator rollouts, rather than introduce a new general game-theory algorithm.

My initial approach reused the pretrained OU policy's lead-selection logits. I ranked the six Pokémon by their predicted lead probability, selected the three highest-scoring Pokémon, and used the highest-scoring one as the lead.

The limitation is fundamental: **three individually high-scoring Pokémon do not necessarily form the strongest three-Pokémon team.** The model's OU preview head was trained to choose a lead, not to optimize a jointly selected lineup. In BSS, the usefulness of one Pokémon depends on the other two, the lead, and which three the opponent brings.

I therefore reformulated preview as a combinatorial, simultaneous-move game under imperfect information. The goal was to maximize the expected value of a joint team selection against plausible opponent strategies while accounting for downside risk. I call the resulting planner **Joint Preview Planning (JPP-1)**.

<figure>
  <a href="/assets/img/posts/littlestar-part2/fig09_jpp1_method.svg" title="Open full size"><img src="/assets/img/posts/littlestar-part2/fig09_jpp1_method.svg" alt="JPP-1 algorithm overview" width="960" height="335" loading="lazy"></a>
  <figcaption><strong>Figure 7.</strong> JPP-1: construct a critic-based payoff matrix, model the opponent with smoothed strategic responses, score risk-adjusted choices, refine selected matchups using simulator rollouts, and choose the final trio and lead. Conceptual diagram, not empirical matrix data.</figcaption>
</figure>

**Step 1 — Enumerate the strategy space.** There are 20 possible trios and three lead choices per trio: 60 strategies per player, yielding a 60 × 60 payoff matrix. Exhaustively playing out 3,600 matchups would be expensive; instead, I use the inherited critic to initialize the matrix. For each sampled hidden opponent set, it evaluates turn-one states from both players' perspectives. The two estimates are combined into a zero-sum payoff surrogate.

**Step 2 — Model strategic responses.** Rather than assuming the opponent selects uniformly or always plays the single best response, I use iterative smoothed logit best responses with a blended prior. This is inspired by quantal response equilibrium (QRE) [8] and regularized imperfect-information reasoning [10], not an exact equilibrium solver. The resulting distribution q estimates the likelihood of each opposing trio and lead.

**Step 3 — Optimize for robustness.** Maximizing the mean predicted win probability alone can yield a brittle selection. I combine its expectation with lower-tail conditional value-at-risk (CVaR) [11]. For my strategy a, the score is:

$$
S(a)=(1-\rho)\,\mathbb E_{b\sim q}[M(a,b)]+\rho\,\mathrm{CVaR}_{\alpha,q}(M(a,b)).
$$

Here M(a,b) is the estimated payoff against opponent strategy b. The implementation uses ρ = 0.3 and α = 0.25, so 30% of the score reflects the mean payoff within the worst 25% of opponent probability mass. This provides a way to trade off expected performance and vulnerability to unfavorable matchups.

**Step 4 — Refine with simulation.** I take the six highest-scoring own strategies and six most likely opposing strategies, then use two greedy SD2.4-versus-SD2.4 rollouts per selected pair (up to 72 simulated games). I combine the rollout win rate with the critic estimate using the critic as four pseudo-observations. I recompute the response distribution and robust scores, then select the highest-scoring trio and lead.

The key insight is that I can reuse a learned OU value function to evaluate a new strategic decision problem without training a new preview network. Synergy, coverage, speed and Mega competition enter implicitly through the critic and simulator, rather than hand-designed explicit synergy terms. The planner only sees public preview information and sampled opponent sets, not the opponent's actual selection.

### Evaluating game-theoretic planning and repertoire optimization {#evaluating-game-theoretic-planning-and-repertoire-optimization}

An implementation problem in the original preview prior led to a corrected rerun. I use the corrected comparison here rather than combining results across the historical and corrected protocols.

<figure>
  <a href="/assets/img/posts/littlestar-part2/fig05_preview_results.svg" title="Open full size"><img src="/assets/img/posts/littlestar-part2/fig05_preview_results.svg" alt="Corrected confirmation rates and paired effects" width="960" height="395" loading="lazy"></a>
  <figcaption><strong>Figure 8.</strong> Corrected Phase 2 confirmation results; 512 games per arm. The intervals are nominal paired team-cluster intervals for contrasts against uniform-60 with original preview. Foul Play parity gap was 2.6%, within the prespecified tolerance.</figcaption>
</figure>

**Table 6. Controlled evaluation of JPP-1 and repertoire optimization.**

| Configuration | Win rate vs Foul Play | Difference vs control (95% CI) |
|---|---:|---|
| Uniform 60 + original OU preview | 54.5% | Reference |
| Uniform 60 + JPP-1 | 61.7% | +7.2 pp [1.2, 13.2] |
| BSS-8 + JPP-1 | 65.8% | +11.3 pp [5.1, 17.5] |

JPP-1 alone improved win rate by **+7.2 percentage points** on the same uniform repertoire, and JPP-1 combined with BSS-8 improved it by **+11.3 percentage points**. Both nominal 95% intervals exclude zero. The policy and critic were still frozen. I was improving the system surrounding the model rather than the learned representation.

There are limitations. Candidate construction overlapped with some confirmation teams; the selected demiru09 six also appeared in confirmation. The opponent sets inferred for the benchmark shared a usage-statistics source with the agent's planner. That may make hidden-world prediction more favorable than live play. And the corrected benchmark's preview compute was not identical to the time-bounded live implementation. The combined contrast is not a clean estimate of repertoire alone, and the corrected-versus-original difference is not an estimate of the bug fix's effect.

Still, this was the more defensible local result: the parity gate passed and the paired contrast supported the combined configuration in the tested benchmark.

### Top 50! {#top-50}

I deployed the frozen SD2.4 model with F-C, BSS-8-v1 and JPP-1 under the account `fantastic_slowbro`.

On November 23, it reached the preset 1500-Elo stopping target. A later official archived bot-inclusive leaderboard captured it at #42.

<figure>
  <a href="/assets/img/posts/littlestar-part2/rank42_fantastic_slowbro_highlighted.png" title="Open full size"><img src="/assets/img/posts/littlestar-part2/rank42_fantastic_slowbro_highlighted.png" alt="Archived official bot-inclusive leaderboard, fantastic_slowbro highlighted at #42" width="680" height="708" loading="lazy"></a>
  <figcaption><strong>Figure 9.</strong> Rows #33–#50 of the official bot-inclusive Reg M-C leaderboard as archived on November 23, 2026 at 2:28 PM PST, with <code>fantastic_slowbro</code> highlighted at #42 (Elo 1504, GXE 62.2%, Glicko 1594 ± 25). This is a rendering of the unmodified official JSON response, not a browser screenshot; no screenshot of the bot-inclusive list was archived. The default leaderboard hides bot accounts.</figcaption>
</figure>

**Table 7. Fantastic ladder capture and run records.**

| Measure | Value |
|---|---:|
| Captured official rank | **#42** |
| Captured Elo | **1503.58** |
| Archived profile counters | 349–248 |
| Complete rated run analysis | 361–250 (611 games) |
| Complete logged run | 361–252 (613 games) |
| Played-out record | 221–250 |
| Forfeit and inactivity wins | 140 |

The official capture and the complete local run analysis have different counters. The first is the evidence for rank and captured rating; the latter describes the run. The default bot-hidden leaderboard does not display the account. It is not a human-only ladder result.

<figure>
  <a href="/assets/img/posts/littlestar-part2/agents_fantastic_elo_overlay.png" title="Open full size"><img src="/assets/img/posts/littlestar-part2/agents_fantastic_elo_overlay.png" alt="Existing Elo overlay for Agents and Fantastic" width="1200" height="500" loading="lazy"></a>
  <figcaption><strong>Figure 10.</strong> Historical rating trajectories. Different accounts, opponents and exposure make this a descriptive overlay, not a randomized ablation. At the matched first 407 games, Fantastic had not surpassed Agents' rating.</figcaption>
</figure>

What made me proud was that the neural networks did not change between those two deployments. I had spent weeks teaching the OU model how to play; the learned knowledge was useful in a different competitive format.

That is the central milestone of this article. It is not a claim that I solved Champions, that I beat the human-only Top 50, or that target training had never started elsewhere. It is a concrete competitive achievement with an unchanged deployed neural network.

## Approach III: Supervised fine-tuning and recursive self-play {#approach-iii-supervised-fine-tuning-and-recursive-self-play}

### Stage 1: Supervised fine-tuning with a fixed teacher {#stage-1-supervised-fine-tuning-with-a-fixed-teacher}

Frozen-weight transfer gave me a strong starting point. The next question was whether training directly on BSS could make the model better.

In the previous chapter I used search to improve the decisions of a learned policy, then distilled those decisions back into a network. The student learns to approximate the stronger search distribution, so some of the expensive computation is moved from inference into training. This idea is related to expert iteration and search-based policy improvement [3–6].

I reused that general idea, now generating target-domain battle positions. The fixed teacher was SD2.4 with its search-based labeling procedure. This was supervised fine-tuning (SFT), specifically search-guided knowledge distillation: collect BSS trajectories from a sampled policy, use a fixed teacher to produce improved action distributions, then optimize the student with a supervised policy objective (KL-regularized) and value regression to observed terminal game outcomes. Unlike the following recursive phase, the teacher did not change as the student improved. The labels were not generated by exactly the same planner as the production F-C agent.

### Roadblock #3: A stronger policy is not necessarily a stronger search-assisted agent {#roadblock-3-a-stronger-policy-is-not-necessarily-a-stronger-search-assisted-agent}

I tested several ways of fine-tuning: update only part of the policy, update the critic too, or update both entire networks. I also compared roughly 6K and 12K training games.

**Table 8. Fixed-teacher supervised fine-tuning results.**

| Model | Greedy H2H vs SD2.4 | Greedy vs Foul Play | Confirmatory F-C vs Foul Play |
|---|---:|---:|---:|
| SD2.4 | 50.00% | 60.94% | 66.02% |
| Partial policy, 6K | 56.64% | 53.12% | 65.82% |
| Full policy/value, 6K | 59.77% | 58.20% | 67.38% |
| Partial policy, 12K | 56.25% | 58.20% | 67.97% |
| Full policy/value, 12K (SD2.5) | **61.33%** | 64.84% | 66.41% |

Greedy columns use 256 games per arm; confirmatory searched arms use 512. These are separate schedules, not interchangeable observations.

The full-network 12K student won 61.33% in greedy head-to-head against the source model. The gain over 50% was +11.33 pp [5.9, 16.8]. However, its searched external gain was just +0.39 pp [−5.5, 6.1]. The data did not establish that the searched agent had improved.

One possibility is that the student internalized decisions search was already able to recover. Another is that policy or critic changes altered the way search explores the tree. There could also be ordinary evaluation noise. These explanations are hypotheses, not identified mechanisms.

This was a useful reminder: if my real product is an agent with a planner, evaluating the policy alone is not enough.

### Stage 2: Recursive self-play and search-guided distillation {#stage-2-recursive-self-play-and-search-guided-distillation}

I then moved from fixed-teacher SFT to recursive self-play and expert iteration [3–6, 12]. Each student learned from its immediate-parent teacher using a fresh 10K-game generation batch, with a mixture of self-play, historical and reference opponents. This is recursive data generation and supervised distillation, rather than an online PPO update. SD2.5 → SD2.6 → SD2.7 → SD2.8 formed the target-domain learning lineage. The policy was taught with search-derived labels; the critic continued to receive observed outcomes. The research chapter generated 30K games and 169,249 training labels, in addition to calibration and evaluation games.

<figure>
  <a href="/assets/img/posts/littlestar-part2/fig06_learning_results.svg" title="Open full size"><img src="/assets/img/posts/littlestar-part2/fig06_learning_results.svg" alt="Recursive lineage and external searched effects" width="960" height="390" loading="lazy"></a>
  <figcaption><strong>Figure 11.</strong> Each recursive child's external F-C effect relative to its immediate parent. Nominal 95% intervals all include zero. These are different parent-child comparisons, not a common-baseline performance curve.</figcaption>
</figure>

**Table 9. Recursive self-play: child-versus-parent comparisons.**

| Child | External F-C gain (95% CI) | F-C H2H vs parent | Greedy H2H vs parent |
|---|---|---:|---:|
| SD2.6 | +3.32 pp [−2.51, 9.32] | 54.69% | 57.03% |
| SD2.7 | −0.20 pp [−5.16, 4.77] | 49.80% | 51.17% |
| SD2.8 | −0.59 pp [−6.25, 4.92] | 48.44% | 55.86% |

SD2.6 was the only recursive child with favorable point estimates on all four measured endpoints, including greedy play against the external opponent. Its searched head-to-head interval narrowly favored it, but the external result was uncertain. Later generations did not establish further searched gains. I chose SD2.6 for deployment rather than assuming the last checkpoint must be the best.

The approximately 47.6 hours recorded for this recursive chapter included much more than optimization; reported optimizer time was about seven minutes. The remainder of the pipeline involved generating games, search labels, calibration and evaluation. These are stage-wall-time totals, not matched end-to-end costs or a comparison with training from scratch.

This chapter changed how I think about compute: training a compact network can be cheap relative to collecting the experience that makes the network useful.

## Bonus: Exploring the limits of the adapted agent {#bonus-exploring-the-limits-of-the-adapted-agent}

Once I had a competitive transferred agent and a target-trained descendant, I investigated a few additional hypotheses. These were exploratory rather than the main transfer-learning contribution.

### Can a smaller repertoire improve performance? {#can-a-smaller-repertoire-improve-performance}

Using 721 eligible SD2.6 ladder games, I fitted a regularized logistic regression model accounting for team, opponent identity, rating and run. Standardizing to a fixed observed opponent distribution suggested u60_69 and u60_47 (BSS-2-v1) might outperform the four-team repertoire: predicted 60.80% versus 51.82%. These are retrospective estimates, not prospective win rates.

`superb_slowbro` with SD2.6 and BSS-2 reached a **reported peak Elo of 1513**. Inserting that rating into the official November 23 bot-inclusive leaderboard gives approximately **#33** (32 entries had higher Elo); its actual peak occurred later and was not captured. The run ultimately finished 276–222 across 498 logged games, at Elo 1097. Peak achievement and sustained performance are different.

**Table 10. Reg M-C ladder deployments.**

| Account | Model / repertoire | Peak or captured Elo | Rank evidence |
|---|---|---:|---|
| agents_slowbro | SD2.4 / uniform 60 | 1407.8 captured | #237 |
| fantastic_slowbro | SD2.4 / BSS-8 | 1503.58 | #42 |
| awesome_slowbro | SD2.5 / BSS-8 | 1507 | Not asserted |
| splus_slowbro | SD2.6 / BSS-8 | 1493 | Not asserted |
| splendid_slowbro | SD2.6 / four teams | 1427 | #415 at stop (Elo 1352) |
| superb_slowbro | SD2.6 / BSS-2 | 1513 reported | ~#33 on Nov 23 reference snapshot only |

<figure>
  <a href="/assets/img/posts/littlestar-part2/awesome_slowbro_elo_vs_game.png" title="Open full size"><img src="/assets/img/posts/littlestar-part2/awesome_slowbro_elo_vs_game.png" alt="Existing intermediate SD2.5 trajectory" width="1430" height="506" loading="lazy"></a>
  <figcaption><strong>Figure 12.</strong> The intermediate Awesome run illustrates why peak Elo is not a measure of sustained superiority. These deployments are observational, not randomized comparisons.</figcaption>
</figure>

### Can the agent adapt its repertoire online? {#can-the-agent-adapt-its-repertoire-online}

Adaptive repertoire selection (ARS) forecasts the opponent mix from recent games, applies shrinkage and refreshes an active three-team subset every five valid games. It chooses a team before matchmaking. The system worked mechanically (103 rebuilds, 25 active-set changes, no fallbacks), but the randomized exploit-versus-explore comparison was +0.3 pp [−10.0, 11.0], while the time-confounded adaptive-versus-static comparison was +1.4 pp [−4.5, 7.6]. There was no demonstrated competitive benefit, so I retired it.

### Does more inference-time computation help? {#does-more-inference-time-computation-help}

A tester's observations motivated a critic audit across 1,965 live SD2.6 battles. The critic remained informative at real roots (all-stage AUROC 0.791 versus HP baseline 0.760), while horizon-matched search optimism was +0.086 [0.057, 0.115], especially for setup moves (+0.118 [0.097, 0.139]). Root calibration does not guarantee leaf-state calibration. More offline compute reduced regret against a deeper same-model reference, but the reference is not ground truth.

<figure>
  <a href="/assets/img/posts/littlestar-part2/fig07_search_results.svg" title="Open full size"><img src="/assets/img/posts/littlestar-part2/fig07_search_results.svg" alt="Adaptive search effects and uncertainty" width="960" height="390" loading="lazy"></a>
  <figcaption><strong>Figure 13.</strong> H5 gameplay differences relative to production search (200 matched slots per arm). 4× compute: −5.0 pp [−12.5, 2.5], confounded by opponent compute (Foul Play +15.6% iterations, above the 10% criterion used in Phase 2); tested gap-adaptive rule: −11.0 pp [−19.5, −2.5], with a smaller opponent-compute gap (+3.2%; this study set no parity threshold).</figcaption>
</figure>

I kept the production critic and search budget. The experiments did not establish a gameplay advantage for added compute, and the tested adaptive rule was worse. I see search optimism and opponent-prior reliability as future research questions, not reasons to assume that a larger search will automatically improve the agent.

## Closing out Regulation M-C {#closing-out-regulation-m-c}

On December 2 JST, the M-C ladder became unavailable and I paused the bot. The frozen stable artifact for this chapter was SD2.6 with the F-C planner, corrected JPP-1, the original Mega rule and uniform BSS-8-v1. A state-reconstruction patch was included in the historical v3.0.1 closeout; that patch did not change weights and is not credited retroactively for earlier peaks.

**Table 11. Final Reg M-C production configuration.**

| Component | Historical M-C closeout |
|---|---|
| Policy / critic | SD2.6 |
| Battle search | F-C, horizon 5, 16 sampled worlds |
| Simulation budget | 256 + 128 conditional |
| Preview | Corrected JPP-1 |
| Mega Evolution | Original rule |
| Default repertoire | Uniform BSS-8-v1 |
| Optional repertoire | BSS-2-v1 |
| Adaptive repertoire | Disabled |

## What I discovered {#what-i-discovered}

There are several kinds of evidence in this article. A captured leaderboard rank is an external observation; a parity-controlled paired comparison tests a particular intervention; a diagnostic measures something about a model or planner; a deployment decision balances incomplete evidence with engineering constraints.

I do not want to confuse these.

**Table 12. Summary of scientific discoveries.**

| Research question | Evidence | Conclusion |
|---|---|---|
| Can OU weights transfer? | #237 and #42 official bot-inclusive captures with frozen SD2.4 | Competitive reuse demonstrated in this setting |
| Can format-specific planning help? | +11.3 pp [5.1, 17.5] in corrected confirmation | Combined configuration improved the tested benchmark |
| Does BSS fine-tuning improve greedy play? | SD2.5 61.33% H2H vs source | Supported local greedy comparison |
| Does recursive training improve production search? | SD2.6 favorable point estimates; external CI includes zero | Selected under uncertainty; no monotonic searched improvement |
| Are narrow or adaptive portfolios better? | 1513 reported peak; ARS comparisons unresolved | No robust superiority established |
| Does more search help? | Offline regret improves; gameplay does not establish a benefit | No promotion of tested alternatives |

This research does not establish superiority over training from scratch, generalization to other game families, equivalence between simulators and the Nintendo application, or sustained Top-50 strength. The local studies reuse panels, some opponent-set inference sources overlap, and there are no independent training-seed replications for the adapted lineage.

There is one lesson I keep coming back to: **the unit of optimization is the agent, not just its network.** A model that is good at choosing moves still needs the right observation interface, legal action handling, sensible beliefs about hidden information, a useful team repertoire and a planner whose errors it can tolerate.

Sometimes the best improvement was not a weight update at all. Sometimes a better policy did not improve the planner. Sometimes an apparently more sophisticated strategy was worse than a simple fixed baseline.

## Next steps {#next-steps}

In Part I I wanted to know whether a small, independently built AI could become competitive in Pokémon. In Part II I wanted to know whether its learned knowledge could survive a change in the rules.

I am pleased that the answer to the second question was yes, in at least one meaningful and documented setting. The frozen agent reached #42 on the official bot-inclusive Champions BSS ladder. The later adaptation work gave me a deployable target-trained descendant and a clearer understanding of what did not help.

My next research question is whether this knowledge can transfer again, from Regulation M-C to Regulation M-D, where the legal Pokémon and competitive environment change. That is future work for this article; no M-D results are included here.

Thank you to the Pokémon Showdown, Metamon and Foul Play communities, and to the people who provided feedback on the agent. I also appreciate the role of my AI research collaborators throughout the project.

**Update:** [Part III, *From a Pokémon AI on a MacBook to a Real-Time Strategic Assistant!*](/blog/pokemon-ai-strategic-assistant/), features Hayden Chiu's Champions Bridge, which turns this agent into a real-time assistant for a human player.

---

## How to cite {#how-to-cite}

If you found this post interesting or its methods useful, please cite it (DOI: [10.5281/zenodo.24829468](https://doi.org/10.5281/zenodo.24829468)). For the Gen 9 OU training methods, please also cite [Part I](https://doi.org/10.5281/zenodo.24435628).

```bibtex
@misc{ho2026littlestar2,
  author       = {Ho, Johnny},
  title        = {Can My Pok{\'e}mon {AI} Play a Different Game? Zero-Shot Transfer from Top 25 in Gen 9 {OU} to Top 50 in Pok{\'e}mon Champions, and Beyond},
  year         = {2026},
  month        = dec,
  doi          = {10.5281/zenodo.24829468},
  howpublished = {Blog post, \url{https://johnny5550822.github.io/blog/pokemon-ai-champions-transfer/}},
  note         = {Team LittleStar, Part II}
}
```

## References {#references}

1. Ho, K. C. (2026). [How I Trained a Competitive Pokémon AI Agent Using a MacBook in Less Than 2 Months!](https://doi.org/10.5281/zenodo.24435628).
2. Pan, S. J., & Yang, Q. (2010). A survey on transfer learning. *IEEE TKDE*. [DOI](https://doi.org/10.1109/TKDE.2009.191).
3. Anthony, T., Tian, Z., & Barber, D. (2017). Thinking Fast and Slow with Deep Learning and Tree Search. *NeurIPS*. [Paper](https://proceedings.neurips.cc/paper/2017/hash/d8e1344e27a5b08cdfd5d027d9b8d6de-Abstract.html).
4. Silver, D., et al. (2018). A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play. *Science*. [DOI](https://doi.org/10.1126/science.aar6404).
5. Danihelka, I., et al. (2022). Policy improvement by planning with Gumbel. *ICLR*. [Paper](https://openreview.net/forum?id=bERaNdoegnO).
6. Schrittwieser, J., et al. (2020). Mastering Atari, Go, chess and shogi by planning with a learned model. *Nature*. [DOI](https://doi.org/10.1038/s41586-020-03051-4).
7. [Pokémon Showdown](https://github.com/smogon/pokemon-showdown), [Metamon](https://github.com/UT-Austin-RPL/metamon), and [Foul Play](https://github.com/pmariglia/foul-play).
8. McKelvey, R. D., & Palfrey, T. R. (1995). Quantal response equilibria for normal form games. *Games and Economic Behavior*, 10, 6–38. [DOI](https://doi.org/10.1006/game.1995.1023).
9. Reis, S., Reis, L. P., & Lau, N. (2021). VGC AI Competition — A New Model of Meta-Game Balance AI Competition. *IEEE CoG*. [DOI](https://doi.org/10.1109/CoG52621.2021.9618985).
10. Sokota, S., Vinitsky, E., Hu, H., et al. (2026). Scalable decision-making for games of imperfect information. *Nature*, 658, 55–59. [DOI](https://doi.org/10.1038/s41586-026-11036-y).
11. Rockafellar, R. T., & Uryasev, S. (2000). Optimization of conditional value-at-risk. *Journal of Risk*, 2(3). [DOI](https://doi.org/10.21314/JOR.2000.038).
12. Schrittwieser, J., et al. (2021). Online and Offline Reinforcement Learning by Planning with a Learned Model. *NeurIPS*. [Preprint](https://arxiv.org/abs/2104.06294).

**Software and credit.** Pokémon Showdown, Metamon, Foul Play and poke-env are independent open-source projects. The leaderboard in Figure 9 is rendered from Pokémon Showdown's public ladder data. Pokémon sprites in Figure 6 are from the [PokeAPI sprite collection](https://github.com/PokeAPI/sprites); the artwork is © The Pokémon Company and is not covered by this post's licence. Pokémon and all related names are trademarks of Nintendo, Creatures, and GAME FREAK. No affiliation or endorsement is implied.
