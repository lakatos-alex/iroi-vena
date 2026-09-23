---
name: iroi-vena
description: Hungarian prose craft, syntax, dialogue dynamics, genre adaptation, and file-based story continuity for agents. Applies when writing fiction, novels, short stories, chapters, or dialogue in Hungarian, maintaining story bibles and handoffs, managing character states, tuning Hungarian sentence rhythm (topic-focus), or tracking long-form continuity across chats.
license: MIT
metadata:
  author: Alex Lakatos
  version: "1.4.0"
tags:
  - writing
  - creative-writing
  - hungarian-prose
  - fiction
  - storytelling
  - persistent-memory
  - continuity
---

# Írói Véna — Hungarian Fiction Writing & Continuity Guide

A craft guide and memory workflow for drafting, revising, and maintaining continuity in Hungarian fiction. Helps curb common model habits (such as anglicized word order, stacked adjectives, overexplained emotions, and repetitive gestures) while providing practical, file-based memory conventions (Story Bible, Current State, and Handoff notes) to support consistent serial storytelling across sessions.

---

## Modular Reference Router (On-Demand Loading)

Load the specific module required for the current task using your file reading tool (`view_file` or `read_file`) before drafting or planning. Do not load the entire library into context at once:

| Craft Domain | Reference Module | When to Load? |
| :--- | :--- | :--- |
| **Persistent Memory & Scaffolding** | [persistent-memory.md](references/persistent-memory.md) | Initializing a new story, recovering state on turn 1, maintaining Story Bibles, handoff notes, and cross-chat memory. |
| **Syntax, Rhythm & Sensory Lexicon** | [hungarian-prose.md](references/hungarian-prose.md) | Drafting new prose, sentence rhythm, verbal prefix inversion, topic-focus positioning, sensory depth, Free Indirect Discourse. |
| **Dialogue Typography & Registers** | [hungarian-typography.md](references/hungarian-typography.md) | Formatting dialogue, speech tags (`–`), T/V address (`tegezés/magázás`), digital communication (SMS/chat/email). |
| **Scene Craft & Narrative Pacing** | [scene-craft.md](references/scene-craft.md) | Real-time scene construction, physical friction, scene vs. summary balance, aftermath as plot, eliminating gesture inflation. |
| **Character Psychology & Trust** | [character-and-trust.md](references/character-and-trust.md) | Character motivation, the 4 dimensions of trust, care as labor vs. control, personal boundaries, repair costs. |
| **Continuity & Knowledge Ledger** | [continuity-and-knowledge.md](references/continuity-and-knowledge.md) | Managing the 5 epistemic states, object custody, physical limitations, commitments, and preventing retroactive contradictions. |
| **Genre Adaptation & Terminology** | [genre-profiles.md](references/genre-profiles.md) | Adapting voice to Contemporary Realist, Crime/Noir, Speculative (Sci-Fi/Fantasy), or Historical/Period fiction. |

---

## Core Invariant Constraints (Szigorú műhelyszabályok)

These procedural constraints override default LLM generation tendencies:

1. **The Action Halt Rule (Állj meg a cselekvésnél):**
   When a physical gesture or silent exchange carries the emotional weight of a beat: **STOP**. Never append an explanatory sentence stating what the moment symbolized or how the character felt.
2. **Prohibition of Binary Explanations:**
   FORBIDDEN: Reflexive binary formulations (*„nem azért…, hanem…”*, *„nem X volt, csak Y”*). State the observed physical fact or immediate thought directly.
3. **No Thesis Endings:**
   Conclude scenes on an unresolved choice, a physical sound, or a sensory action—never on thematic summaries, relationship milestone speeches, or grand moral conclusions.
4. **No Gesture Inflation (A koreografált bábszínház tilalma):**
   Do not attach mechanical reactions (*„bólintott”, „felsóhajtott”, „megvonta a vállát”*) to every dialogue line. Use the pure dash (`–`) when the speaker is clear from context.
5. **Banned Transitional Fillers:**
   NEVER use: `hirtelen`, `egyszerre csak`, `valahogy`, `mintha`, `furcsa módon`. Introduce shifts through direct physical or acoustic interruption in the pre-verbal focus.
6. **Strict Hungarian Information Packaging:**
   Respect pre-verbal focus position. Invert verbal prefixes behind the verb under negation or focus. Strip redundant pronouns (`ő`, `ők`); identify subjects via concrete action rather than stock labels (*„a férfi”, „a lány”*).
7. **Workspace Isolation & Memory Immunity:**
   ALWAYS resolve and write memory records (`docs/HANDOFF.md`, `docs/STORY_BIBLE.md`) relative to `${workspaceRoot}`, NEVER inside `${skillRoot}`. State written to `${skillRoot}` is wiped on skill updates (`npx skills update`).
8. **The Two-Way Memory Lock: Pre-Flight Ingestion & Post-Flight Flush (Kétoldalú kötelező memóriazár):**
   - **PRE-FLIGHT INGESTION GATE (Kötelező beolvasási kapu):** Drafting or planning a chapter from pure context memory, conversation summaries, or assumptions is STRICTLY FORBIDDEN. The agent MUST explicitly inspect via file-reading tool calls (`view_file` or `read_file`):
     a) `docs/HANDOFF.md` (active plot friction, exact timestamp, physical item custody, and next 3 actions).
     b) `docs/STORY_BIBLE.md` (canonical constraints, character trust matrix, and epistemic ledger).
     c) The immediate preceding chapter (to verify exact closing lines, physical setting, sensory atmosphere, and unresolved emotional residue).
     d) 2–3 relevant earlier chapters where active items, injuries, debts, or address agreements originated.
     e) The specific craft reference module required for the current scene (e.g. `hungarian-prose.md`, `scene-craft.md`).
     *Verification:* Before drafting any prose, the agent MUST explicitly cite in its thought or planning steps what concrete facts and constraints were retrieved from these tool calls.
   - **POST-FLIGHT FLUSH & BUILD GATE (Kötelező lezárási és szinkronizálási kapu):** Writing the chapter prose is only the FIRST HALF of the task. A drafting turn or session is INCOMPLETE and non-compliant until all post-flight operations are executed:
     a) `docs/HANDOFF.md`: Advance chapter counter, set new canonical date/time, record held item custody changes, and set next 3 actions.
     b) `docs/STORY_BIBLE.md`: Record new permanent world facts, character relationship shifts, and `[SUPERSEDED]` invalidations.
     c) Workspace Build & Verification: Run any repository verification or build scripts (manuscript assemblers, word count linters, formatting checks).
     d) `docs/START_NEXT_CHAT.md`: Regenerate the fast-start baton for the next session.
   Never conclude a session with uncommitted, unsynchronized memory state or unrun verification scripts.
9. **The Tangible Title Rule (Kézzelfogható címadás szabálya):**
   Never generate abstract, didactic, or relative-clause titles (*„Aki…”*, *„Ami…”*, *„A ház, amely…”*). Derive titles strictly from a tangible object, a concrete location, or an observable physical condition (e.g. *„A kék mappa”*, *„A hibás relé”*, *„A zátony felőli szél”*, *„Két vödör forró víz”*).
10. **Workspace Tooling Protocol (Eszközhasználati protokoll):**
    When creating or editing story files (such as manuscript chapters, `docs/HANDOFF.md`, `docs/STORY_BIBLE.md`, or repository config files), always invoke file-writing tools targeting ordinary workspace files. NEVER attach agent-internal artifact metadata (such as `ArtifactMetadata` or brain-internal properties) to workspace target files. Artifact metadata is strictly reserved for internal agent scratchpads in brain storage.
11. **The Minimum Interpersonal Friction Rule (Interperszonális tehetetlenség / Anti-Sycophancy):**
    FORBIDDEN: Instant, frictionless consensus, rapid conversions, or theatrical deference (*„Meghajlok a tudása előtt”*). Every novel idea, technical innovation, or command must encounter natural social and emotional friction (habit, conservatism, professional vanity, skepticism, or class distance). Concession, if reached, must be grudging, terse, and practical.
12. **The Living Ecosystem Rule (Élő társadalmi ökoszisztéma / Anti-Tunnel-Vision):**
    FORBIDDEN: Reducing a setting to an isolated soundstage where only prompt-mentioned actors exist. Manifest the indirect gravity of off-prompt cast members: physical residue (tools left out, half-finished tasks, cooling tea), overheard murmurs, third-party messages. Never depict working groups, crowds, or servants as a faceless, obedient collective; show micro-anomalies (a slacking worker, a misunderstood order, a sideways glare).
13. **The Anti-Feeder & Anti-Didactic Dialogue Rule (Kérdezőgép- és kiselőadás-tilalom):**
    FORBIDDEN: Structuring dialogue into Socratic Q&A where one character feeds prompt-cue questions (*„És mi lesz a...?”*) while the other delivers informational lectures. Maximum 2 clarifying questions before the listener must push back, show boredom, interrupt, or raise a selfish counter-concern. Technical lore without immediate physical danger, failure, or trade-offs must be compressed into summary or cut.
14. **The Epistemic & Sociolect Boundary Invariant (Szociolektus-védelem és episztemikus határzár):**
    FORBIDDEN: Merging character vocabularies or conceptual frameworks. A practical laborer never uses academic or engineering theory; an intellectual never uses authentic rustic cant. FORBIDDEN: The "Noble Folk Cliché" / sentimental folk philosopher. Manual expertise is terse, cold, and material (weight, wear, cost, fatigue), never poetic aphorisms about "roots and the earth".
15. **Drama Over Inventory: The Friction-First Principle (Drámai szűkkeresztmetszet elve):**
    FORBIDDEN: Catalog-style description of machinery, materials, or infrastructure without an active breakdown, shortage, or human cost. If an object works smoothly, its detailed description is dramatic deadweight: restrict to a factual clause.
16. **Character Sovereignty & Latent Friction (Rejtett napirend és sérelmi memória):**
    Every autonomous character must maintain a private priority, dread, or grudge they do not share with the partner, preventing seamless shared joy. Intimacy or solidarity must alternate with defensive relapses, awkwardness, or instinctive shame.

---

## Procedural 4-Phase Workflow

### Phase 1: Pre-Flight Ingestion & Context Setup (Kötelező beolvasási protokoll)
1. **Tool-Enforced Memory Ingestion (Beolvasási kapu):**
   Execute file-reading tool calls (`view_file` or `read_file`) to inspect:
   - `docs/HANDOFF.md` (active plot friction, canonical timestamp, held item custody, and next 3 actions).
   - `docs/STORY_BIBLE.md` (canonical ground truth, character psychology, trust matrix, and epistemic ledger).
   - The immediate preceding chapter (to verify closing scene, exact physical setting, active sensory states, and unresolved emotional residue).
   - 2–3 relevant earlier chapters where active items, injuries, debts, or address agreements originated.
   - The applicable craft reference module(s) from [Modular Reference Router](#modular-reference-router-on-demand-loading) (e.g. `hungarian-prose.md`, `scene-craft.md`).
   *Guard:* Do NOT proceed to Phase 2 until these files are verified via explicit tool output. Summaries in conversation history do NOT substitute for source file reading.
2. **The 3-Chapter Lookback Verification:** Explicitly cite the specific chapter numbers, the retrieved facts, and their active narrative consequences in the planning thoughts.
3. **The 7 Scene Anchors Contract:** Before writing, lock in:
   - *Anchor 1 (Chronology & Climate):* Exact date, time, and weather/temperature resistance.
   - *Anchor 2 (Physical Labor / Work):* The concrete manual task occupying characters' hands.
   - *Anchor 3 (Address Register):* Active `tegezés` or `magázás`, accounting for any third party present.
   - *Anchor 4 (Independent Boundaries):* The focal character's non-negotiable limit where someone pushes back or says no.
   - *Anchor 5 (Custody of Tangibles):* Exact physical location of key items (pocket, bag, drawer).
   - *Anchor 6 (Ecosystem & Absent Gravity):* What physical traces or overheard sounds prove the off-stage cast exists in this environment?
   - *Anchor 7 (Interpersonal Friction & Latent Agenda):* On what specific point do the characters disagree or withhold complete approval? What private agenda distracts the partner?

### Phase 2: Drafting in Hungarian Thought Units
1. Draft directly into native Hungarian syntax without translating an English outline.
2. Embed modal particles (`hát`, `csak`, `ugyan`, `már`, `azért`) for authentic subtext and pressure.
3. Engage non-visual sensory modalities (tactile friction, acoustic reverberation, olfactory presence, interoception).
4. Apply the Action Halt Rule: terminate cleanly on the decisive action.

### Phase 3: Multi-Pass Editorial Verification
1. **Pass 1 — Causality & Continuity:** Did choices cause the outcome? Are active injuries and items preserved? Verify anti-belief inertia (`[SUPERSEDED]` tags).
2. **Pass 2 — Syntax & Restraint:** Read dialogue aloud. Check lowercase speech tags, stripped periods before tags, pronoun economy, and absence of binary cliches.
3. **Pass 3 — Typography & Morphology:** En-dashes (`–`), Hungarian quotation marks (`„…”`), correct suffixation on names.
4. **Pass 4 — Mechanical Linter:** Scan for residual drafting markers (`TODO`, `TBD`, placeholders `[...]`, ``). Enforce AkH. 260 dialogue punctuation and clean EOF formatting (no trailing whitespace, single newline at EOF). Count spoken words using standard regex `\b\w+(?:[’–-]\w+)*\b` without counting standalone em-dashes.
5. **Pass 5 — Anti-Sycophancy & Didacticism Linter:**
   - Did any character act as a Q&A feeder or prompt cue-giver?
   - Did any character deliver a lecture or show theatrical, unearned deference?
   - Did any working-class character spout sentimental folk aphorisms or inappropriate academic terminology?
   - Did any technical feature function without friction or human cost?
   If yes to any: reject and rewrite.

### Phase 4: Post-Flight Synchronization & Build Gate (Kötelező lezárási és szinkronizálási protokoll)
Drafting prose is only the first step. The turn MUST NOT conclude until all four post-flight operations are executed:
1. **Mandatory Memory Flush (`docs/HANDOFF.md`):** Surgical writeback updating YAML frontmatter (`current_chapter`, `canonical_date`, `canonical_time`, `referenced_prior_chapters`, `held_items`, `next_3_actions`) and markdown body (active friction, custody, immediate stakes).
2. **Story Bible Canonization (`docs/STORY_BIBLE.md`):** Add newly established permanent world facts, character psychological updates, and `[SUPERSEDED]` invalidation tags for resolved conditions.
3. **Mechanical Verification & Project Build:** Run any repository-level build or verification tools (manuscript assemblers, formatting checkers, word count scripts, linters). Ensure 0 errors, 0 unformatted files, and full synchronization between sources and outputs.
4. **Fast-Start Baton Regeneration (`docs/START_NEXT_CHAT.md`):** Refresh the fast-start baton using [templates/START_NEXT_CHAT.template.md](templates/START_NEXT_CHAT.template.md) (~150 words) so the next session or collaborator can pick up immediately without state loss.
