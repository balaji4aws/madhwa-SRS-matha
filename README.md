# Madhwa — SRS Matha: the Beegamudre family tree

> This README is written to be read by a language model (or a new maintainer).
> It explains what the repository is, what each file contains, where the facts
> came from, and how far to trust them — so the data can be used without
> re-deriving it.

## Purpose

This repository holds an interactive, single-file family tree of the
**Beegamudre family** (Gouthama *gotra*) — the householder (*poorvashrama*)
family of **Sri Raghavendra Swamy** of Mantralaya — together with the book the
tree was built from. The goal is a careful, source-checked map of how the
people in this lineage are related, including which of them went on to hold the
seat (*peetha*) of the Sri Raghavendra Swamy Matha.

The organising idea is "everyone is connected to everyone": the chart makes the
blood lines, the marriages, and the guru–successor links visible in one place.

## What is in this repository

| File | What it is |
|------|------------|
| `index.html` | The family tree. A **single, self-contained** HTML file — all styles and scripts are inline, no external files, no build step, no internet needed. Open it in any browser. |
| `Gurucharite-English.pdf` | The primary source: *Gurucharithe — History of the Vedantic Throne founded by Jagadguru Sri Madhwacharya* (English edition), the Matha's own history of its lineage. |
| `README.md` | This file. |

## What the page shows

Every person is a **card**. Interactions:

- Click a card's **body** to expand its details (relationship, life notes, source).
- Use the **`+` / `−`** box on the left of a card to collapse or expand that
  branch of the tree.
- "Expand all levels" / "Collapse all levels" buttons control the whole tree.

Card colours (there is a legend on the page):

- **green** — Beegamudre bloodline (Gouthama gotra)
- **purple** — a spouse / someone married into the family
- **blue** — the **Huli family** (Harithasa gotra), who married into the
  Beegamudre family three times and taught its pontiffs
- **red** — a pontiff who held the seat but came from a *different* gotra
  (a disciple, not blood family)
- **dashed grey** — a generation the source book does **not** name (a known gap,
  shown honestly rather than invented)

A dark **`#N`** badge on a card is that person's position in the official
**Guru Parampara** (lineage of saints).

## Sources and provenance

1. **All family relationships and life details** come only from
   `Gurucharite-English.pdf`. Nothing about who-is-related-to-whom was invented;
   each card cites the chapter/section of the book it came from.
2. **The `#N` Guru Parampara numbers** come from the Matha's official site,
   `srsmatha.org/mathaguruparampare.php`. In that numbering:
   - Sri Hamsa (the first in the lineage) = **#1**
   - Sri Madhwacharya = **#16**
   - Sri Raghavendra Swamy = **#32**
   - the lineage continues to **#54** (Sri Suyatheendra) and the present head
     **#55 (Sri Subudhendra Teertharu)**.

## Key facts a reader should carry

- The Beegamudre family descends **Veena Krishna Bhatta → Kanakachala Bhatta →
  Thimmanna Bhatta**. Thimmanna Bhatta's three children split the family into
  two lines that both later held the seat:
  - **(A)** the elder brother **Gururajacharya**'s line, and
  - **(B)** **Sri Raghavendra's own** line, through his householder son
    **Lakshminarayana** (born before Raghavendra took renunciation).
- Because of branch (B), the **modern pontiffs are Sri Raghavendra's own blood
  descendants**.
- The Beegamudre (Gouthama gotra) and the **Huli family** (Harithasa gotra) are
  tied together by three marriages (Gangabai, Lakshmibai, Padmavathibai) — this
  is the main "everyone-connected" thread.
- Most pontiffs after Raghavendra came from this one family. The exceptions,
  shown separately, are **Sudharmendra** and **Suvidyendra** (Bharadwaja gotra)
  and **Suvratheendra** (Harithasa / Huli family).

## How much to trust it, and known limits

- The *Gurucharithe* is the Matha's **devotional history**. Miracle accounts and
  claims of earlier incarnations are reproduced **as the book states them**, not
  as independently verified historical fact. Treat them as what the tradition
  records.
- Where the book does not name a generation, the tree shows a **dashed "gap"
  node** instead of a guessed name (for example, the father of Yogeendra and
  Sooreendra; the generations between Dheerendra and Sujnanendra).
- One cross-check the data passes: the official parampara makes Suyameendra
  **#51**, and #51 − 15 = **36th** pontiff of the Matha counting from
  Madhwacharya — which matches the book's own statement that Suyameendra was the
  "36th peethadhipathi."
- **Suvidyendra** held the seat but is **absent** from the official parampara
  (he relinquished the position in 2004), so he carries no `#` number.
- The book contains many Sanskrit and Kannada verses in a legacy font that is
  not machine-readable; none of those verses are quoted in the page.
- Several men in the lineage **share names** across generations (two
  Gururajacharyas, several Lakshminarayanacharyas, Purushottamacharyas,
  Jayaramacharyas, Venkataraghavendracharyas). Each card's "relation" line says
  which person it is.

## Attribution

The *Gurucharithe* text and PDF are the work and property of the Sri Raghavendra
Swamy Matha and its publishing house. This repository is a personal,
non-commercial study aid that organises and cross-references that material; all
rights in the original book remain with its publisher.
