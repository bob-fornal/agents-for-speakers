# CFP Package — Positive Disruption: When the Client Works for Me

Built with `cfp-speaker-abstracts`. No single target conference yet, so the draft is checked against all four on file. Abstract text: [abstract.txt](abstract.txt). Presenter guide: [presentation.md](presentation.md).

**What the talk is about** (from the speaker): my work as a Forward Deployed Engineer. "The client works for me" means the client's *systems*: I built a customer-facing system that integrates with their databases, API endpoints, SharePoint and more. Those systems, and the processes around them, were built for internal teams, and much of the work was manual; safe external access is ongoing work. The talk covers the processes that had to change and evolve to handle a different way of working, and how I worked as a **positive disruptor** to help the client see the need in the first place.

## Before you submit (confirm these)

- [ ] **Numbers.** "Roughly 85 pull requests and close to 400 commits" are your **scaled estimates** (35 → 40 working days). Replace them with real totals if you have them.
- [ ] **"15–22 PRs a day."** Your notes mention this volume, but ~85 PRs over 40 days is about 2 a day. Whose PRs were these (the team's, agents', peak days)? The presentation says "peak days" until you confirm.
- [ ] **"Astra."** Is that a public tool name, or would it identify the client? If it's internal, say "one agent setup" instead.
- [ ] **Your positive-disruption story** (presentation slide 5): one approved, anonymous example of how the client came to see the need.

---

## Title options

| # | Formula | Title | Words / chars |
|---|---|---|---|
| ★ 1 | Hook: Clarifier (your pick) | **Positive Disruption: When the Client Works for Me** | 8 / 49 |
| 2 | Hook: Clarifier (your earlier version) | FDE: When the Client Works for Me | 7 / 33 |
| 3 | Hook: Clarifier, role spelled out | Forward Deployed: When the Client Works for Me | 8 / 46 |
| 4 | Imperative + literal clarifier | Be the Positive Disruptor: Lessons from a Forward Deployed Engineer | 10 / 67 |
| 5 | Contrast pair | Internal Systems, External Users: My First Time as an FDE | 10 / 57 |
| 6 | Metaphor + clarifier | Built for Insiders: Opening a Client's Systems to the Outside World | 11 / 67 |
| 7 | Sticky declarative | The Agent Said It Couldn't Open a PR. It Just Had. | 11 / 50 |
| 8 | Contrarian / imperative | Fear the Mass Merge: Draft PRs and Agents on a Client Project | 12 / 61 |

**Why #1:**
- "Positive Disruption" names what the talk is really about, and your phrase keeps the twist.
- None of the eight is close to an accepted title at any conference or year on file (highest similarity 0.38).
- None of the 880 accepted sessions mentions Forward Deployed Engineers (seven mention consulting only in passing).

**One thing to weigh:** both halves of #1 are hooks; neither names the domain (FDE, agents). The abstract carries that well, but in a schedule app where only the title shows, #4 or #5 tells people more. See the next fix below.

---

## CFP-ready block

```
TITLE: Positive Disruption: When the Client Works for Me
ALT TITLES: FDE: When the Client Works for Me
            Be the Positive Disruptor: Lessons from a Forward Deployed Engineer
            Internal Systems, External Users: My First Time as an FDE
FORMAT / TRACK: Session (45–60 min) / see the track picks below
ABSTRACT:
The client works for me. Well, their systems do, but they were never built for outsiders.

For eight weeks I worked as a Forward Deployed Engineer, embedded with a client to build a customer-facing portal on top of their databases, API endpoints, SharePoint and more. Their tooling and processes were designed for internal teams, and much of the work still ran by hand. My way of working was different: AI agents did a lot of the typing ... roughly 85 pull requests and close to 400 commits of it. Something had to change, and part of the FDE job turned out to be positive disruption: helping the client see why.

In this session, I'll walk through what that FDE work looked like and the processes that had to evolve along the way: onboarding and access, how decisions got made and written down, how work was briefed to agents, how it was reviewed and merged, and how testing fit into 30 minutes of CI.

Whether you're stepping into an FDE role or bringing agents into a team that isn't ready for them, you'll leave with a checklist of before-and-after process changes you can put to work right away.

NOTES FOR REVIEWERS:
- Based on an 8-week Forward Deployed Engineer engagement in late 2026. The client and its systems stay anonymous; visuals are approved and redacted.
- Activity figures are personal estimates (PRs opened, commits authored, PRs reviewed), not a claim of solo delivery.
- Vendor-neutral: the practices apply to any coding agent.
- Includes two short audience-participation moments; no live coding, so no Wi-Fi risk.
- [TODO: prior talks / speaking record]
```

**Checker:** 197 words (session target 130–200), 5-word hook with a turn, burstiness 0.63, three "A, B, and C" lists (at the limit), zero flagged AI words, no boilerplate, payoff line present.
- **Stir Trek** (target 100–180): 17 words over. Trimming is optional, since repeats were accepted at their original length.
- **Momentum** (150–230): inside the target.

---

## Category Ranking

### A. Content (manual)

| # | Category | W | S | Score | In this draft | Auto (KCDC Human Skills) |
|---|---|---|---|---|---|---|
| 1 | Angle | 5 | 5 | 25 | Positive disruption from inside an FDE engagement; the title twist pays off in sentence 2 | **2** ⚠ |
| 2 | Hook | 4 | 5 | 20 | "The client works for me. Well, their systems do, but…" | 4 |
| 3 | Track fit | 5 | 4 | 20 | Career/team tracks by content; the vocabulary also reads AI | 3 |
| 4 | Payoff | 4 | 5 | 20 | A checklist of before-and-after process changes | 5 |
| 5 | Title formula | 4 | 4 | 16 | Short Hook: Clarifier, but neither half names the domain | 4 |
| 6 | Evidence | 4 | 4 | 16 | 8 weeks, ~85 PRs, ~400 commits (estimates), named system types | 3 |
| 7 | Speaker voice | 3 | 5 | 15 | "Well, their systems do", ellipsis, first person | 5 |
| 8 | Specificity | 3 | 5 | 15 | Databases, API endpoints, SharePoint, 30-minute CI, five named processes | 4 |
| 9 | Humanize | 2 | 5 | 10 | Checker clean | 5 |
| 10 | Audience | 2 | 5 | 10 | "Stepping into an FDE role or bringing agents into a team…" | 5 |
| 11 | Structure & length | 2 | 4 | 8 | 197 words, at the ceiling | 5 |

**Manual 175 / 190.**

**Disagreement:** Angle is 5 by hand and 2 automated. The proxy looks for stance words in the title ("stop", "hidden", "beyond") and doesn't recognize "positive disruption" or the inversion. Trust the manual score.

**Next fix (track fit and title, gaps 5 and 4):** the title doesn't name the domain, so a reviewer skimming titles can't place the talk in a track. Two options:
- **Keep the title** and lead the abstract with "Forward Deployed Engineer". It already does that in sentence 3.
- **Use a literal clarifier where only titles show:** "Be the Positive Disruptor: Lessons from a Forward Deployed Engineer".

### B. Track (per conference)

Score = Fit × 2 + Openness + Novelty. Fit comes from the automated vocabulary match.

| Conference | Pick | Fit | Open | Novel | Score | Runner-up |
|---|---|---|---|---|---|---|
| **Stir Trek** | **Professional Growth & Leadership** | 4 | 4 | 5 | **17** | AI & ML (5, 1, 4 = 15; +46.2, but the most crowded category) |
| **Momentum** | **Career Growth** first, then AI – Dev Tools, Architecture & System Design | 4 | 4 | 5 | **17** | AI family (5, 2, 4 = 16) |
| CodeMash | **Architecture** | 4 | 4 | 5 | 17 | AI/ML (5, 1, 4 = 15); Teams & Collaboration fits the content but scores only fit 2 by vocabulary |
| KCDC | **Human Skills** | 3 | 5 | 5 | 16 | Agentic SDLC (5, 1, 4 = 15; highest bar, 122.5) |

**Best fits overall: Stir Trek and Momentum,** in their career/leadership categories. There the talk fits by vocabulary *and* faces little AI competition.

### C. Automated benchmark (vs the target track's accepted average)

| Conference · track | Total | Track avg | Δ | Fit |
|---|---|---|---|---|
| KCDC 2026 · Human Skills | 146 | 108.7 | +37.3 | 3 |
| KCDC 2026 · Agentic SDLC | 156 | 122.5 | +33.5 | 5 |
| CodeMash 2026 · Architecture | 148 | 108.9 | +39.1 | 4 |
| CodeMash 2026 · Teams & Collaboration | 138 | 103.2 | +34.8 | 2 |
| CodeMash 2026 · AI/ML | 153 | 116.1 | +36.9 | 5 |
| Stir Trek 2026 · Professional Growth & Leadership | 151 | 112.0 | +39.0 | 4 |
| Stir Trek 2026 · AI & ML | 156 | 109.8 | +46.2 | 5 |
| Momentum 2026 · Career & Leadership | 148 | 112.0 | +36.0 | 4 |
| Momentum 2026 · AI | 153 | 120.2 | +32.8 | 5 |

### How the abstract got here

| Version | What changed | KCDC Agentic SDLC Δ |
|---|---|---|
| 1 | "The client" read as the client's people (decisions, "done") | +13.5 |
| 2 | Added a turn ("But not the way it sounds") and an audience line | +26.5 |
| 3 | Corrected meaning: the client's *systems*, built for insiders | +17.5 (lost the turn) |
| 4 | Turn restored: "…but they were never built for outsiders" | +26.5 |
| 5 | Centered on positive disruption | +24.5 |
| 6 | Centered on processes that had to change, and on the FDE role; new title | +25.5 |
| 7 | Payoff noun: "a checklist of before-and-after process changes" | **+33.5** |
