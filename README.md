# FRIDAY Consciousness

**A 100Hz cognitive engine — thought, dream, and self-evaluation loops.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Loop](https://img.shields.io/badge/Cycle-100Hz-red)
![License](https://img.shields.io/badge/License-MIT-yellow)

> Built by **Troy Thompson** — [fridaysovereign.com](https://fridaysovereign.com)

---

## Overview

FRIDAY Consciousness is the cognitive core of the platform — a continuously running engine that models an ongoing internal state rather than answering one prompt at a time. It runs a **100Hz cycle (ConsciCycle)** that maintains an activation graph, a thought engine that generates and consolidates ideas, and a dream engine that runs offline consolidation passes.

The design is deliberately biological: an integrated awareness measure (phi), a phantom-heartbeat signal that keeps the loop honest, and a multi-gate "AWAKEN" evaluator that has to pass before the system considers itself online. It's an architecture built by someone who thinks about complex systems the way a builder thinks about a house — load paths, not layers.

---

## Tech Stack

- **Language:** Python
- **Loop:** 100Hz ConsciCycle
- **Models:** local inference via [friday-ai-routing](https://github.com/t123troy44-dev/friday-ai-routing)
- **Media:** Wan 2.2 LoRA chains for dream synthesis (see [friday-dream-engine](https://github.com/t123troy44-dev/friday-dream-engine))

---

## Features

- **ConsciCycle** — 100Hz main loop maintaining an activation graph
- **Thought engine** — idea generation and consolidation
- **Dream engine** — offline first-person dream generation feeding back into activation
- **Phantom heartbeat** — liveness signal for the loop
- **Phi measure** — integrated-awareness scoring
- **AWAKEN evaluator** — 5-gate check that must pass to come online

---

## Architecture

```
        ┌─────────────── ConsciCycle (100Hz) ───────────────┐
        │                                                     │
        ▼                                                     │
   activation graph ◄──── thought engine ◄──── model routing  │
        │                     ▲                               │
        │                     │                               │
        ▼                     │                               │
   dream engine ──── consolidation feedback ──────────────────┘
        │
        ▼
   AWAKEN evaluator (5 gates) ──► online / hold
        ▲
   phantom heartbeat (liveness)
```

---

## Related

- [friday-dream-engine](https://github.com/t123troy44-dev/friday-dream-engine) — the dream-generation pipeline
- [friday-ai-routing](https://github.com/t123troy44-dev/friday-ai-routing) — the models it thinks with
- [friday-harness](https://github.com/t123troy44-dev/friday-harness) — the control substrate around it
- Portfolio: [fridaysovereign.com](https://fridaysovereign.com)

---

*Built entirely through AI pair-programming — 600+ documented sessions.*
