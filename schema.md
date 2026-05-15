# Schema: `corpus.json`

The corpus is a single JSON array. Each element is a film entry following the schema documented below.

```json
[
  {
    "id": "metropolis-1927",
    "imdb_id": "tt0017136",
    "title": "Metropolis",
    ...
  },
  ...
]
```

Every entry conforms to the same field set. Optional fields may be `null` or absent; required fields are always present. All free-text fields are UTF-8 and may contain non-ASCII characters (especially in original-language titles, director names, and synopses).

---

## Identification

### `id`
- **Type**: string (required)
- **Description**: stable slug identifier, lowercase ASCII with hyphens, suffixed with the release year. Used as the primary key.
- **Format**: `{kebab-case-title}-{year}`
- **Example**: `"metropolis-1927"`, `"blade-runner-2049-2017"`, `"ghost-in-the-shell-1995"`

### `imdb_id`
- **Type**: string (required where known; `null` for the few entries without an IMDb listing)
- **Description**: the IMDb title identifier (the `tt`-prefixed string from the URL). Provided for cross-referencing with IMDb, Letterboxd, and similar databases.
- **Format**: `tt[0-9]+`
- **Example**: `"tt0017136"`

### `title`
- **Type**: string (required)
- **Description**: the title most commonly used in English-language reference. For non-Anglophone films this may be the English release title, an established translation, or the original title where no English standard exists.
- **Example**: `"Metropolis"`, `"Ghost in the Shell"`, `"The Wandering Earth"`

### `original_title`
- **Type**: string (required; may equal `title` for Anglophone films)
- **Description**: the title in the film's original language, in its native script where appropriate. For Anglophone films, identical to `title`.
- **Example**: `"Metropolis"`, `"攻殻機動隊"`, `"流浪地球"`

---

## Production

### `year`
- **Type**: integer (required)
- **Description**: the year of the film's first theatrical or festival release. For films with delayed Western releases or split-region releases, the earliest release year is used.
- **Example**: `1927`, `2017`, `2026`

### `director`
- **Type**: array of strings (required, minimum length 1)
- **Description**: director(s), in the order credited. For co-directed or anthology features, all directors are listed.
- **Example**: `["Fritz Lang"]`, `["Lana Wachowski", "Lilly Wachowski"]`

### `country`
- **Type**: array of strings (required, minimum length 1)
- **Description**: country or countries of production, using common short-form English names. Co-productions list all major partner countries.
- **Example**: `["Germany"]`, `["Japan"]`, `["United States", "United Kingdom"]`

### `language`
- **Type**: array of strings (required, minimum length 1)
- **Description**: primary spoken or signed language(s) of the film. For silent films, the convention `"{Language} (silent)"` is used to indicate the intertitle language. Films with substantial multilingual content list each language.
- **Example**: `["English"]`, `["Japanese"]`, `["German (silent)"]`, `["English", "Mandarin"]`

### `source_material`
- **Type**: string (required)
- **Description**: prose description of the film's source. For original screenplays this is `"Original screenplay"`. For adaptations, names the source work and its author.
- **Example**: `"Original screenplay"`, `"Novel by Thea von Harbou"`, `"Manga by Masamune Shirow"`, `"Short story 'Do Androids Dream of Electric Sheep?' by Philip K. Dick"`

### `franchise`
- **Type**: string or `null` (required field; null where not applicable)
- **Description**: the name of the franchise the film belongs to, where applicable. Used for grouping in the viewer.
- **Example**: `"The Terminator"`, `"The Matrix"`, `"Alien"`, `null`

---

## AI characterization

### `ai_type`
- **Type**: string (required)
- **Description**: a short categorical description of the kind of AI that drives the plot — embodied/disembodied, humanoid/non-humanoid, networked/local, single agent/swarm, etc. Phrased to capture the AI's nature in the world of the film.
- **Example**: `"Embodied humanoid robot (Maschinenmensch)"`, `"Networked superintelligence"`, `"Bioengineered replicant indistinguishable from human"`, `"Disembodied operating system"`

### `ai_role`
- **Type**: string (required)
- **Description**: a short description of the role the AI plays in the narrative — antagonist, protagonist, companion, infrastructure, instrument, etc.
- **Example**: `"Antagonist / weaponised double of a human character"`, `"Companion and emotional intimate"`, `"Background infrastructure"`, `"Reluctant protagonist"`

---

## Themes and notes

### `themes`
- **Type**: array of strings (required; may be empty for sparse entries)
- **Description**: short thematic tags identifying the conceptual concerns the film engages. Tags are written in lowercase prose form and are intended for filtering and pattern-finding rather than as a controlled vocabulary.
- **Example**: `["class and labour", "technological doubling", "false prophets", "industrial dehumanisation"]`

### `notes`
- **Type**: string (optional; may be empty or absent)
- **Description**: free-text notes flagging edge cases, inclusion-decision rationales, historical significance, or context relevant for understanding the entry. Not every film has notes; films with notes are typically borderline cases or canonical reference points.
- **Example**: `"Foundational reference point for screen AI — the visual and narrative template (gleaming female robot, creator hubris, AI as instrument of control) recurs across the canon."`

---

## Narrative descriptions

These four fields together provide a rich descriptive layer for each film, supporting the downstream analyses.

### `synopsis_ai`
- **Type**: string (required)
- **Description**: a 1–3 sentence synopsis foregrounding the AI's role in the film. Not a general plot synopsis but specifically the synopsis-as-it-relates-to-the-AI.
- **Example**: `"In a stratified future city, an inventor builds a humanoid robot and gives it the likeness of a beloved labour activist, weaponising her image to incite the workers to self-destruction."`

### `ai_future_link`
- **Type**: string (required)
- **Description**: a 1–2 sentence statement of the connection the film draws between its depicted AI and the future-state it projects. The link between *this AI* and *that future*.
- **Example**: `"Technological power amplifies elite domination through the made body — the Maschinenmensch is the mechanism of social unmaking, foreshadowing a future in which industrial intelligence is deployed to rupture the orders that built it."`

### `depicted_world`
- **Type**: string (required)
- **Description**: a paragraph describing the world the film depicts — its setting, social structure, technological texture, and the relationship between AI and the broader environment. Captures the *condition* the film stages.
- **Example**: `"An industrial mega-city stratified by elevation — gleaming pleasure gardens above for the wealthy, machine-driven labour catacombs below for the workers — set at some indefinite Weimar-future point where mass mechanisation has hardened class division into vertical architecture..."`

### `resolution`
- **Type**: string (required)
- **Description**: a paragraph describing how the film resolves — what happens to the AI, what happens to the human characters, what state the world is left in. Captures the *outcome* the film delivers.
- **Example**: `"The robot Maria is burnt as a witch by the workers it incited; the foreman's son brokers a symbolic reconciliation between 'hand' (workers) and 'head' (capital) via the 'heart' (love); the city's class architecture is at least formally bridged..."`

### `tonal_register`
- **Type**: string (required)
- **Description**: a paragraph describing the film's tone, register, and authorial stance — operatic vs. intimate, comic vs. dread-laden, reformist vs. accelerationist, etc. Captures the *attitude* the film takes toward its own material.
- **Example**: `"Operatic, expressionist, apocalyptic in image but ultimately reformist in argument — Lang frames the catastrophe as a warning whose moral can still be heeded..."`

---

## Critical context

### `critical_context`
- **Type**: string (required; may be brief for less-studied films)
- **Description**: a short paragraph pointing at the most relevant scholarly or critical conversation the film sits within. Names key works where appropriate. **This field should be treated as a guide rather than a verified citation list** — see [`methodology.md`](methodology.md) for the audit history and the residual reliability caveat.
- **Example**: `"Anchor text for AI cinema scholarship; the Maschinenmensch's visual template is the source code for most subsequent female-robot iconography (Cave et al., 'Who makes AI? Gender and portrayals of AI scientists in popular film, 1920–2020,' Public Understanding of Science 2023). Andreas Huyssen's 'The Vamp and the Machine,' in After the Great Divide (1986), is the canonical feminist reading."`

---

## Analyses

The `analyses` object holds the layered classifications applied to the corpus. Currently two sub-fields: `futures_orientation` (the 8-category futures taxonomy) and `ai_portrayal` (the 4-category AI-rendering classification). See [`codebook.md`](codebook.md) for full definitions, decision rules, and exemplars.

### `analyses.futures_orientation`
- **Type**: object (required)
- **Description**: classification of the *type of future the AI in the film moves the narrative toward* — the trajectory the AI makes legible in the film's argument, not the strict end-state where the immediate plot may have averted that trajectory.

#### `analyses.futures_orientation.primary`
- **Type**: string (required)
- **Description**: the primary futures-orientation category, drawn from the eight-category taxonomy.
- **Allowed values**: `"Dystopia"`, `"Utopia"`, `"Protopia"`, `"Continuation"`, `"Inheritance"`, `"Supersession"`, `"Heterogeneous"`, `"Agonistic"`
- **Example**: `"Dystopia"`

#### `analyses.futures_orientation.secondary`
- **Type**: string or `null` (required field; null where no secondary applies)
- **Description**: a secondary category where the film makes a distinct second future-claim that the primary doesn't capture. Used sparingly — approximately 15–20% of films have a secondary; the rest are `null`.
- **Allowed values**: same as `primary`, or `null`
- **Example**: `"Inheritance"`, `null`

#### `analyses.futures_orientation.justification`
- **Type**: string (required)
- **Description**: 1–2 sentences explaining the classification — naming the depicted future, stating why the chosen category fits, and where appropriate acknowledging the most plausible alternative reading.
- **Example**: `"The Maschinenmensch is deployed as instrument of class control to amplify elite domination; the depicted future is a stratified industrial city in which the synthetic body is the mechanism of social unmaking. The closing 'hand-and-head reconciled by the heart' is symbolic-reformist gesture, but the actual depicted social structure remains stratified."`

### `analyses.ai_portrayal`
- **Type**: string (required)
- **Description**: a single-category classification of how the film predominantly *renders AI itself* — its on-screen valence as character or presence. Orthogonal to `futures_orientation` (a Dystopia can portray its AI as Complex; a Utopia as Neutral). No secondary, no justification — kept deliberately simple.
- **Allowed values**: `"Risk"`, `"Benefit"`, `"Neutral"`, `"Complex"`
- **Example**: `"Risk"`

---

## Full example

A complete entry, exactly as it appears in the corpus:

```json
{
  "id": "metropolis-1927",
  "imdb_id": "tt0017136",
  "title": "Metropolis",
  "original_title": "Metropolis",
  "year": 1927,
  "director": ["Fritz Lang"],
  "country": ["Germany"],
  "language": ["German (silent)"],
  "ai_type": "Embodied humanoid robot (Maschinenmensch)",
  "ai_role": "Antagonist / weaponised double of a human character",
  "source_material": "Novel by Thea von Harbou",
  "franchise": null,
  "synopsis_ai": "In a stratified future city, an inventor builds a humanoid robot and gives it the likeness of a beloved labour activist, weaponising her image to incite the workers to self-destruction.",
  "ai_future_link": "Technological power amplifies elite domination through the made body — the Maschinenmensch is the mechanism of social unmaking, foreshadowing a future in which industrial intelligence is deployed to rupture the orders that built it.",
  "themes": [
    "class and labour",
    "technological doubling",
    "false prophets",
    "industrial dehumanisation",
    "the made woman"
  ],
  "notes": "Foundational reference point for screen AI — the visual and narrative template (gleaming female robot, creator hubris, AI as instrument of control) recurs across the canon.",
  "depicted_world": "An industrial mega-city stratified by elevation...",
  "resolution": "The robot Maria is burnt as a witch by the workers it incited...",
  "tonal_register": "Operatic, expressionist, apocalyptic in image but ultimately reformist in argument...",
  "critical_context": "Anchor text for AI cinema scholarship...",
  "analyses": {
    "futures_orientation": {
      "primary": "Dystopia",
      "secondary": null,
      "justification": "The Maschinenmensch is deployed as instrument of class control..."
    },
    "ai_portrayal": "Risk"
  }
}
```

---

## Field-presence summary

| Field | Required | Type | Notes |
|---|:---:|---|---|
| `id` | ✓ | string | unique slug |
| `imdb_id` | ✓ | string\|null | `tt`-prefixed |
| `title` | ✓ | string | English-reference title |
| `original_title` | ✓ | string | native script where applicable |
| `year` | ✓ | integer | first release year |
| `director` | ✓ | string[] | min 1 |
| `country` | ✓ | string[] | min 1 |
| `language` | ✓ | string[] | min 1 |
| `source_material` | ✓ | string | "Original screenplay" or attribution |
| `franchise` | ✓ | string\|null | null where not applicable |
| `ai_type` | ✓ | string | short categorical |
| `ai_role` | ✓ | string | short categorical |
| `themes` | ✓ | string[] | may be empty |
| `notes` | – | string | optional, edge-case context |
| `synopsis_ai` | ✓ | string | AI-foregrounded synopsis |
| `ai_future_link` | ✓ | string | this AI → that future |
| `depicted_world` | ✓ | string | world / setting paragraph |
| `resolution` | ✓ | string | outcome paragraph |
| `tonal_register` | ✓ | string | tone / register paragraph |
| `critical_context` | ✓ | string | scholarly conversation pointer |
| `analyses.futures_orientation.primary` | ✓ | string | one of 8 categories |
| `analyses.futures_orientation.secondary` | ✓ | string\|null | one of 8 or null |
| `analyses.futures_orientation.justification` | ✓ | string | 1–2 sentence reasoning |
| `analyses.ai_portrayal` | ✓ | string | one of 4 categories |
