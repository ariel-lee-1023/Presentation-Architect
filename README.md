# Presentation Architect

A team wants to announce that training halved the number of missed check-ins. Their figures compare a month with a week. I would take that headline off the slide. The committee still has a decision to make, and the dispatch ledger gives it a place to start.

On a monochrome projector I would put **12 misses in 600 check-ins** beside **8 in 100**. Keep the counts visible when the rates appear. The crew with fewer misses has four times the miss rate. The speaker can explain why we should look at handovers before expanding the training. Anyone reading the page later needs to see which period the figures cover, whether attendance was recorded and what remains unknown.

I plan talks, redesign decks and critique both individual slides and the argument they make together. Ten books and essays inform choices about evidence, sequence, type and layout. For a decision that requires comparing several alternatives at once, I may keep the whole table on a single page and give the speaker a short introduction to it.

[Install](#installation) · [Example requests](#example-requests) · [Source map](#sources-and-their-responsibilities) · [Repository map](#repository-layout) · [Validation](#coverage-and-validation)

## How it works

```mermaid
flowchart TD
    accTitle: Presentation architecture workflow
    accDescr: Audience and evidence guide the argument, medium, visual system and final artifact review.
    material["Reports · Research · Data"] --> audience
    deck["Existing deck · Design problem"] --> audience
    audience["AUDIENCE & CONDITIONS<br/>What must become understandable,<br/>believable or decidable?"]
    audience --> argument["ARGUMENT<br/>Governing question · Claims · Evidence"]
    argument --> medium{"Which medium serves the task?"}
    medium -->|Presentation| sequence["SEQUENCE & REPRESENTATION<br/>Slide purpose · Comparison · Visual form"]
    sequence --> system["VISUAL SYSTEM<br/>Type · Charts · Images · Layout"]
    system --> live["Live talk<br/>Slides + speaker notes"]
    system --> read["Standalone read-ahead<br/>Context + evidence on the page"]
    medium -->|Another format| alternative["Memo · Table · Handout"]
    live --> review["REVIEW IN THE HOST<br/>Argument · Legibility · Actual artifact"]
    read --> review
    alternative --> review
    review -.->|Revise where needed| argument

    classDef focus fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef output fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef decision fill:#fef3c7,stroke:#b45309,color:#78350f
    class audience,argument,sequence,system focus
    class live,read,alternative output
    class medium,review decision
```

Start with the audience and evidence, choose the medium, then build and review the result. Live and standalone versions may need different treatments; the host supplies production and rendering tools.

## Use it for

- Reports, notes, research or datasets that need a presentation with a governing question, evidence and a usable sequence.
- Pitches, keynotes, executive briefings, analytical or academic presentations, teaching, conferences and standalone read-aheads.
- Redesigns where the problem might be argument, sequence, evidence, representation, density, typography or layout.
- Quantitative displays, difficult comparisons, visual systems, speaker notes and separate spoken/distributed versions.
- Decisions about when a memo, handout, table or another format would serve better than conventional slides.

Architecture before aesthetics; representation before decoration; deck-level logic before slide-level polish.

## Installation

Clone the repository and open it as a project in a compatible Agent Skills host:

```sh
git clone https://github.com/ariel-lee-1023/presentation-architect.git
cd presentation-architect
```

The repository contains one canonical root `SKILL.md` and `references/`. The committed relative symlink `.agents/skills/presentation-architect -> ../..` enables project discovery in hosts that support that layout. Enable symlink support on platforms that require it. For a different host, point its skill installer at the repository root or copy the root `SKILL.md` and complete `references/` directory together into that host's supported `presentation-architect` skill directory. Do not copy only the core and lose its references.

Invoke `presentation-architect` or ask a matching task in a host with automatic skill discovery. Actual slide-file creation, rendering, image production and application control depend on the host's tools; this repository supplies the reasoning and source knowledge, not a presentation engine.

The expert defaults to **English**. Explicitly request another output language when desired, for example: “Use Traditional Chinese for this project.”

## Example requests

> Turn this report into a ten-minute conference presentation. Identify the governing question and evidence before proposing the slide sequence.

> Redesign these slides without changing the wording. Diagnose the argument separately from the visual repairs.

> Should this chart stay together or be split? The audience must compare all twelve suppliers, and the deck is a read-ahead.

> Create a keynote version and a standalone version from the same findings. Preserve the uncertainty in both.

> Do not make slides yet. Decide whether a memo would serve this decision better.

## Repository layout

```mermaid
flowchart LR
    accTitle: Repository structure and loading relationships
    accDescr: The root contains the canonical core, reference library, discovery symlink, project guidance, maintenance ledger and license.
    root["presentation-architect/"]
    root --> core["SKILL.md<br/>Canonical expert core + router"]
    core -->|Loads on demand| refs["references/<br/>Ten source references"]
    root --> discovery[".agents/skills/presentation-architect"]
    discovery -.->|Relative symlink: ../..| root
    root --> guidance["AGENTS.md<br/>Usage + maintenance guidance"]
    root --> ledger["fidelity-ledger/<br/>Provenance · Coverage · Evaluation"]
    root --> license["LICENSE<br/>MIT for original repository work"]

    classDef runtime fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef maintenance fill:#f1f5f9,stroke:#64748b,color:#334155
    class core,refs,discovery runtime
    class guidance,ledger,license maintenance
```

[SKILL.md](SKILL.md) is the canonical core and loads [references/](references/) on demand. The discovery symlink points back to the repository root. [AGENTS.md](AGENTS.md) holds project guidance; [fidelity-ledger/](fidelity-ledger/) holds maintenance and evaluation records outside the runtime references.

## Sources and their responsibilities

The core routes each design question to the relevant references. The branches show primary responsibilities, not a required reading order; a decision can draw on several branches.

```mermaid
flowchart LR
    accTitle: Ten sources and their primary responsibilities
    accDescr: The skill routes questions to audience and story, representation and visual system, or evidence and medium references.
    core["Presentation Architect<br/>SKILL.md · Task-based router"]
    core --> story["Audience & story"]
    core --> design["Representation & visual system"]
    core --> evidence["Evidence & medium"]

    story --> resonate["Duarte · Resonate<br/>Audience transformation + narrative"]
    story --> zen["Reynolds · Presentation Zen<br/>Preparation + speaker-slide relationship"]

    design --> slideology["Duarte · slide:ology<br/>Ideas into visual slides"]
    design --> grid["Müller-Brockmann · Grid Systems<br/>Spatial architecture + repeatable layouts"]
    design --> type["Lupton · Thinking with Type<br/>Hierarchy + reading structure"]
    design --> repair["Williams · The Non-Designer's Design Book<br/>Visual diagnosis + repair"]

    evidence --> cairo["Cairo · The Functional Art<br/>Encoding + explanatory graphics"]
    evidence --> envision["Tufte · Envisioning Information<br/>Dense evidence + simultaneous comparison"]
    evidence --> powerpoint["Tufte · The Cognitive Style of PowerPoint<br/>Slideware critique + medium choice"]
    evidence --> data["Knaflic · Storytelling with Data<br/>Analytical story + chart emphasis"]

    classDef core fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef story fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef design fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef evidence fill:#fef3c7,stroke:#b45309,color:#78350f
    class core core
    class story,resonate,zen story
    class design,slideology,grid,type,repair design
    class evidence,cairo,envision,powerpoint,data evidence
```

<details>
<summary><strong>Full source titles, supplied editions and responsibilities</strong></summary>

| Supplied source | Edition represented | Responsibility |
|---|---|---|
| Nancy Duarte, *Resonate: Present Visual Stories That Transform Audiences* | 2010 | Audience transformation and narrative architecture. |
| Nancy Duarte, *slide:ology: The Art and Science of Creating Great Presentations* | 2008 | Turning ideas into visual representations and slides. |
| Garr Reynolds, *Presentation Zen: Simple Ideas on Presentation Design and Delivery* | Second edition, 2012 | Preparation, restraint and speaker–slide relationship. |
| Josef Müller-Brockmann, *Grid Systems in Graphic Design / Raster Systeme für die visuelle Gestaltung* | Supplied English/German edition, 1981 | Spatial architecture and repeatable layout systems. |
| Ellen Lupton, *Thinking with Type: A Critical Guide for Designers, Writers, Editors, and Students* | Third revised and expanded edition, 2024 | Typographic hierarchy, reading and spatial/semantic structure. |
| Robin Williams, *The Non-Designer's Design Book* | Fourth edition, 2015 | Rapid visual diagnosis and repair. |
| Alberto Cairo, *The Functional Art: An Introduction to Information Graphics and Visualization* | Supplied edition, copyright 2013 | Function, visual encoding and explanatory graphics. |
| Edward R. Tufte, *Envisioning Information* | 1990 | Dense evidence, layering, small multiples and micro/macro reading. |
| Edward R. Tufte, *The Cognitive Style of PowerPoint* | Supplied September 2003 essay | Adversarial critique of slideware and medium choice. |
| Cole Nussbaumer Knaflic, *Storytelling with Data: A Data Visualization Guide for Business Professionals* | 2015 | Analytical storytelling, chart choice, emphasis and annotation. |

</details>

Each work has one [reference](references/). The [task guide](SKILL.md) identifies which ones to consult. The Knaflic volume is *Storytelling with Data*. Tufte’s slideware essay is the shorter September 2003 edition identified by its title and copyright pages.

The choice between a narrative sequence and a single field of evidence often depends on what someone needs to hold in view. A speaker can reveal a mechanism step by step. Asking a committee to remember the scale of a chart three slides back can conceal the very difference it needs to judge. Similar tradeoffs arise between a strong initial design rule and script-specific typography, or between restraint on screen and detail on paper.

## Coverage and validation

The [December review](fidelity-ledger/depth-review-2026-12-27.md) traces decisions to passages and illustrations in all ten editions. All ten PDFs and their paired Markdown files matched the original source inventory. The review covered parts of 1,109 of 2,401 PDF pages, including 138 pages examined as images. One bilingual calculation in *Grid Systems* illustrates the value of seeing the printed diagram. It resolves a discrepancy between the English and German descriptions of the title space.

The [revised allocation](fidelity-ledger/depth-allocation-2026-12-27.md) explains which examples earned space and where repeated galleries and interviews were compressed. Nine references remain below the historical length guide. The short unnumbered essay is recorded separately. The [source checks](fidelity-ledger/depth-2026-12-27/verification.json) and [earlier coverage record](fidelity-ledger/coverage.md) describe different revisions. The [package check](fidelity-ledger/published-check.json) counts nine editorial reading groups for the unchaptered essay. Its argument and examples are unchanged.

The [development exercise](fidelity-ledger/depth-2026-12-27/development-example.json) contains the fictional check-in brief, the response, the criteria set in advance and editorial observations. The speaker’s text and standalone email can be inspected directly. No one timed the talk or tested a rendered slide. **Independent behavioral acceptance remains unrun.** See the [evaluation status](fidelity-ledger/evaluation.md) and the [frozen suite](fidelity-ledger/acceptance-suite.json). There is no measured comparison with a generic prompt or with the core alone.

## Limits

The references retain selected decisions and examples from the books. Verify current software capabilities, rights to use fonts and images, accessibility requirements and the evidence behind a client’s claims separately. Inspect each delivered artifact in the host that will display it. A plan alone cannot establish legibility or delivery quality.

## License

The original skill, synthesis and repository documentation are available under the [MIT License](LICENSE), copyright 2026 Ariel Lee. The source books, their illustrations, photographs and other third-party material remain subject to their respective rights and are not relicensed. Raw books and extracted full text are not distributed in this repository. Attribution identifies the sources of ideas; it does not imply author endorsement.
