# Positive Disruption: When the Client Works for Me

Reworked presenter guide. CFP title, abstract and track picks: [cfp.md](cfp.md).

## What changed from the original

| Original | Reworked |
|---|---|
| "My First Time as a Forward Deployed Engineer" | **"Positive Disruption: When the Client Works for Me"**: my work as an FDE, making a client's internal systems work for an outside audience |
| Opens with a definition of FDE | Opens with a real moment: the agent that said it couldn't open a PR it had just opened |
| No theme beyond lessons learned | **My work as an FDE** is the center. Positive disruption (new slide 5) and the **processes that had to change** for a different way of working are how that work played out. Every practice slide names its process change, from → to |
| Project outline in one line (portal; UI, API, tests) | The integration landscape gets its own slide: databases, API endpoints, SharePoint, manual internal processes, and safe external access still in progress |
| Intent mentioned on slide 1, then scattered | **Intent, intent, intent** is the spine. Every section asks whose intent is at risk: business, agent or client |
| Lessons in roughly engagement order | Three acts: **Before the code → Working with agents → Shipping it** |
| Heavy hedging in the notes ("my notes show", "an invented example") | One disclosure up front; the notes are written to be spoken, in the first person |
| Targeted Adjustments partly woven in | Each adjustment has a home slide (see the map at the end) |
| 16 content slides + Q&A | 17 content slides + Q&A, retimed: **42 minutes + 6 for questions = 48** |

## Before you present (confirm)

- [ ] **"15–22 PRs a day"** (slides 10 and 12). Your totals estimate ~85 PRs over 40 working days, about 2 a day. If 15–22 is peak days, the team, or agent-opened PRs, say which. Until then the slides say "on peak days".
- [ ] **"Astra"** (slide 9). Fine to name publicly, or does it identify the client? If not, say "one agent setup we used".
- [ ] **Activity numbers** (slide 3) are scaled estimates.
- [ ] **Your positive-disruption story** (slide 5): add one approved, anonymous example. Swap in real totals if you have them.
- [ ] All screenshots and images are approved and redacted.

---

## Presenter guide

**Audience:** Engineers, tech leads, and anyone who works with customers or hands work to AI agents. No knowledge of the project is needed.

**Length:** 48 minutes: 42 for the talk and two short participation moments, 6 for questions.

**Disclosure boundary:** The talk gives a high-level outline of the project and personal activity estimates. It doesn't name the client or show its systems, requirements, designs, data, internal links or costs. Scenarios marked *illustrative* are composites, not accounts of specific events. Use only approved, redacted visuals, and check anything you add on the day.

**Arc:**

| Act | Slides | Minutes |
|---|---|---|
| Opening | 1–5 | 12 |
| Act 1: Before the code | 6–8 | 9 |
| Act 2: Working with agents | 9–11 | 8 |
| Act 3: Shipping it | 12–15 | 9 |
| Practice and close | 16–17 | 4 |
| Questions | 18 | 6 |

---

## Slide 1: Positive Disruption: When the Client Works for Me

**Time: 2 minutes**

> "I can't open a pull request from here."
> *(It had just opened one.)*

### Speaker notes

The agent told me it couldn't open a pull request. It had just opened one.

That was my first engagement as a Forward Deployed Engineer: eight weeks, a client I'd never worked with, code I'd never seen, and a lot of AI agents doing a lot of the typing.

The title sounds backwards. "The client works for me." The client is the customer, right? But I mean their *systems*. I was building a customer-facing portal on top of the client's existing databases, API endpoints, SharePoint and more. All of it was built for internal teams. My job was to make those systems work for me, and for people outside the company, without breaking anything inside it.

And their processes were built the same way: for internal teams, at the pace of people doing things by hand. I showed up with a different way of working, with agents doing a lot of the typing. Something had to change. So, this talk is about my work as an FDE: the processes that had to change and evolve to handle that way of working, and how I worked as a positive disruptor to help the client see the need in the first place.

---

## Slide 2: What an FDE actually does

**Time: 2 minutes**

| From | To |
| --- | --- |
| Learning one codebase | Learning a codebase *and* how the client works |
| Receiving a task | Helping make the task clear |
| Completing a change | Showing the change solves the right problem |
| Working within a team | Working across team and customer boundaries |

### Speaker notes

A Forward Deployed Engineer works close to the people who need the solution. You learn their environment, help clarify the problem, build the software, and check that it works for the people who'll use it. The details change by organization, so this is my experience, not a definition.

Engineering didn't become less important. The context around it became part of the job. Who can answer a question about a requirement? Which document is current? What does success look like to the person who'll use it? Those are engineering questions, because the answers change what we build and how we test it.

And I don't make the client's decisions. I make the uncertainty visible, so the people who own those decisions can make them quickly.

---

## Slide 3: Making their systems work for me

**Time: 2 minutes**

- A customer-facing portal on top of the client's **databases, API endpoints, SharePoint** and more
- Tooling built for **internal** processes, many of them still **manual**
- **Safe external access** to those systems: work in progress, then and now
- 8 weeks · UI, API and tests · ~85 PRs opened · ~389 commits · ~91 PRs reviewed *(estimates)*

### Speaker notes

Here's the shape of it, kept deliberately high-level. The portal sits in front of systems the client already had: databases, API endpoints, SharePoint, and more. Every one of them was built for people inside the company, and a lot of the processes around them were still done by hand.

That's the meaning of the title: the client's systems had to start working for an outside audience, through my portal. Safe external access isn't a one-sprint job. The work was going on while I was there, and it still is. Their processes had the same shape as their systems: built for the inside. My part as the FDE wasn't to force changes. It was to help the client see why they mattered, which is where we're going next.

The numbers are personal estimates, scaled from 35 working days to the full 40. They count different things (PRs opened, commits, reviews), so don't add them up, and they're not a claim that I worked alone. They're here to show the volume, and why coordination and review turned out to be half the job.

---

## Slide 4: Intent, intent, intent

**Time: 3 minutes**

1. **Business intent:** why the client wants this
2. **Agent intent:** what the agent was actually told to do
3. **Client outcome:** what the user can do when it ships

> Completing the task is not the same as delivering the outcome.

### Speaker notes

If you remember one word from today, make it *intent*. Intent, intent, intent.

There are three translations, and each one can lose something. The business has a reason for the request. Someone turns that into a task. Then I turn the task into instructions for an agent. Every hop is a chance for the reason to fall out. You end up with code that does exactly what it was told, and a client who says "that's not what we meant."

So, the job is keeping the three lined up. Every section from here maps back to one of them. Before the code, it's business intent. Working with agents, it's agent intent. Shipping it, it's the client outcome.

---

## Slide 5: Be a positive disruptor

**Time: 3 minutes**

- Their tools work, for the people inside. **Start with respect.**
- **Make the friction visible:** onboarding gaps, disagreeing sources, manual steps, written down
- **Show, don't pitch:** a light demo of one working path, no code freeze
- **Make it easy to say yes:** small steps in draft PRs that can be reviewed and reversed
- **Leave it better:** setup and onboarding docs the next person can use

### Speaker notes

This is what the talk is really about. An outsider who walks in and says "your systems are wrong" gets politely ignored. That's not disruption; it's noise. Positive disruption is helping the client see the need for change themselves, and making that change feel safe.

Start with respect. Their tools work, for the people they were built for. My job wasn't to judge that. It was to show what changes when the audience is on the outside.

So, make the friction visible. Every onboarding gap, every place the sources disagreed, every step someone did by hand, written down where the client could see it. Then show instead of pitch: a light demo of one path working, from a branch, without freezing anyone's code. Keep each step small and reviewable, so saying yes doesn't feel like a leap. And leave the place better than you found it.

*[Your story: the moment the client saw the need for safe external access, or a step that helped them get there. Keep it approved and anonymous.]*

Everything after this slide is a piece of my FDE work where a process had to change. Each one has a from → to at the top.

---

## Act 1: Before the code

## Slide 6: Onboarding is delivery

**Time: 3 minutes**

> **Process change:** Setup is a pre-step before the real work → onboarding is tracked delivery work that leaves docs behind

- Access and setup take real time out of a short engagement
- A small first task exposes the gaps fastest
- Write the answer where the next person will find it

### Speaker notes

On a short engagement, onboarding isn't a pre-step; it eats into delivery. Documentation and setup information were thin, so every question cost more than it should have.

I started treating onboarding as work with a visible outcome. Can I reach the systems I need? Can I run the app? Can I run one focused test? Can I find the person who owns a decision? If the answer's no, that's a blocker, and it gets the same attention as a broken feature.

The best trick I found: pick a small first task that goes through the whole normal path. Understand a need, make a change, run the checks, get feedback. It tells you more than any setup script.

And when I found an answer, it went somewhere the team could maintain, not just my notes. By the end, that turned into a solid local setup and real onboarding documentation. More on that at the close.

---

## Slide 7: When the sources disagree

**Time: 3 minutes**

> **Process change:** Whichever source looks newest wins → name the gap, the owner decides, record it with a way to check

- Design, existing code and written requirements may each say something different
- No source wins by default
- Name the difference → find the owner → record the decision and how to check it

### Speaker notes

The code, the designs and the documentation didn't always agree, and there was no rule for which one wins. Integrating with internal systems made it worse: each system had its own idea of how the process worked.

*Illustrative:* the design shows a button enabled. The existing app disables it in some cases. The requirement just says "the user can submit a request." Each tells you something; none answers the question. If I pick the design because it's newer, or the code because it already exists, I've made a decision that belongs to the client.

So, I name the difference, explain what it means for the user, and ask the owner to decide. Then I capture the answer, with a way to verify it, so the next change doesn't depend on someone's memory.

Not every mismatch needs a meeting. Size the decision to the cost of getting it wrong.

---

## Slide 8: Write the intent down

**Time: 3 minutes**

> **Process change:** Requests live in tickets and chat → the application's intent is written in the repo, for people and agents

- Who needs the change?
- What should they be able to do?
- What happens when it doesn't work?
- What evidence will show that it works?

### Speaker notes

"Add a submit button" tells an agent almost nothing about what happens after the click.

*Illustrative:* compare "a user can submit a valid request, see that it's in progress, and know whether it worked or needs another try." Now the business recognizes the outcome, and an agent has something to build toward.

Failure paths matter most here. The connection drops? The user clicks twice? What stays on screen? I don't have to invent those answers, but I do have to ask, before the agent invents them for me.

Then write the application's intent somewhere the team and the agents can both reference. Not a chat thread. A document in the repo that an agent can read at the start of every task. This is the step that made everything after it work.

---

## Act 2: Working with agents

## Slide 9: Pick models and agents by evidence, not hype

**Time: 2 minutes**

> **Process change:** Adopt the newest model → choose by observed results per type of work, and share what you find

- Watch what's working and how it performs; don't jump on the bandwagon
- Judge agents by the type of work: **external** (client-facing) · **team** (shared code) · **personal** (exploration, helpers)
- Share findings; don't keep them

### Speaker notes

AI was a big part of this engagement: exploring, making bounded changes, addressing review feedback, chasing failures. And every week there was a new model everyone said was better.

I learned not to jump. Watch which model is working for *this* task, how it performs, and where it needs babysitting. Compare on real work, not on announcements.

It also helped to judge agents by the type of work. Client-facing changes get the most scrutiny. Shared team code next. My own exploration and helper scripts can tolerate more mess.

And share what you find. One example: Astra occasionally got its sub-agents stuck in a loop. *[Confirm the name is OK to say publicly.]* Once one of us spotted that, telling the team saved everyone from rediscovering it the hard way. A finding you keep to yourself is a bug everyone else hits later.

---

## Slide 10: Brief the agent like a contractor

**Time: 3 minutes** *(includes 45 seconds of participation)*

> **Process change:** "Make this work" → a bounded brief, with approved images on the card, at the end of the cycle, and on the PR

> Implement the agreed behavior for `<task>`. Stay within the stated scope.
> Use the attached, approved image for context. Run the checks that cover
> the intended outcome. Report assumptions, results and blockers.
> Keep it a draft pull request; do not merge.

**Images at three points:** on the issue card (to orient the agent) · at the end of the development cycle (to show the result) · on the PR (to show the work done)

### Speaker notes

This is a template, not a prompt from the project. Name the agreed behavior. Set the scope: what changes and what doesn't. Ask for checks that match the behavior. Say whether it may commit, push or open a PR. Then ask for assumptions and blockers; that report is where your review starts. It isn't proof on its own.

Images were the unexpected win. On peak days with 15 to 22 PRs moving *[confirm whose PRs]*, I put an approved image in three places. On the issue card, so the agent sees the target. At the end of the cycle, to capture what was actually built. And on the PR, so a reviewer sees the result in seconds. The image supports the written intent; it never replaces it.

**Participation (45 seconds):** Think of an instruction you gave an agent that was too broad. *[Pause.]* Anyone want to share one boundary you'd add now? *[Take one answer, then move on.]*

---

## Slide 11: When the agent argues

**Time: 3 minutes**

> **Process change:** Believe the agent's account → verify permissions and environment; restart clean when it's stuck

- "I can't open a PR / commit / run Playwright / access the internet" → **check, don't believe**
- Stuck or dumb today? Cut your losses: **start fresh**, without the old session's baggage
- Check real permissions (updating a branch on an active PR) and tools (Cloudflare Browser Run for page content)
- Local for tight feedback; cloud for bounded tasks; **verify every handoff**

### Speaker notes

Back to the opening. Agents would tell me they couldn't open a PR, commit to a branch, run Playwright, or reach the internet, often right after doing exactly that. So, check the actual permissions and environment before you accept the claim.

Sometimes an agent just gets dumb for the day. Arguing doesn't fix it. Cut your losses and start a fresh session with a clean, clear task. And don't point the new agent at the old conversation: that drags the confusion along.

Sometimes it really is permissions. One I didn't see coming: the agent couldn't update a branch on an active PR. *[Your notes say "co-worker got me": tell that part your way.]* And where browser access was the blocker, adding Cloudflare Browser Run got the page content.

On local versus cloud: local when I need tight feedback and to investigate as I go; cloud for well-bounded tasks. Either way, compare the handoff summary with the actual branch and checks. A session label tells you nothing about what was validated.

---

## Act 3: Shipping it

## Slide 12: Fear the mass merge

**Time: 3 minutes**

> **Process change:** Merge when it passes; freeze code for demos → draft PRs, one verified merge at a time, light demos, talk all day

- Keep work as a **draft PR** until it's genuinely ready
- Parallel branches collide on shared files and unagreed contracts
- Integrate one verified change at a time
- Demo light: show one task and its evidence, **no code freeze**
- Standup is the start of the day's communication, not the end

### Speaker notes

With agents, it's easy to have a dozen branches going. It's also easy to end the week with a pile of "done" work that breaks the moment it lands together. I learned to fear the mass merge.

Two tasks that look independent both touch the same shared component. Each passes its own tests; combined, they fail. Another depends on a contract nobody's agreed yet. So, everything stays a draft PR until its intent, evidence and integration state are ready. Then merge one verified change at a time, and let the next branch catch up to the new state.

Demos follow the same rule: keep them light. Show one bounded task and its evidence from a working branch. Don't freeze the code to make a demo pretty; that stalls delivery and suggests a quick run is production-ready.

And the FDE team has to talk all day. Standup is just the start: blockers, decisions, what the agents are doing. That's how parallel work stays parallel instead of colliding.

---

## Slide 13: Review is a decision, not a button

**Time: 2 minutes**

> **Process change:** Review the final PR → review the agent's intent and progress the whole way

- Review the agent's **intent and progress**, not only its final PR
- Check each comment against the agreed behavior
- Fix what's real; explain what doesn't apply, with evidence
- Verify the latest change before resolving

### Speaker notes

Automated review finds real issues. But review isn't a button you press at the end. It's a decision you make the whole way through.

I learned to watch how the agent approached a task, not just what it handed back. If you catch its assumptions early, you correct course early. If you wait for the PR, you're reviewing a finished misunderstanding.

For each comment, ask: does it identify a failure in the agreed behavior? Is it about the current code? Does the fix create a new problem? An agent can investigate and prepare a fix, but a comment isn't resolved just because something changed.

If it's real, fix it and run the checks that cover it. If it doesn't apply, say why, with evidence. The goal isn't the most comments closed. It's a change the next person can trust and understand.

---

## Slide 14: Test to intent in 30 minutes

**Time: 3 minutes**

> **Process change:** Run everything (it doesn't fit) → end-to-end tests for intent only; everything else pushed down; gaps reported

- Document the application's **intent**
- Keep the end-to-end tests (the slowest) for that intent only
- Push everything else down: integration → component → unit
- Report what didn't run: **"not verified" beats a hidden gap**

### Speaker notes

We had about 30 minutes of testing on PR creation, on changes and on merge. You can't run everything in that window, so we had to decide what matters.

Here's the pattern. Write down the application's intent: the handful of user outcomes that must never break. End-to-end tests are the slowest, so they're reserved for enforcing that intent. Everything else gets pushed down to integration, component and unit tests, where feedback is fast.

*Illustrative:* a test proves the request returns success. A walkthrough shows the user never sees a confirmation and can't tell whether it's safe to try again. Both matter, and only one of them is a unit test.

And when something can't run, say so. "Not verified" is more useful than a green check that hides the gap.

---

## Slide 15: Let agents dig through history

**Time: 1 minute**

> **Process change:** Rely on memory → agents mine closed PRs, commits and archived sessions

- Closed PRs, merged **and abandoned**
- Every commit, one at a time
- Archived agent sessions
- The summary is a lead, not evidence

### Speaker notes

One of the best uses of agents had nothing to do with writing code. Agents are tireless at deep dives. Point one at the closed PRs, including the abandoned ones, which often explain why something *isn't* built a certain way. Have it walk the commits one by one. Have it read archived sessions to recover what an earlier agent was thinking.

That's how you recover intent that nobody wrote down. But treat the summary as a lead. Check the PR, the commit or the session it points to before you act on it.

---

## Slide 16: Practice: find the missing agreement

**Time: 2 minutes**

*Illustrative:* a team asks an agent to "add a confirmation" to a form. The design and the existing behavior don't match.

1. What must the client decide before implementation?
2. What evidence would you ask for?
3. What should the agent be allowed to change?

### Speaker notes

Give the room one minute with a neighbor, then take two answers and connect them back.

Things to listen for: What triggers the confirmation? Does it mean "accepted" or "completed"? What if the response is lost? Who decides when the design and the current behavior differ? For evidence: a test of the response plus a walkthrough of what the user sees. For scope: implement the agreed behavior and its tests, but don't touch unrelated copy and don't publish the branch.

The point: one short request hides three kinds of uncertainty. What it should do, how you'll prove it, and what you're allowed to touch. Resolve all three before you call it done.

---

## Slide 17: The processes that changed

**Time: 2 minutes**

1. Disrupt positively: make the need visible; show, don't pitch.
2. Make onboarding and access visible work.
3. Let the owner decide; record the decision.
4. Brief agents with intent, boundaries and evidence.
5. Draft PRs, one verified merge at a time.
6. Test to intent, and report the gaps.

### Speaker notes

After eight weeks, the project wrapped with a solid local setup and onboarding documentation, so the next person doesn't repeat my discovery work.

I also left with more appreciation for what's possible with the blinders off: tokens and a clear task. When the access was right and the intent was written down, the agents moved fast.

So, back to the title. The client's systems, and the processes around them, were built for the people inside. My way of working, agent-driven and customer-facing, didn't fit. Getting those systems to work for me, and for the customers on the other side of the portal, meant evolving the processes: onboarding, decisions, briefs, merges, review and testing.

That's the FDE job as I lived it. Build the thing, yes. But also be the positive disruptor: respect what's there, make the need visible, show instead of pitch, make yes easy, and leave it better. That work isn't finished, and I think that's normal.

---

## Slide 18: Questions

**Time: 6 minutes**

- Where does uncertainty slow your team down?
- What evidence makes you trust an AI-assisted change?
- What would make onboarding easier for the next engineer?

### Speaker notes

If the room is quiet, use a prompt from the slide. Keep examples general; if a question needs client details that aren't approved, answer at the level of the lesson. Close at 48 minutes. If there are no questions, ask everyone to pick one practice to try on their next task.

---

## Where each Targeted Adjustment landed

| Adjustment (your notes) | Slide |
|---|---|
| Images on the issue card, at end of cycle, and on the PR; 15–22 PRs a day | 10 |
| Intent, intent, intent: agent, business, client | 1, 4 (spine of the talk) |
| Watch the models; don't jump on the bandwagon | 9 |
| Evaluate agents by external / team / personal; share findings (Astra loops) | 9 |
| Lighter demo, no code freeze | 12 |
| Fear the mass code-merge; draft PRs | 12 |
| Deep dives: closed PRs (merged or abandoned), commits, archived sessions | 15 |
| Review is a decision; monitor the agent to capture its intent | 13 |
| 30-minute testing limit; e2e to intent, push the rest down | 14 |
| Arguing with agents: can't-open-PR claims, start fresh, permissions, Cloudflare Browser Run | 1, 11 |
| The FDE team works closely; standup is just the start | 12 |
| Conclusion: 8 weeks, local setup, onboarding docs, blinders off | 17 |