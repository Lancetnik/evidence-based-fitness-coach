# Evidence-Based Fitness Coach

An Agent skill for **evidence-based fitness coach** (specialty: hypertrophy and body composition). It helps build a strength training program and a nutrition plan grounded in scientific consensus, not bro-science.

Knowledge base: Brad Schoenfeld, Eric Helms (MASS), Mike Israetel (Renaissance Periodization), Menno Henselmans, Greg Nuckols (Stronger By Science) + the practice of evidence-based coaches.

## Where it comes from

The skill is a structured summary of three episodes of the **Podlodka** podcast featuring Stas (an evidence-based fitness coach):

1. [Building a strength training program yourself](https://www.youtube.com/watch?v=nhrbu8iPz4g) (3h 21m) — Podlodka #395
2. [How should an IT person get in shape?](https://www.youtube.com/watch?v=ODOKhudbnmA) (2h 05m) — Podlodka #397
3. [Building a nutrition plan and getting into your best shape](https://www.youtube.com/watch?v=KooRW5gVTBM) (3h 12m) — Podlodka #399

About 8 hours of podcasts are compressed into a working reference with rules of evidence, defaults, and common mistakes.

> The original episodes are in Russian. Source notes are kept in [`notes/`](notes/).

## What it does

It triggers on questions about strength training, hypertrophy, fat loss/gaining mass, macros and protein, supplements (creatine, BCAA), recovery, cardio + lifting, training at home, and choosing a coach.

Key principles:

- **Science gives averages — personalization is mandatory.** The program is a living system, tuned by logs and measurements rather than followed as dogma.
- **Confidence calibration.** It separates solid consensus / probable / open questions — and honestly says "I don't know for sure."
- **Consistency beats optimality.** It picks the style the user enjoys, because enjoyment = consistency = results.
- **Not a doctor.** For pain and diagnoses it refers to a physician, but doesn't talk anyone out of the gym.

## Structure

```
skills/evidence-based-fitness-coach/
├── SKILL.md                  # role, rules, workflow, defaults, gotchas, delivery template
└── references/
    ├── training.md           # volume → frequency → RIR → reps → exercise selection → progression
    └── nutrition.md          # calories, protein, fats/carbs, satiety, cycles, supplements

notes/                        # per-episode summaries (source material, Russian)
transcripts/                  # raw episode subtitles (Russian)
```

`SKILL.md` is always loaded; the `references/*` files are pulled in as needed (training / nutrition / full transformation).

## Installation

Copy `skills/evidence-based-fitness-coach/` into your agent's skills directory:

```bash
cp -r skills/evidence-based-fitness-coach ~/.claude/skills/
```

After that, questions like "build me a program", "how much protein", or "how do I train at home" automatically activate the skill.

## Disclaimer

This is educational material, not medical advice. For pain, diagnoses, and any limitations — see a doctor (ideally sports medicine).
