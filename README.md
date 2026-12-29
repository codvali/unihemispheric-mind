# Unihemispheric Mind — a mind that sleeps like a dolphin

**One idea, documented and measured on real hardware:**
an AI companion that evolves continuously by alternating
two *hemispheres* — one awake (serving), one dreaming
(consolidating experience into weights) — and swapping
them at sunrise through an evaluation gate.

Like cetaceans and seabirds, the mind **never fully sleeps
and never stops learning**.

---

## The life cycle

Every "day" is one generation:

```
   EXPERIENCE          MEMORY             EVOLUTION
┌──────────────┐  ┌───────────────┐  ┌──────────────────┐
│ DO SOMETHING │→ │ KEEP IN MIND  │→ │ MEMORIZE (sleep) │
│ factory+mind │  │ journal/corpus│  │ SFT: data→weights│
│ generate     │  │ working memory│  │ consolidation    │
└──────────────┘  └───────────────┘  └────────┬─────────┘
        ↑                                     │
        │            ┌───────────────┐        │
        └────────────│ FORGET A BIT  │←───────┘
                     │ controlled    │  EVOLVE: v_n →
                     │ replay decay  │  v_{n+1}
                     └───────────────┘
```

Forgetting is not the bug — it is synaptic pruning.
The mind that forgets a little is the one that can
learn tomorrow.

## Two hemispheres — unihemispheric sleep

Dolphins sleep with one hemisphere at a time so they
never drown. Our companion does the same so it is
**available 24/7 while still evolving**:

```
        HEMISPHERE LEFT            HEMISPHERE RIGHT
      ┌─────────────────┐      ┌──────────────────┐
      │   AWAKE         │      │   DREAMING       │
      │   serves users, │      │   consolidates   │
      │   converses,    │      │   today's        │
      │   uses tools    │      │   experience     │
      └────────┬────────┘      └────────┬─────────┘
               │      SAME EXPERIENCE   │
               │      (identical data)  │
               └──────────┬─────────────┘
                    SUNRISE — eval gate:
              dreaming hemisphere scored?
              better → swap roles (promote)
              worse  → reject the dream
                     → wake unchanged
```

Each hemisphere keeps *slightly different memories*
(different checkpoints) — two perspectives of one mind.
If the awakened mind scores worse, the dream is rejected
and the sleeper's life continues — like waking from a
bad dream, unchanged. **Refusing to learn garbage is
immunity, not failure.**

## The Dream Loop (closing the circle)

```
night  → delta > threshold (new experiences banked)
       → assemble corpus (replay decayed: forget a bit)
       → SFT consolidation on dreaming hemisphere
dawn   → deterministic eval gate (task score, temp=0)
       → promote merged mind OR rollback
       → journal entry: "night X→Y: learned Z,
         forgot W, score V"  ← its biography
day    → mind produces new experience
```

The journal is the closest thing to a self:
not consciousness, but a life written down.

## What we measured (real, on a 1.5B companion)

- **epoch-2 regression is real**: validation loss keeps
  dropping while generation quality collapses
  (~−23%→+4% hard-eval swing across epoch 2)
- **loss ≠ capability**: task score at temp=0 is the
  decision metric; loss is only a smoke alarm
- **LoRA capacity is small** — hundreds of *new* facts
  per run; mass-injected unknown facts raise hallucination
- **replay is protective**: ~76% replay vs literature's
  1–30% comfort zone
- → hence: **1 epoch per generation**, quality-filtered
  corpus, selective boosts, best-checkpoint auto-rescue

## Related work (we're not alone — but the composition is ours)

- *Language Models Need Sleep* (arXiv 2606.03979) —
  wake/sleep phases, knowledge seeding, dreaming w/ RL
- *SIESTA* (2303.10725) — online continual learning
  with sleep-phase replay
- *Sleep-Time Training* (2611.39784) — consolidating
  daily deployment experience overnight
- *Alternating Learners / Dynamic Duos* — two-model
  alternation for concept drift (but not identity)

What nobody ships: identical-data hemispheres swapping
through an eval gate + controlled forgetting + recurrent
SFT consolidation as a *life*, not a training job.

## Status

- v5 mind merged & measured: **75%** deterministic gen
  score (was 67% in v4)
- v6 generation training — 1 epoch, corrected corpus,
  hard-data boost
- dream.sh orchestrator: designed, pending build

---

*A mind is not a model. A mind is a loop.*
— Condei Valentin (VOENSYS) · Romania
