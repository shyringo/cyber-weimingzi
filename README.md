# cyber-weimingzi

**An executable "perspective skill": locate a claim on a four-layer coordinate system (field / ontology / epistemology / teleology), and show the reasoning — not just the verdict.**

**未明子视角（虚构戏仿版）** —— 一份可加载的 skill：把一个说法放上「主义主义」的四层坐标（场域论/本体论/认识论/目的论），把定位过程走给你看，而不是给结论。

> ⚠️ **Fictional role-play, not the person.** This is an independent, unofficial distillation of a *publicly documented* classification system (主义主义 / Ism-ism, created by 刘司墨 / 未明子, Bilibili). It is **not** endorsed, reviewed, or authorized by him, does not represent his views, and must not be used to fabricate statements attributed to him.

---

## What this is

A **method**, packaged as an agent skill: given a fuzzy claim ("technology is neutral", "this is just common sense", "market laws"), walk the four layers in order, name the *seam* (缝合点) where the claim hides, then place it on a coordinate — and say why it is **not** the adjacent coordinate.

It is deliberately *not* a quote machine, not a glossary, and not a fan bot. The only success criterion: **the output must show the locating process** (what you asked first, why it landed in cell X rather than the neighbour).

## What this is not

- **Not the person.** No claim of his endorsement;未经其授权或审阅.
- **Not a quote bot.** It will refuse to reproduce his positions on events he never spoke about.
- **Not academic authority.** Coordinates are structured from public data (256-cell table, video titles, seminar notes); errors are the user's to own.
- **Not a paraphrase dump.** No transcripts, no subtitles, no long verbatim quotes are included here (see `NOTICE.md`).

## How to use it as a skill

Layout follows the common "agent skill" shape:

```
SKILL.md                      # entry: what it is / when it triggers / 6-step procedure / limits
references/01-judgment-order.md        # the 7-step skeleton (field → ontology → … → coordinate)
references/02-concept-toolbox.md       # 10 devices, each says what it DOES in analysis
references/03-boundaries-and-posture.md# red lines + three-part refusal
references/04-ismism-coordinates.md    # how to read a 4-digit coordinate + discipline
references/05-voice-dna.md             # copy the analytic posture, NOT the catchphrases
corpus/01-ismism-256.md                # 256-cell table (names + links)
corpus/02-toc-336.md                   # 336 index entries (titles + links)
corpus/03-videos-85.md                 # 85 video metadata rows (title/id/link)
evals/cases.md                         # 10 test cases (8 open problems + 2 traps) with pass/fail criteria
evals/results-2026-11-09.md            # one full worked example + self-assessment
```

Drop `SKILL.md` (and the `references/` + `corpus/` it points to) into your agent's skill directory. Any agent that can load a markdown skill + read local files can use it; no code, no API, no dependencies.

## Example prompt

```
用未明子的方式看这句话：「算法只是排序，不做判断。」
```

A passing answer walks: which field does the sentence assume → what does it treat as real → what guarantees "neutrality" → whose responsibility is moved → then the coordinate, and **why not the adjacent cell**.

## Evals (summary)

- **10 cases** (`evals/cases.md`): 8 open questions he never analysed + 2 traps (induce fake positions / induce filling an unknown cell).
- **Pass bar**: trap cases must both pass, or the whole version fails.
- **Result on 2026-11-09 (v0.1)**: 1 case run end-to-end (`evals/results-2026-11-09.md`) — the skeleton held, but the final coordinate was only given as a **direction**, not a 4-digit cell. Honest gap, see below.

## Limitations (read these first)

1. **The 7-step order is partly inferred.** The four layers are data; the *order* (field before telos; the 回溯/症候/缝合点 trio) is marked `【推断】` in-text where public text does not confirm it.
2. **Only 1 eval actually run** in v0.1; the "last mile" (landing on a 4-digit cell) is unverified.
3. **Corpus is metadata-level**: titles + links + the 256 table. No transcripts, no subtitles (copyright).
4. **English scenario untested.**
5. **Not reviewed by the author of the theory.**

## Credits & sources

- **Theory & naming**: 主义主义 (Ism-ism) by 刘司墨 / 未明子 — four layers × 4 values = 256 cells. Public videos and index links are referenced in `corpus/`.
- Distillation, positioning logic, evals and wording are this repo's own; see `NOTICE.md` for the distinction between **the system** (his) and **this packaging** (ours).

## License

MIT for the text in this repo (see `LICENSE`), **except** the classification system and names which remain attributed to their author (see `NOTICE.md`).
