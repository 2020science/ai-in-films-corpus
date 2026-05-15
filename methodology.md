# Methodology

This document describes how the AI-in-Films Corpus was constructed, classified, and audited. It is intended to be sufficient for another analyst to understand the work, replicate the process if desired, and form their own view of the corpus's strengths and limits.

IMPORTANT: This was developed through a Claude Code project under the direction of Andrew Maynard. Maynard was responsible for the initial questions, scoping, setting of boundaries, refining criteria for annotation, ensuring informed iteration of search and analysis etc.

Research and analysis was iteratively conducted by Claude Code (Opus 4.7 Max) under Maynard's direction, review, and revision.

## Scope and inclusion criteria

The corpus is restricted to **feature-length narrative films** in which **artificial intelligence is a primary plot driver or central character**. The boundaries:

**Included**:
- Theatrical or direct-to-video feature films, any country of origin, any language, any era (1927 onward — the cutoff is at the front, not the back).
- Films where the AI is causally central to the plot, the moral argument, or the depicted world. The AI need not be the protagonist; it must matter.
- Animated features as well as live action.

**Excluded**:
- Television series, miniseries, anthology episodes, web series.
- Short films (under feature length by standard convention — typically <40 minutes).
- Documentaries (the corpus is about narrative imagination, not journalism).
- Novels, comics, video games, podcasts, and any other non-film media.
- Films where AI is decorative background — a self-driving car in one scene, a voice assistant briefly heard, a smart device used by a character but not consequential to the plot.
- Films where the "AI" is, on inspection, a non-AI technology — a remote-controlled robot operated by a human pilot is not AI, even if it appears in genre marketing alongside AI films.

What counts as "artificial intelligence" is read inclusively across the history of the medium: cinema's "AI" has at various points meant a humanoid robot (Metropolis, Westworld 1973), a disembodied talking computer (HAL 9000, WOPR), a network presence (Skynet, Samantha), an embodied android indistinguishable from a human (Blade Runner replicants, Ex Machina's Ava), an upload (Transcendence), a hybrid (Ghost in the Shell), or a swarm (the Animatrix machines). The corpus accepts the historical breadth rather than imposing a contemporary technical definition.

## Sources

The corpus was assembled from multiple overlapping sources, with no single source treated as authoritative:

- **Wikipedia's "List of artificial intelligence films"** as a starting cross-check.
- **AFI, BFI, IMDb, Letterboxd, Rotten Tomatoes** lists tagged for AI / robots / artificial intelligence.
- **Genre encyclopedias and critical surveys**: Telotte, *A Distant Technology*; Telotte, *Replications*; the Cave/Dihal "AI Narratives" anthology; Vint, *Science Fiction*; Sobchack, *Screening Space*; Bukatman, *Terminal Identity*; among others used to identify films that recur in AI-cinema scholarship.
- **Regional and national cinema surveys** (Soviet/Russian SF cinema, Japanese SF anime feature canon, Chinese SF cinema, European arthouse SF, Latin American SF) used to identify non-Anglophone titles.
- **Festival listings and critic lists** for recent and contemporary releases.
- **Direct viewing** and synopsis verification for any title where source material was thin or where the AI premise was ambiguous.

The aim was breadth — particularly international breadth — without sacrificing the inclusion criteria. Many titles were considered and excluded; the working principle was "if it doesn't pass the AI-as-primary-driver test, leave it out, even if it's borderline canonical."

Full citations for the named works in this section, and for the scholarship that informed the taxonomy, are in [`bibliography.md`](bibliography.md).

## Stages of construction

Construction proceeded in stages, each requiring sign-off before moving forward:

1. **Pilot stage** — initial schema design and a small (~20-film) seed to test the field structure and inclusion logic.
2. **Anglophone passes** — comprehensive sweep of US, UK, Canadian, Australian, and Irish AI cinema.
3. **International passes** — sweeps for European cinema (French, German, Italian, Spanish, Polish, Czech, Soviet/Russian, Scandinavian), East Asian cinema (Japanese, Chinese, Korean), South Asian cinema (Indian), Latin American cinema (Mexican, Brazilian, Argentine), and other regions.
4. **Cross-check** — comparison against multiple external lists to identify gaps; targeted additions where coverage was thin.
5. **Field enrichment** — addition of analytical fields (`depicted_world`, `resolution`, `tonal_register`, `critical_context`) to all entries to support the downstream taxonomy work.
6. **Citation audit** — see below.
7. **Taxonomy development and application** — see below.

The final corpus contains **169 films across 31 countries and 21 languages, spanning 1927 to 2026**.

## Citation audit

The `critical_context` field — which points at relevant scholarship for each film — was the highest-stakes field for accuracy. AI-assisted drafting of bibliographic detail produces a systematic failure mode: real scholars get paired with films they didn't actually write about, because their actual bibliographies are *adjacent* but not *identical* to the citation produced.

A multi-round audit was conducted:

- **Three sequential verification rounds** were run, each focusing on a different sample of the corpus.
- Roughly **46 entries (~27% of the corpus)** were corrected across the rounds.
- The fabrication rate for specific scholar-to-film attributions was approximately **50%** — half of all named-scholar attributions, on initial draft, paired the wrong scholar with a given film.
- Failure modes caught: real scholars cited on films they hadn't written about; fully fabricated scholar names; misspelled first names; books cited that didn't actually cover the film named.

The discipline that emerged from the audit:

- Default to general field-level framings ("studied in [X-cinema] scholarship") rather than specific scholar-to-film attributions.
- Where a specific named scholar appears, the actual book or article should also appear; bare names without bibliographic detail are a risk pattern.
- Where uncertain, attribution was dropped in favor of a more general framing.

**The `critical_context` field is therefore a guide rather than a verified citation list.** Readers using it for scholarly purposes should consult the named sources directly.

## Taxonomy development

The futures-orientation taxonomy was developed inductively from the corpus rather than deductively from existing frameworks. The process:

1. **Pattern emergence**: a sustained reading of the corpus surfaced recurring "shapes" of future that AI films depict — not just utopia / dystopia / continuation, but also welcomed succession, forced succession, multiple coexisting modes, and structurally held-open contestation.
2. **Engagement with prior frameworks**: the emerging shapes were tested against, and refined through, engagement with the existing literature — Dator's archetypes, Fergnani & Song's SF film typology, Cave & Dihal's AI Narratives, Sargent and Moylan's utopia/dystopia critical extensions, Bostrom's polarities, Mouffe's agonistic pluralism, Indigenous Futurisms. The full intellectual landscape is documented in [`futures-landscape.md`](futures-landscape.md).
3. **Inductive synthesis**: an eight-category framework was finalized — Dystopia, Utopia (Maslow-bounded), Protopia, Continuation, Inheritance, Supersession, Heterogeneous, Agonistic — with definitions, key markers, exemplars, counter-examples, and decision rules. The full codebook is at [`codebook.md`](codebook.md).
4. **Application to the corpus**: every film was classified with a primary category (and where appropriate, a secondary), accompanied by a short justification stored in the JSON.

### Trajectory, not strict end-state

The taxonomy classifies films by the future-shape the AI projects in the film's argument, even when the immediate plot averts that future. The alternative — classifying by where things actually stand at film's end — would be cleaner and more inter-rater reliable, but would lose much of what AI cinema is doing analytically. A cautionary film where the AI threat is contained at the last minute is still showing a cautionary trajectory; the intervention that defeats the threat is the warning's response, not a denial of the projection.

The two key tests for ambiguous cases:

- *Framing test*: does the film frame the AI's trajectory as warning, or as background condition? If warning, classify by the warning.
- *Argument test*: would the film's argument lose its central claim if the trajectory weren't dystopian (or utopian, etc.)? If yes, classify by the trajectory.

The choice is documented in the codebook because it is the most consequential subjective decision in the framework. Readers who prefer a strict end-state reading can re-examine specific calls without re-deriving the framework.

## AI portrayal addition

After the futures-orientation taxonomy was applied, a complementary classification was added: how the film **predominantly renders AI itself** as character or presence — Risk, Benefit, Neutral, or Complex.

The two classifications are *orthogonal*: a Dystopia can portray its AI as Complex (HAL 9000), a Utopia as Neutral (background ship infrastructure), a Continuation as Benefit (Robot & Frank). The AI-portrayal classification is deliberately simpler than futures-orientation — a single category, no secondary, no justification — because the underlying judgment is more direct (it is about the film's framing of the AI, not about the future's structural shape).

Distribution in the corpus:

| Category | Count | % |
|---|---:|---:|
| Complex | 69 | 40.8% |
| Risk | 47 | 27.8% |
| Benefit | 45 | 26.6% |
| Neutral | 8 | 4.7% |

The dominance of Complex contradicts the common assumption that screen AI is overwhelmingly threat-coded; Risk and Benefit are roughly tied; Neutral is rare because films typically invest the AI with affective stakes.

## Limits and caveats

- **Coverage**: the corpus is broader than typical English-language lists but is not exhaustive. Particular gaps: African cinema, Middle Eastern cinema, Southeast Asian cinema beyond Japan/Korea/China, and recent direct-to-streaming releases that have not yet entered the cataloguing infrastructure.
- **Inclusion judgments**: "AI as primary plot driver" is a judgment call. Films at the boundary (a single AI character in an otherwise-non-AI film, or AI as one element among many in a busy SF setting) may be in or out depending on a defensible reading. The discipline was to include only films where removing the AI would substantively change what the film is *about*.
- **Classification subjectivity**: the futures-orientation taxonomy is interpretive — it relies on judgments about the trajectory each film makes legible, not on strict end-states. Different analysts will draw the line between cautionary Dystopia and post-resolution Continuation differently. The per-film justifications are intended to make these calls inspectable; the goal is transparency rather than false objectivity.
- **`critical_context` reliability**: as discussed above, this field should be treated as a guide rather than a verified citation list.
- **Translation and titles**: original-language titles are provided where known; transliteration follows common usage; a small number of regional titles may have variant romanizations elsewhere.
