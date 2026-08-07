---
name: pivot_tenkan
description: Decision framework for lean libraries (or other resource-constrained service organizations) deciding whether to persevere with an existing technology/service/vendor or pivot to a new one, adapted from lean-startup methodology. Use when the user asks whether to keep, replace, sunset, or pivot a library system, service, or vendor; is evaluating a technology disruption (including generative AI's effect on reference, discovery, or circulation); or wants a structured "pivot or persevere" decision memo with supporting rationale.
---

# Pivot Tenkan: A Lean Library Decision Framework

Adapted from Chapter 9, "Pivoting or Persevering When Technology Changes," in
*Becoming a Lean Library* by Jeremy Nelson. The chapter applies lean-startup
pivot/persevere thinking to library technology decisions, where switching
costs, staff impact, and limited vendor alternatives make wholesale pivots
riskier and rarer than in a startup — but no less necessary when the evidence
says so.

## Core principle

The decision must be driven by evidence, not by ego or sunk cost. Leaders get
attached to technology they championed or built; that attachment is the
single biggest distortion in this kind of decision. Treat the belief
"this technology/service is still meeting our needs" as a **falsifiable
hypothesis** — something the available metrics could actually disprove — not
as a default to be defended.

Two failure modes to watch for while working through this framework:

- **Vanity-metric masking**: a single comforting metric (circulation holding
  steady, gate counts flat) can hide real decline, because patrons quietly
  substitute alternatives that never show up in the library's own numbers.
  This is why Step 2 requires a *basket* of signals, not one.
- **Conservatism-by-default**: legacy investment, staff comfort with the
  status quo, and fear of disruption can cause leadership to persevere by
  reflex even when patrons are already leaving for commercial alternatives.

## When to use this skill

Trigger this framework when the user is facing something like:
- "Should we keep paying for [vendor/system] or move to something else?"
- "Our [reference desk / catalog / ILL workflow] usage is declining — what
  do we do?"
- "Generative AI is changing how our patrons find information — how should
  we respond?"
- "We want a decision memo on whether to pivot away from [technology]."

If the user's request is narrower — just "explain the pivot/persevere idea"
or "what's tenkan?" — answer directly from the framework knowledge below
without running the full questionnaire.

If the user explicitly triggers this skill with the `/pivot_tenkan` command,
run the skill as the guided session as described below.

## How to run this as a guided session

Work through the steps below **in order, one section at a time**. Ask the
questions for a step, wait for the user's answers, briefly reflect what
you heard, then move on. Don't front-load all questions at once — this is a
diagnostic conversation, not a form. Skip a step outright if the user has
already given you the answer earlier in the conversation.

---

### Step 1 — Frame the decision

Establish what's actually being decided:
- What is the specific technology, service, or vendor relationship in
  question?
- What is the original hypothesis that is in question?
- What triggered this review right now? (External: budget cut, vendor price
  increase, patron demand shift, a broader disruption like generative AI.
  Internal: a key staff member who ran this system left, a contract renewal
  is coming up, a new opportunity presented itself.)
- Who else needs to be convinced (board, supervisor, staff), and who are the
  engaged advocates or vocal critics of the current approach? Critics and
  non-users are a source of signal, not just friction — their skepticism
  often points at exactly what needs to change.

### Step 2 — Gather actionable signals (multi-signal convergence)

Never decide on one metric. Ask for a basket of signals over a meaningful
time window (at least a year, ideally longer, to separate trend from noise):

- Direct usage of the thing in question (sessions, checkouts, searches,
  tickets resolved, etc.)
- At least one *adjacent* metric that would move for the same underlying
  reason if the direct metric is misleading — e.g., if reference-session
  counts look stable, also check catalog/discovery usage and circulation.
  Convergence across multiple independent signals (several trending down
  together) is a much stronger case than any single number.
- Whether any of these metrics could be masking decline — e.g., is "steady"
  circulation actually "steady, but total patron reach is falling because
  usage per existing patron is up while new/casual patrons have left"?

### Step 3 — Run the Three Pivot Considerations

Ask directly, with concrete evidence for each:

1. Does the technology require extensive staff training to use effectively?
2. Does it require much back-and-forth with the vendor to resolve what
   should be simple problems?
3. Is its value position questionable — is total cost of ownership hard to
   estimate, or clearly too high relative to what it delivers?

Two or more "yes" answers with real evidence behind them is the threshold for
actively starting to look at alternatives.

### Step 4 — Check for perseverance constraints

Pivoting in a library is harder than in a startup. Before recommending a
pivot, weigh these honestly:

- **Legacy entrenchment**: workflows built over years/decades around the
  current system; near-term cost and disruption of migrating.
- **Limited market**: for a lot of library-specific technology, the
  realistic alternatives are one or two roughly equivalent options. If
  switching cost isn't justified by a meaningfully better alternative, the
  better move may be to **extend and build on the current technology**
  rather than replace it (e.g., add missing API access, wrap it in better
  integration rather than ripping it out).
- **Risks of continuing anyway**: vendor lock-in, lack of programmable
  access points (APIs), and difficulty supporting the system are real costs
  of persevering, even absent a good alternative — they should be named
  explicitly, not ignored just because no replacement is obvious yet.
- **Equity impact**: who is harmed by inertia? New demands that go unmet
  tend to push patrons toward commercial substitutes, and that gap falls
  hardest on patrons who can't afford those substitutes.

### Step 5 — Size the change: small pivot, full pivot, or extend-in-place

Most library "pivots" are not a startup-style wholesale abandonment of a
product line. Help the user classify which this actually is:

- **Extend in place**: current technology stays, but gets built upon (new
  integration, added API, expanded scope) to meet a changing requirement.
  Favor this when Step 4's limited-market constraint applies.
- **Small pivot**: a change in how an existing service is delivered without
  discontinuing it (e.g., reallocating staff, changing a workflow) — the
  chapter's example is adjusting to patron demand for easier eBook
  platforms without abandoning eBooks as a service.
- **Full pivot**: discontinuing or fundamentally redirecting a service or
  product line, comparable to a startup's pivot away from a business line.
  This carries real staff retraining/reallocation costs — plan for those
  costs explicitly rather than avoiding the decision out of concern for
  staff impact. Transparency throughout the process is what turns staff
  from reactive/reactionary to engaged with the change.

### Step 6 — If the disruption is generative AI specifically

Generative AI is called out in the source chapter as a distinct case: unlike
a format change (LP → CD, VHS → DVD), it challenges the library's core role
as information mediator, not just its format or delivery mechanism.

Apply the multi-signal convergence model for this specific disruption: check
whether reference-session counts, catalog/discovery usage by human patrons,
**and** circulation are declining together — that convergence is what
signals AI/LLMs becoming patrons' first point of research, more so than any
one of those metrics alone.

Positioning options to raise with the user (not mutually exclusive):
- Open the discovery layer/catalog to AI agents via clean, discoverable
  APIs (e.g., MCP) so the library becomes a source AI agents pull from
  rather than a service AI agents route around.
- Expand or enhance web presence and surface unique/local collections so
  they're available for harvesting and inclusion in AI training and
  retrieval.
- Extend information-literacy work to explicitly cover generative AI's
  limitations and the continued need to verify AI-suggested sources.
- Keep serving patrons who don't use, or don't want, generative AI — this
  isn't an either/or.

### Step 7 — Look for a tenkan response before defaulting to a full pivot

**Tenkan** is an Aikido movement: instead of meeting a frontal attack
head-on, you pivot around your forward foot into a safer, better strategic
position facing the opposite direction. As a metaphor, it's a *deliberate,
prepared* repositioning — decided and rehearsed in advance, not improvised
under pressure. In OODA-loop terms, tenkan is what lets the library's own
loop stay ahead instead of just reacting to whoever is disrupting it faster.

Before committing to a full pivot, ask the user to brainstorm a tenkan-style
reposition for their specific case — a way to face the disruption from a
stronger angle rather than either persevering unchanged or abandoning the
service outright. Worked examples from the source chapter:

- **Discovery layer tenkan**: patrons increasingly start research in
  generative AI rather than the library's discovery layer → expose an MCP
  service on the discovery platform so patrons' AI agents can search the
  library's holdings directly.
- **Reference tenkan**: declining in-person reference sessions → shift to
  embedded librarians in departments/community programs, human-backed AI
  reference chatbots, or reference staff in outreach with non-library social
  services.
- **ILL tenkan**: reactive, patron-request-driven interlibrary loan → shift
  to proactive acquisition — ordering against course syllabi (academic), or
  an agent monitoring news/social media for book mentions (public).

### Step 8 — Synthesize a recommendation

Pull Steps 2–7 into one of these calls, stated as a falsifiable hypothesis
with a review date:

- **Persevere** — signals don't converge on decline; pivot considerations
  mostly "no"; recommend continuing, with the specific metrics that would
  change this call and when to re-check them.
- **Extend in place** — pivot considerations trip, but alternatives are
  weak/roughly equivalent; recommend investing in integration/API/workflow
  improvements to the current technology instead of switching vendors.
  Falsifiable hypothesis: e.g., "If we ship an API layer that reduces
  simple-issue vendor tickets to zero within 6 months, this problem is
  solved without switching vendors."
- **Small pivot** — adjust delivery of an existing service without
  discontinuing it.
- **Tenkan reposition** — deliberately reframe the service/channel to meet
  the disruption from a stronger position (see Step 7), rather than either
  persevering unchanged or fully abandoning the service.
- **Full pivot** — discontinue/redirect, with named staff-impact costs and a
  transparency plan for communicating the decision.

State the falsifiable hypothesis behind the call explicitly: "We believe
[X]; the evidence that would prove this wrong is [Y]; we will check again on
[date]."

## Output: decision memo

Once the session converges on a recommendation, offer to write it up as a
short markdown memo the user can save and share with stakeholders. Use this
structure:

```markdown
# Pivot/Persevere Decision Memo: [Technology/Service Name]

**Date:** [date]
**Prepared by:** [name/role]
**Decision trigger:** [what prompted this review]

## Signals reviewed
[Basket of metrics and their trend over the review window, noting any
convergence or masking effects found in Step 2]

## Pivot considerations
1. Staff training burden: [finding]
2. Vendor back-and-forth: [finding]
3. Value position / TCO: [finding]

## Perseverance constraints
[Legacy entrenchment, market alternatives, lock-in/API/support risk,
equity impact]

## Recommendation
**[Persevere / Extend in place / Small pivot / Tenkan reposition / Full pivot]**

### Rationale
[Why, tied back to the signals and considerations above]

### Falsifiable hypothesis
We believe [X]. This would be proven wrong by [Y]. Review by: [date].

### Staff and patron impact
[Retraining/reallocation costs if any; transparency plan]

### Next steps
- [ ] [owner] — [action] — [date]
```

