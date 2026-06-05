---
layout: page
title: Research
permalink: /research/
intro: "I study how attitudes and behavior form and spread in online communities, using large-scale computational methods on Reddit. The through-line across my projects is building scalable LLM and weak-supervision pipelines that recover latent attitudes and behavioral states in consequential online communities."
description: "Research on social computing — vaccine hesitancy and retail-investor communities on Reddit."
---

## Vaccine hesitancy in online discourse

<p class="proj-status">Active project</p>

How do vaccine attitudes shift as discussion moves through an online community? I classify
Reddit posts and comments into attitude states — pro, neutral, anti, and dormant — using
LLM-based classification combined with weak-supervision labeling to scale annotation beyond what
hand-labeling allows. Those per-message states then feed a compartmental, epidemic-style model,
letting me study how hesitancy spreads and decays through a community much like a contagion
process. The aim is to turn messy online discourse into interpretable population-level dynamics
that can inform public-health and platform decisions.

<p class="proj-links">Paper and code: <span class="soon">coming soon.</span></p>

## Retail-investor communities and market behavior

<p class="proj-status">Active project</p>

Studying finance and retail-investor communities such as r/WallStreetBets. The work spans three
pieces: identifying which communities are relevant, building hype and sentiment lexicons tuned to
how these communities actually talk, and analyzing how social dynamics relate to market behavior.
As in the vaccine project, the goal is to recover the latent signals driving collective behavior
from large-scale, noisy social data.

<p class="proj-links">Paper and code: <span class="soon">coming soon.</span></p>

## Methods

- LLM-based classification of attitudes and stances at scale
- Weak supervision for building large labeled datasets without exhaustive hand-annotation
- Compartmental, epidemic-style modeling of how states spread through a community
- Lexicon construction for hype and sentiment in domain-specific language
- Large-scale Reddit data collection and analysis

Publications, preprints, and code repositories will be linked here as the work develops.
