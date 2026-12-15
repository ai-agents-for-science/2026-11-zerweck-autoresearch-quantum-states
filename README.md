# Autoresearch for quantum states

Shown at [AI Agents for Science Zurich](https://aiagentsforscience.com), 19 November 2026.

**Speaker:** Tristan Zerweck, PhD student, ETH Zurich

**Open the demo:** [aiagentsforscience.com/demos/2026-11-zerweck](https://aiagentsforscience.com/demos/2026-11-zerweck/)

![The overview page of the demo](preview.jpg)

## What the demo shows

Research agents that try to beat the best published energies of quantum many-body problems
(spin models, the 2D electron gas, hydrogen chains), each in its own loop:

1. An agent (Claude Code) reads the loop's notes and proposes one change to the code.
2. A GPU run trains the quantum state with that change.
3. A frozen scorer, which the agent cannot edit, measures the energy.
4. Lower than the best so far: kept. Otherwise discarded. Either way a note goes into the log.

The page shows every run of every agent over 14 days, one page per loop with its figure and
history, a loop that makes the simulation code faster, a loop that compresses quantum
circuits, and a daily agent that reads new arXiv papers.

## What is in this repository

- `page/`: the page as it was on 19 November 2026, 15 HTML files. Open `page/index.html` in a
  browser and click through. It loads nothing from the internet.
- `preview.jpg`: the picture in the gallery on aiagentsforscience.com.

Machine names, compute budget and costs are removed from this copy. The pages do not update; the
agents kept running after the talk.

## How to run it

To look at the page: download the repository (**Code → Download ZIP**), unpack it and open
`page/index.html`.

The loops, the scorer and the simulation code are not public yet.

## Where the agent struggled

From the page's FAQ:

- Of 1,274 record-loop runs marked crashed, 17 % were bugs in the agent's new code and 15 %
  were runs whose energy blew up or became NaN.
- Weight averaging (SWA, EMA) and variance or entropy regularisers never carried over from
  one model family to another.
- A score below the best published energy is only a claim: it counts only after a second
  measurement with a new seed agrees.

## Contact and citation

Tristan Zerweck, ETH Zurich. No paper yet.

## Licence

[Apache 2.0](LICENSE): use, change and share the pages and the picture, also commercially,
if you keep the licence notice. Copyright 2026 Tristan Zerweck.

## Use this as a template

This repository is an example for speakers at AI Agents for Science Zurich: put what you
showed into `page/` (or your code into the repository), fill in this README, and the
organisers link it from your demo on the website. To start your own, use
[demo-template](https://github.com/ai-agents-for-science/demo-template).
