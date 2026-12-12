# Worked Example: Reworking a Full Talk

A real talk taken from a presenter guide and a list of notes ("Targeted Adjustments") to a submission-ready title, an abstract, and a reworked 48-minute presentation, using `cfp-speaker-abstracts`. No single conference was targeted, so the draft is checked against all four on file.

**The talk:** *Positive Disruption: When the Client Works for Me*. It's about my work as a Forward Deployed Engineer, building a customer-facing system on top of a client's internal systems (databases, APIs, SharePoint). The focus is the processes that had to change for an agent-driven way of working, and being a positive disruptor who helps the client see the need.

| File | What it is |
|---|---|
| [cfp.md](cfp.md) | Title options (8, across 7 formulas), the paste-ready CFP block, the Category Ranking, and per-conference track picks |
| [abstract.txt](abstract.txt) | The abstract as plain text, for the checker and scorer |
| [presentation.md](presentation.md) | The reworked presenter guide: 17 content slides + Q&A, 42 + 6 minutes, with speaker notes and a map of where each note landed |

**What this example shows** (compared with [`kcdc-cfp-talk/`](../kcdc-cfp-talk/README.md), which iterates one abstract):
- **Iterating on the speaker's intent:** the meaning of the title changed three times in conversation, from the client's people, to the client's systems, to processes and positive disruption centered on the FDE role. The abstract was rebuilt each time; the version history is at the end of [cfp.md](cfp.md).
- **A provocative title paired with an abstract** whose first sentences turn it ("Well, their systems do, but they were never built for outsiders.").
- **Small edits with big effects:** a turn word in the hook, an audience line, and a concrete payoff noun ("checklist") took the KCDC Agentic SDLC benchmark from +13.5 to +33.5.
- **Process changes made explicit:** every practice slide in the presentation now opens with a from → to line.
- **Checking one abstract against four conferences:** the vocabulary reads as AI everywhere, while the title reads as career/consulting. That's why the track picks favor career and team tracks.
- **Honesty flags** collected in one place: estimated numbers, an inconsistency in the source notes, a possibly client-identifying tool name, and a placeholder for the speaker's own disruption story.

## Reproduce

```bash
python3 tools/check_abstract.py --title "Positive Disruption: When the Client Works for Me" --against "data/*.json" examples/fde-client-works-for-me/abstract.txt
```

```bash
python3 tools/score_sessions.py draft "data/stirtrek-*.json" --track "Professional Growth & Leadership" --title "Positive Disruption: When the Client Works for Me" examples/fde-client-works-for-me/abstract.txt
```
