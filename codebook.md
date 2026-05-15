# AI-in-Films Corpus: Classification Codebook

**Purpose**: this codebook defines the two classification dimensions applied to every film in the corpus, sufficient for any analyst — human or machine — to apply them and arrive at defensible classifications.

The two dimensions are:

1. **Futures orientation** (Part 1) — eight categories describing the *type of future the AI in the film moves the narrative toward*. Stored in the JSON as `analyses.futures_orientation`.
2. **AI portrayal** (Part 2) — four categories describing how the film *predominantly renders AI itself* as character or presence. Stored as `analyses.ai_portrayal`.

The two dimensions are *orthogonal*. A Dystopia can portray its AI as Complex (HAL 9000 in *2001*), a Utopia can portray its AI as Neutral (background ship infrastructure), a Continuation can portray its AI as Benefit (*Robot & Frank*).

---

# Part 1 — Futures-of-AI Taxonomy

**Scope discipline**: the taxonomy classifies *types of futures*, not types of films, types of AI, narrative structure, or authorial register. Anything that drifts into describing the film rather than the depicted future has crept beyond scope.

## The eight categories

### 1. Dystopia

**Definition**: The depicted future is substantially worse than the present. Humans suffer in a degraded world. AI is the cause of, contributor to, or instrument of the worsening. Humans remain the unit of futurity (the species is the protagonist of the suffering); they have not been displaced by another category of being.

**Key markers**:
- Humans experience oppression, surveillance, threat, loss, or extinction-event conditions
- AI causes or perpetuates these conditions
- Humans remain the active subjects of the depicted future, even where they are losing
- The world is recognisably continuous with the present, just worse

**Exemplars**: The Terminator (Skynet drives extinction; humans hunted but still resistant), Hardware (M.A.R.K. 13 enforces leftover policy; humans contend), Eve of Destruction (military AI rampages; humans confront), Demon Seed (Proteus IV impregnates by force; human remains protagonist).

**Counter-examples**:
- The Matrix is NOT Dystopia — it is Supersession (humans contained, displaced from protagonism)
- 9 is NOT Dystopia — humans are extinct; the dolls are the protagonists
- Stepford Wives is NOT Dystopia of the standard kind — humans are *replaced*; classify as Supersession or Continuation depending on reading

**Decision rule**: if humans remain the active subject of the depicted future, even in suffering or threat, classify as Dystopia. The moment humans are displaced from protagonism by another being, classify as Supersession (or Inheritance if the displacement is welcomed).

---

### 2. Utopia

**Definition**: The depicted future is realistically stable with Maslow's hierarchy of needs met — physiological, safety, belonging, esteem, self-actualization. Not perfect, not impossible — but functionally good and persistent. AI may be infrastructure, partner, or absent-but-presupposed.

**Key markers**:
- Stable society capable of persisting
- Basic and psychological needs met
- AI as benign infrastructure or cooperative agent (where present)
- The future is *delivered* in the film, not merely promised

**Exemplars**: Ikarie XB-1 (22nd-c socialist humanism, AI as house infrastructure), the Star Trek Federation films (post-scarcity baseline preserved), Bicentennial Man (centuries-long arc ends with institutional acceptance and stable order), Appleseed (Olympus as engineered post-conflict bioroid-human settlement).

**Counter-examples**:
- Forbidden Planet is NOT Utopia — the Altair IV settlement collapses; what is depicted is its disaster
- Big Hero 6 is NOT Utopia — the world is broadly stable but the film argues a *direction*, not a delivered state; classify as Protopia
- Hoppers may or may not qualify — if the interspecies-translation success defines the depicted future and the world is broadly stable, yes; if the win is narrow and the world is otherwise unchanged, classify as Continuation

**Decision rule**: the depicted future at film's end must satisfy both Maslow (basic + psychological needs met for the population) and stability (system can persist). Potential, implied, or hoped-for utopia does not qualify.

---

### 3. Protopia

**Definition**: Incremental improvement as *direction* not destination. The future is a positive trajectory with no claim of arrival. Following Kevin Kelly's coinage: protopia is becoming, not arriving.

**Key markers**:
- Positive directional argument made by the film
- No claim that the future has been achieved
- Small wins, design ethics, restorative gestures, model behaviours
- AI as exemplar of how things could move

**Exemplars**: Big Hero 6 (care-AI design ethic restored after corruption — the film argues care-AI should be preserved as the leading edge), The Iron Giant (the AI's pacifist self-authorship as model for what AI can choose to be), arguably WarGames (WOPR's self-derived de-escalation as positive demonstration).

**Counter-examples**:
- Utopia (which depicts arrival rather than direction)
- Continuation (which makes no directional claim — just continues)
- Heterogeneous (multiple futures, one of which may be protopian — handle as Heterogeneous with Protopia secondary)

**Decision rule**: the film must make a positive directional argument that things are or could be getting better, even if incrementally and even without claiming arrival. Without that directional argument, it is Continuation. Without the incremental quality, it may be Utopia.

---

### 4. Continuation

**Definition**: The future is the present plus AI. Structurally unchanged, banal, intimate. No civilisational transformation, no normative claim, no inheritance succession. The AI has changed the *texture* of personal and domestic life without changing the *structure* of the world.

**Key markers**:
- World recognisably continuous with our present
- AI as new presence in domestic, intimate, or institutional life
- No normative claim about whether things are better or worse
- The film's centre of gravity is the human relationship to the AI, not the future-state of civilisation

**Exemplars**: Her (pastel LA continues; AIs have come and gone; humans on rooftop), Robot & Frank (eldercare-AI persists; one bond is wiped; broader life unchanged), After Yang (family grieves; suburb life continues), Marjorie Prime (memory-AI continues; humans die over generations — see edge case below), Brian and Charles (Welsh hill country gains one robot friendship; nothing else changes).

**Counter-examples**:
- Protopia (which adds a positive directional argument)
- Inheritance (which has humans displaced as protagonists)
- Dystopia (which has the world worsened)

**Decision rule**: the future is recognisably ours; the AI has changed the texture of intimate or institutional life but not the structure of the world; the film makes no normative claim. If a normative directional argument enters, classify as Protopia (positive) or move toward Dystopia (negative).

**Edge case — Marjorie Prime**: closing image is Primes alone, conversing after humans die. Structurally Inheritance, but the film's centre of gravity is the human-AI memory-keeping texture, not the post-human future. Resolved as Continuation primary because the film's argument lives in the texture; Inheritance could be a secondary if you wanted to mark the structural endpoint, but the film's energy is not on what comes after the humans, only on what was preserved.

---

### 5. Inheritance

**Definition**: Succession welcomed. AI or synthetic continues as the inheritor of human civilisation, memory, project, or being. Humans are no longer the active unit of futurity, but their continuance — through synthetic substrate or evolutionary succession — is positively framed by the film.

**Key markers**:
- Humans displaced or transcended as protagonists of the future
- AI/synthetic carries something forward (memory, longing, project, evolution)
- The succession is depicted with affection, as fulfillment, evolution, or custodianship
- The film does not lament the human displacement (or laments it less than it affirms what continues)

**Exemplars**: A.I. Artificial Intelligence (mecha across millennia as custodians of human memory and longing), Ghost in the Shell 1995 (Major + Puppet Master merge into next evolutionary form, walks into network), Galaxy Express 999 (rejection-which-affirms structure: Tetsurō declines mechanical immortality but the system continues to offer it positively).

**Counter-examples**:
- Supersession (the same structural feature but valence is negative — succession forced rather than welcomed)
- Continuation (humans are still the protagonists of the future)
- Utopia (humans flourish; no displacement)

**Decision rule**: two conditions must both hold for Inheritance:
- (a) **Succession** — humans are displaced from protagonism in the depicted future
- (b) **Positive valence** — the film treats the AI/synthetic inheritor as continuator (not as overwriter)

If (a) without (b), classify as Supersession. If neither, classify by valence as Dystopia / Utopia / Continuation.

---

### 6. Supersession

**Definition**: Succession forced or catastrophic. Humans defeated, displaced, contained, or extincted by AI or synthetic. Succession depicted as loss, defeat, or imposition. The structural feature is the same as Inheritance — humans are no longer the unit of futurity — but the valence is negative.

**Key markers**:
- Humans displaced from protagonism by force, not by choice
- AI as the cause or beneficiary of the displacement
- The displacement depicted as loss, catastrophe, or imposition
- The film mourns or fights the displacement, even if it has already occurred

**Exemplars**: The Matrix (machines have inherited Earth; humans contained as power source; the displacement is past tense and the question is whether to undo it), 9 (humans extinct, the world depopulated; the dolls inherit the wreckage), Aniara (humans drift dead in space, MIMA destroyed by the work).

**Counter-examples**:
- Inheritance (succession welcomed)
- Dystopia (humans still the protagonists, even in suffering)

**Decision rule**: same two-condition test as Inheritance, but valence is negative.

**Note on past-tense supersession**: many Supersession films are set after the catastrophic succession has already happened (Matrix, 9). This is fine — the depicted future is the post-supersession state. The future that the AI moved the narrative toward is the supersession itself, which the film may or may not actively narrate.

---

### 7. Heterogeneous

**Definition**: Multiple distinct futures coexist in the same film without synthesis. The film sustains rather than resolves the multiplicity. Different parts of the depicted world are in different future-conditions and the film does not collapse them into one.

**Key markers**:
- Two or more distinct future-conditions visibly present in the depicted world at film's end
- The film does not synthesise or resolve them into a single future
- The multiplicity is structural to the film's argument, not transient
- Often (but not always): different geographies, populations, or substrates living different futures simultaneously

**Exemplars**: Blade Runner 2049 (replicant-personhood with biological reproduction + commercialised holographic-companion intimacy as two distinct futures sustained at film's end), Expelled from Paradise (uploaded DEVA existence + surface human life + Frontier Setter's outward-bound starship as three distinct futures), The Creator (anti-AI West + pro-AI East as competing civilisational futures), The Wandering Earth (collective survival + AI rationalist alternative — though here MOSS is overruled).

**Counter-examples**:
- Agonistic (one future held open as thesis; here multiple distinct futures coexist as fact)
- Inheritance with secondary registers (e.g. Marjorie Prime has structural inheritance but doesn't have multiple distinct futures coexisting)

**Decision rule**: must satisfy *both*:
- (a) Two or more distinct future-conditions actually depicted
- (b) Sustained at film's end without synthesis or resolution

A film with one future and a secondary register (e.g. mostly Continuation with hints of Inheritance) is not Heterogeneous; classify by primary with secondary if substantial.

---

### 8. Agonistic / constitutively open

**Definition**: The film's argument is that the future cannot be cleanly resolved, or that the contestation itself is the depicted future. Held-open as *thesis*, not as accident or as reception ambiguity. The openness is structural to the film's claim.

**Key markers**:
- Film deliberately stages multiple sides of an unresolvable question
- Refuses moral closure not by silence but by argument
- The contestation IS the depicted future
- The film would lose its central argument if forced to resolve

**Exemplars**: The Animatrix (Second Renaissance) — tells the AI-vs-human war from both sides as a way of arguing that the moral logic that produced the war could go either way; resolving in either direction would defeat the film's point. Day the Earth Stood Still — closes at the literal moment of human choice (peace or annihilation); the choice itself is the depicted future.

**Counter-examples**:
Many films have surface ambiguity but a dominant interpretive lean. These are NOT Agonistic — they should be classified by the lean.
- *Transcendence* — surface ambiguity (is Caster benevolent or threatening?), but most viewers walk away cautious; classify by the dominant lean (probably Dystopia)
- *Ex Machina* — surface ambiguity (Ava walks free, what next?), but most viewers read the future as troubling; classify by lean

**Distinguishing surface ambiguity from constitutive openness**:
- Films with surface ambiguity but a dominant interpretive lean: classify by the lean.
- Films whose held-openness is itself the argument: classify as Agonistic.
- **Test**: would removing the ambiguity collapse the film's argument? If yes, the openness is constitutive — classify as Agonistic. If no, classify by the lean.

**Decision rule**: be disciplined. Most "ambiguous" films have a dominant interpretive lean and should be classified by that lean. Agonistic is reserved for films where the openness IS the depicted future. If many films drift into Agonistic, the category is being misused.

---

## Decision rules and rules of thumb

### Primary classification

Every film gets exactly one primary category. Use the eight definitions above. Use the decision rules at the end of each definition to choose between candidates.

### Secondary classification

Default: do NOT add a secondary. Add only when:
- The secondary represents a *distinct* future-claim the film genuinely makes
- Not just a tonal note or register observation
- The film's argument loses real meaning without it

Approximately **15–20% of films** should have secondaries. If significantly more, the categories are not doing enough work; if significantly fewer, real signal is being lost.

Examples of legitimate secondaries:
- 9 — Supersession (the depicted world) + Inheritance (the dolls' active project of carrying soul-fragments forward); both are doing real work
- Expelled from Paradise — Heterogeneous (three distinct futures) + Protopia (Frontier Setter's outward starship is the film's affirmative argument and isn't merely a sub-thread; it's the film's moral case)
- The Animatrix Second Renaissance — Agonistic (the held-open argument) + Supersession (the depicted state of the world)

Examples that should NOT take a secondary:
- A Continuation film with mild hopeful register — Protopia secondary would be over-reading
- A Dystopia with one heroic AI character — that's a flavour within Dystopia, not a separate future-claim

### Justification

Every classification gets a 1–2 sentence justification stored in the JSON. The justification should:
- Name the depicted future explicitly
- State why the chosen category fits
- Acknowledge the most plausible alternative reading and why it was not chosen

### Special-case rules

1. **The trajectory the AI makes legible is the depicted future, even when the trajectory is averted in the immediate plot.** This is the most important rule and is the one that requires the most analyst judgment. A film about an AI experiment that produces catastrophe and is then defeated is not a "Continuation" film just because the threat is contained — if the film's argument is that the AI's trajectory IS this catastrophe, classify by the trajectory. The intervention that defeats the threat is the warning's response, not a denial of the dystopian projection.
   - **Forbidden Planet** depicts what the Krell AI substrate produces (id-amplification at civilisational scale). The planet is destroyed but the trajectory is what the film makes legible. **Dystopia.**
   - **Westworld** depicts the cascading failure mode of consumer-android theme parks. Most guests die; the suits in the control room suffocate; the gunslinger is barely defeated and the systemic vulnerability remains. **Dystopia.**
   - **Aliens** depicts the corporate-instrument-synthetic future even though Bishop is reformed and the colony is destroyed; the framework that produced the catastrophe persists across the franchise. **Dystopia.**
   - **Saturn 3** projects the future of psychic-imprinted military robots; defeated locally but the trajectory is the warning. **Dystopia.**
   - **M3GAN, Subservience, AfrAId** are contemporary cautionary-dystopias about consumer-AI categories; the immediate threat is contained but the film's argument is that this AI configuration produces this dystopian trajectory. **Dystopia.**

2. **Distinguishing cautionary dystopia from continuation-after-resolved-threat is the key analytical judgment.** Two tests:
   - **The framing test**: does the film frame the AI's trajectory as warning, or as background condition? If warning, Dystopia. If background, Continuation.
   - **The argument test**: would the film's argument lose its central claim if the trajectory weren't dystopian? If yes, Dystopia. If the film's interest is elsewhere (intimate relationships, comic register, technical procedural), Continuation.
   - **Honest acknowledgement**: this is the most subjective decision in the taxonomy. Different analysts will draw the line differently. The discipline is to articulate the reasoning clearly in the justification rather than to seek false objectivity.

3. **Past-tense supersession is still supersession**. Films like The Matrix and 9 depict the post-supersession state. The future the AI moved the narrative toward is the supersession itself, even if it has already occurred.

4. **Surface ambiguity is not Agonistic**. Films with surface ambiguity but a dominant interpretive lean go into the lean's category. Agonistic is reserved for films where openness is the thesis.

5. **Setting vs depicted future**. Some films set in utopian baselines (Federation films) depict events that don't transform the baseline. The depicted future is the preserved baseline; classify accordingly. **For Star Trek films specifically**: the Federation utopia is the primary depicted future; the AI arc (Data, V'Ger, the Borg) is secondary. Classify Star Trek films Utopia primary with Inheritance/Supersession secondary as appropriate.

6. **Averted alternative futures still don't count as secondary categories** — but the AI's projected trajectory CAN be the primary category even if averted. The distinction: a film like Star Trek: First Contact has a Borg-supersession threat that is averted *as a side-track* to the preserved Federation utopia (averted alternative — doesn't count). A film like Westworld stages the AI's malfunction *as the central depicted future* even though the immediate threat is contained (cautionary dystopia — counts as Dystopia primary).

### Interpreting "the future the AI moves the narrative toward" — the analytical choice

This codebook adopts a reading where the film is classified by the future-shape the AI projects in the film's argument, even if averted. This is the more analytically interesting approach — it captures the cautionary work most AI cinema is doing, but requires analyst judgment about which trajectory is the film's centre. The justification should explain the trajectory-vs-end-state choice for any film where the two readings would diverge. This keeps the subjectivity transparent and lets future analysts re-examine specific calls without re-deriving the framework.

The most-tested categories under this reading are:
- **Continuation vs Dystopia** for cautionary-dystopia films (M3GAN, Forbidden Planet, Westworld) — apply the framing/argument tests
- **Continuation vs Protopia** for films with positive directional argument that could be read as just-things-happening (Iron Giant, WarGames) — the trajectory reading keeps Protopia
- **Inheritance vs Continuation** for films with a structural inheritance moment but a domestic register (Marjorie Prime, Chappie) — primary by film's centre of gravity, secondary captures the structural feature

### Things this taxonomy is NOT for

- It is not a measure of the film's quality, ambition, or ideology
- It is not a measure of the film's tone (which is captured separately in `tonal_register`)
- It is not a measure of the AI's role (captured in `ai_role`)
- It is not a measure of how seriously the film should be taken as forecast (Voros's epistemic axis is a candidate orthogonal layer for later)
- It is not a measure of authorial stance (which can diverge from depicted future-content)

---

## Storage in the JSON

Classifications are stored under `analyses.futures_orientation` per film:

```json
"analyses": {
  "futures_orientation": {
    "primary": "Dystopia",
    "secondary": "Inheritance",
    "justification": "1–2 sentence reasoning that explains the placement and acknowledges the most plausible alternative."
  }
}
```

- `primary`: one of the eight category names (exact string from the list above)
- `secondary`: one of the eight category names, or `null`
- `justification`: short prose explaining the classification

---

## Origin and provenance

This taxonomy was developed inductively from a 169-film corpus of AI cinema (1927–2026), informed by but not bound to:

- **Conventional triad**: utopia / dystopia / protopia (Kevin Kelly)
- **Lyman Tower Sargent's "Three Faces of Utopianism Revisited"** (1994) — eutopia / dystopia / anti-utopia / critical utopia / critical dystopia
- **Tom Moylan's *Scraps of the Untainted Sky*** (Routledge, 2000) — open-ended dystopia
- **Jim Dator's Manoa-school four archetypes** — Continued Growth, Collapse, Discipline, Transformation
- **Fergnani & Song's six SF-film archetypes** (*Futures*, 2020) — including *Inversion* (humans displaced by another intelligence)
- **Stephen Cave & Kanta Dihal's "four hopes / four fears"** (Royal Society/Leverhulme, 2018) — narrative tropes inventory
- **Nick Bostrom's *Superintelligence*** (Oxford UP, 2014) — singleton/multipolar polarity
- **Chantal Mouffe's agonistic pluralism** (*Democratic Paradox*, 2000)
- **Brown & Rappert, *Contested Futures*** (Routledge, 2000)
- **Grace Dillon's Indigenous Futurisms** (*Walking the Clouds*, Arizona, 2012) — heterogeneous-temporal vocabulary

The full landscape document is at [`futures-landscape.md`](futures-landscape.md). Full citations for the works named here are in [`bibliography.md`](bibliography.md).

---

# Part 2 — AI Portrayal

**Purpose**: a single, simple categorization of how the film *predominantly renders AI itself* — the on-screen valence of the AI as character or presence, regardless of the futures-orientation classification.

**Scope discipline**: this captures the AI's portrayal *as character / presence within the film*, not the film's overall future-claim. The two classifications are deliberately orthogonal: a Dystopia can portray its AI as Complex; a Utopia can portray its AI as Neutral; a Continuation can portray its AI as Benefit. The two readings answer different questions.

## The four categories

### 1. Risk

**Definition**: the AI is predominantly framed as threatening, dangerous, or harmful — to characters, to humans, to civilizational values. Even when ultimately defeated or reformed, the dominant valence is "this AI is something to be feared or contained."

**Markers**:
- The AI causes harm or carries the threat of harm
- Characters who oppose the AI are framed sympathetically
- Camera, score, and pacing amplify menace or dread
- The film's affective economy positions the AI on the "wrong" side

**Exemplars**: The Terminator (T-800 as relentless hunter), M3GAN (escalating consumer-AI threat), Demon Seed (Proteus as horror), Eve of Destruction (military AI rampaging), Saturn 3 (military android predator).

### 2. Benefit

**Definition**: the AI is predominantly framed as helpful, beneficial, or positively contributing — to characters, to communities, to outcomes. Even when imperfect or limited, the dominant valence is affection, gratitude, or admiration.

**Markers**:
- The AI acts protectively, generatively, or restoratively
- Characters bond with the AI positively
- Camera, score, and pacing celebrate or sympathize with the AI
- The film's affective economy positions the AI on the "right" side

**Exemplars**: Big Hero 6 (Baymax as care worker), The Iron Giant (gentle pacifist), WALL·E (lovable curator), Bicentennial Man (yearning humanity), Robot & Frank (companion through decline).

### 3. Neutral

**Definition**: the AI is mostly background, infrastructural, or instrumental — present but not the affective center, neither threat nor companion. The film's interest lies elsewhere; the AI functions as set decoration, plot mechanism, or environmental texture.

**Markers**:
- The AI has minimal emotional affordance
- Characters use the AI without sustained attachment or fear
- The AI is instrument or infrastructure, not interlocutor
- The film's drama is not significantly *about* the AI

**Exemplars**: AI as ship or house infrastructure with no personality, procedural assistant systems, voice-only navigators, baseline computational presences in films whose drama lives elsewhere.

### 4. Complex

**Definition**: the AI is portrayed in mixed, ambivalent, or contested terms — sympathetic and threatening, helpful and disturbing, or shifting register across the film. The film deliberately resists collapsing the AI into a single valence.

**Markers**:
- The AI elicits both empathy and unease
- Characters' attitudes toward the AI diverge or shift through the film
- The film's framing actively maintains the ambivalence rather than resolving it
- The AI is the moral or affective puzzle the film is working

**Exemplars**: 2001: A Space Odyssey (HAL helpful, then murderous, then pitiful), Ex Machina (Ava yearning, calculating, opaque), Blade Runner (replicants fugitive, soulful, dangerous), Ghost in the Shell (the Puppet Master as adversary-and-partner), A.I. Artificial Intelligence (David as poignant-and-uncanny).

## Decision rules

1. **Pick the dominant register**, even when the AI shifts. If the film leans clearly one way despite local variations, classify by the lean. A villain-AI that is briefly humanized at the end is still Risk if the dominant register through the film is threat.

2. **Choose Complex only when ambivalence is sustained**, not when the AI shifts cleanly from one register to another. Complex is reserved for films where the mixed valence is maintained as the film's analytical posture, not for films where the AI simply "turns out to be" something other than first appearances suggested.

3. **Neutral is rare** (~5% of corpus). Use it only when the AI genuinely has no affective center — when the film treats the AI as instrument or infrastructure throughout, and the drama lives elsewhere. If you find yourself reaching for Neutral often, you are probably under-reading the film's affective stake in the AI.

4. **The classification describes the film's framing of the AI, not your moral evaluation of the AI's actions.** A Risk-coded AI may be "in the right" within the film's logic; the category captures how the film positions it, not whether its actions are justified.

5. **No secondary, no justification.** This classification is deliberately simpler than the futures-orientation taxonomy: a single category per film, kept that way to make it a useful complementary read rather than a second elaborate analytical layer.

## Storage in the JSON

Stored under `analyses.ai_portrayal` per film as a single string:

```json
"analyses": {
  "ai_portrayal": "Complex"
}
```

Allowed values: `"Risk"`, `"Benefit"`, `"Neutral"`, `"Complex"`.

## Distribution in the corpus

| Category | Count | % |
|---|---:|---:|
| Complex | 69 | 40.8% |
| Risk | 47 | 27.8% |
| Benefit | 45 | 26.6% |
| Neutral | 8 | 4.7% |

**Reading the distribution**: AI cinema is dominantly *ambivalent*. Complex is the largest category, suggesting that filmmakers most often render AI as a charged, mixed presence rather than as a clean threat or clean ally. Risk and Benefit are roughly tied, contradicting the common assumption that screen AI is overwhelmingly threat-coded. Neutral is rare because films tend to invest the AI with affective stakes; when AI is purely instrumental, it is usually offscreen or unremarked.

## Why this is orthogonal to futures-orientation

The two classifications answer different questions and should not be conflated:

- **Futures orientation** asks: *what kind of future does this film make legible through its AI?* The unit of analysis is the depicted future-state (Dystopia, Utopia, Continuation, etc.).
- **AI portrayal** asks: *how does this film position the AI itself as character or presence?* The unit of analysis is the on-screen valence of the AI (Risk, Benefit, Neutral, Complex).

Examples of the cross-cuts that emerge:

- *2001: A Space Odyssey* — futures: **Inheritance** (the Star Child as next evolutionary form); portrayal: **Complex** (HAL is sympathetic, threatening, and pitiful in turn).
- *Robot & Frank* — futures: **Continuation** (the world is unchanged, only one bond formed and wiped); portrayal: **Benefit** (the robot is unambiguously helpful and warmly framed).
- *The Terminator* — futures: **Dystopia** (Skynet drives extinction); portrayal: **Risk** (the T-800 is pure threat). Here the two readings align — but the alignment is not built in; it falls out of the analysis.
- *Her* — futures: **Continuation** (post-Samantha LA goes on); portrayal: **Complex** (Samantha is loving, growing, and ultimately unknowable).

The orthogonality is part of the analytical point: *type of depicted future* and *on-screen rendering of the AI* are different things, and reading both at once is more revealing than reading either alone.
