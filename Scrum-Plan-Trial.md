# Five-person development team: six-week Scrum trial

Use two-week sprints for three cycles. Replace the existing recurring development meetings with the calendar below. The aim is to finish useful work while making meeting time predictable.

Scrum supplies the framework: a Product Owner, Scrum Master and Developers; a product backlog; a sprint goal and plan; recurring planning, daily coordination, review and retrospective; and a shared Definition of Done. [Official Scrum Guide](https://scrumguides.org/scrum-guide.html).

The short agendas, GitHub setup, capacity buffer and facilitation rules below are proposed team settings, not prescribed Scrum rules. Refinement is an ongoing activity; its scheduled session here is our convenience. Combining product ownership and facilitation is a pragmatic starting arrangement to revisit during the trial.

## Responsibilities

| Responsibility | Starting arrangement |
|---|---|
| Product priorities | Ivan maintains the ordered backlog, explains the user need, and resolves scope and priority questions. |
| Facilitation and process improvement | Ivan runs the timer, protects the agenda, helps remove impediments and follows through on process improvements. Name a backup facilitator. |
| Technical delivery | Developers decide implementation, size the work, select a feasible amount and coordinate who does what. Identify a technical decision owner when an issue needs one. |
| Issue coordination | Each selected issue has one assignee responsible for keeping its status and next action current. Others can collaborate. |
| Meeting record | Rotate a note-taker. Record decisions and actions in GitHub during the meeting. |

Product ownership does not include setting developers' estimates. Facilitation does not require Ivan to resolve every technical choice. At the retrospective, explicitly invite feedback on facilitation; a developer can lead that portion.

Write one medium-term product goal in the project's README. For example: “Enable agency performance staff to explore strategic priorities and trace results to their source documents.” Then choose a smaller, demonstrable sprint goal, such as: “An agency user can filter objectives by agency and open the supporting source.” These are examples to adapt.

## Calendar

Use a consistent overlap window that respects part-time schedules. Confirm actual availability before setting recurring times. Part-time participants attend on their scheduled workdays and leave handoff notes before planned absences; do not require attendance on nonworkdays.

| Meeting | Cadence | Limit | Participants | Required output |
|---|---|---:|---|---|
| Sprint planning | Week 1, Monday | 45 min | All five | One sprint goal, feasible issue selection and initial delivery plan |
| Daily coordination / Daily Scrum | Every working day | 15 min | Developers working on sprint items; Ivan facilitates during the trial | Updated plan and named blocker follow-ups |
| Backlog refinement | Week 2, Wednesday | 30 min | All five initially | Next three priority issues clarified or assigned a specific follow-up |
| Sprint review | Week 2, Friday | 30 min | Team plus relevant users/stakeholders | Feedback and decisions about what to do next |
| Retrospective | Week 2, Friday, after review | 30 min | Team only | One process experiment, owner and evaluation date |

For someone attending everything, this is 285 minutes per two-week sprint, or approximately 2 hours 23 minutes per week. It assumes ten working days and excludes any necessary technical working sessions. Track those sessions too so shorter recurring meetings do not hide an increase in total meeting time.

Developers use daily coordination to organize their work together. Ivan's role is to keep the time and help clear impediments; participants should address one another. Stakeholder reporting belongs in the review or written updates.

## Timed agendas

All timestamps are elapsed minutes. Put the agenda and relevant GitHub links in the calendar invitation. Screen-share the board or issue being discussed.

### Sprint planning — 45 minutes

Beforehand: Ivan orders the top candidate issues at least one business day ahead. Developers read them, flag major unknowns and enter availability. Candidates need enough detail to support a useful planning conversation.

| Time | Activity |
|---|---|
| 00:00–05:00 | State the proposed sprint goal and why it matters. |
| 05:00–10:00 | Confirm actual availability, leave, support obligations and dependencies. |
| 10:00–25:00 | Developers select a feasible set of issues with Ivan. Resolve scope trade-offs. |
| 25:00–40:00 | Developers outline the delivery sequence, initial tasks, review needs and dependency owners. |
| 40:00–45:00 | Confirm the goal, initial assignees, success evidence and any immediate follow-ups. |

Start with a capacity buffer of roughly 20% after known absences and meeting time, then adjust from experience. Treat it as an initial planning assumption. Avoid filling the sprint with unresolved design questions: narrow the delivery scope or create a bounded discovery issue. If a critical unknown prevents a credible goal, schedule a focused follow-up with its owner rather than pretending planning is complete.

### Daily coordination — 15 minutes

Beforehand: update the board; a comment is needed only when a change, blocker, handoff or decision needs explanation.

| Time | Activity |
|---|---|
| 00:00–02:00 | Check the sprint goal and any new threat to it. |
| 02:00–10:00 | Walk blocked items first, then items awaiting review, then active work. What needs to move today? |
| 10:00–13:00 | Agree on reviews, pairing, handoffs and changes to today's plan. |
| 13:00–15:00 | Confirm blocker owners and separate follow-ups; end. |

Discuss the work on the board. If an issue requires more than two minutes of diagnosis, name the people who will work on it and when they will report back. An urgent blocker should be raised as soon as it appears, without waiting for this meeting.

### Backlog refinement — 30 minutes

Beforehand: select the next three issues. Each has a draft problem statement and acceptance criteria.

| Time | Activity |
|---|---|
| 00:00–03:00 | Confirm which three issues most need clarification. |
| 03:00–11:00 | Issue 1: clarify outcome, boundaries, acceptance checks and unknowns. |
| 11:00–19:00 | Issue 2: same questions. |
| 19:00–27:00 | Issue 3: same questions. |
| 27:00–30:00 | Mark each Ready or assign a named follow-up and date. |

Ask the developers whether each item fits comfortably within a sprint. Aim for issues that take roughly one to three working days of effort where feasible. Split larger items into independently verifiable outcomes. The team can refine asynchronously between sessions.

### Sprint review — 30 minutes

Beforehand: identify the completed outcomes to inspect and invite people who can give useful feedback. Use the running product, test evidence or a concrete deliverable.

| Time | Activity |
|---|---|
| 00:00–03:00 | Restate the sprint goal and its result. |
| 03:00–18:00 | Demonstrate completed work against its acceptance criteria. |
| 18:00–26:00 | Discuss stakeholder feedback, changed needs and implications. |
| 26:00–30:00 | Capture resulting backlog and priority decisions with owners. |

Report incomplete work transparently without presenting it as completed. Reprioritize unfinished issues deliberately. The review is not an additional release-approval gate; follow the team's existing release process.

### Retrospective — 30 minutes

Beforehand: bring meeting duration, sprint goal result and examples of blocked or carried-over work.

| Time | Activity |
|---|---|
| 00:00–05:00 | Quietly write what helped and what wasted time. |
| 05:00–15:00 | Group observations and discuss the biggest source of friction. |
| 15:00–23:00 | Choose one process change to test next sprint. |
| 23:00–30:00 | Name its owner, success signal and review date; check the previous experiment. |

Keep the discussion about working conditions and practices. Use the team's internal notes for candid retrospective material; only put agreed operational actions in the project.

### Technical decision session — 25 minutes, only when needed

Invite only the necessary people. Link an issue stating the decision, options and a recommendation before scheduling. One owner is responsible for reaching or escalating the decision.

| Time | Activity |
|---|---|
| 00:00–03:00 | State the decision, constraints and decision owner. |
| 03:00–10:00 | Compare options and available evidence. |
| 10:00–20:00 | Resolve the material trade-offs. |
| 20:00–25:00 | Record the decision and rationale, or name the missing evidence, owner and deadline. |

This is a team working practice, not an additional Scrum event. Pairing and debugging may need longer work blocks; keep them purposeful, include only necessary participants and count their meeting cost honestly.

## Timer and facilitation rules

1. Start on time. Late arrivals catch up from the issue and notes.
2. Every agenda item has a question to answer or an output to produce.
3. Start a visible countdown for each segment. Give a one-minute warning.
4. At the bell, record a decision, narrow the question, or create a follow-up. Do not silently extend the segment or meeting.
5. A deferred topic must include the question, GitHub link, owner and next update date. The owner works asynchronously or convenes the people needed.
6. Use the final segment to read back actions and owners. End early when the output is complete.
7. Apply the same time limit to Ivan's contributions. The backup facilitator can interrupt him.
8. Urgent incidents can require an explicit change of plan. State the reason, release unnecessary attendees and record the exception.

Useful facilitation phrases:

- “What decision do we need from this discussion?”
- “We have one minute left. Can we decide, or what evidence is missing?”
- “That needs a technical session. Who owns it, and when will the issue be updated?”
- “We've reached the time limit. I'm recording the follow-up and moving us on.”

## GitHub setup

Create one GitHub Project for the team's work, including issues from multiple repositories if necessary. Use the board as the meeting agenda and current record of delivery.

| Field | Starting values / rule |
|---|---|
| Status | Backlog; Ready; In progress; In review; Done |
| Assignee | One coordinating owner for each selected issue |
| Sprint | Iteration field with two-week durations |
| Priority | P0 = immediate interruption; P1 = next; P2 = later |
| Labels | feature, task, bug, discovery; blocked when applicable |

Within a priority, Ivan orders issues. Keep sizes informal during the trial; the developers need to agree the work is feasible, but story points are optional. GitHub supports configurable iteration fields, including current-iteration filters. [GitHub iteration documentation](https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields/about-iteration-fields).

Create two views:

- **Current sprint:** board grouped by Status, filtered to the current iteration.
- **Backlog:** table of candidate work, ordered by priority and product need.

Keep a blocked item in its actual workflow column, add the blocked label and comment with the blocker, next action and escalation owner. This preserves visibility into where work is stuck. Initially aim for one active implementation issue per developer; help finish or review work before starting more. A blocked item still counts as active; make exceptions explicit.

Use a parent issue for an outcome that needs several tickets, and linked sub-issues for the deliverable pieces. Keep nesting to one level during the trial. [GitHub sub-issue documentation](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/adding-sub-issues).

### Issue structure

Each work issue should answer these questions:

| Section | Required content |
|---|---|
| Title | Specific verb and outcome, such as “Filter objectives by agency” |
| Problem and value | Who needs this, what is difficult now and what improves? |
| Scope | What is included and what is explicitly excluded? |
| Acceptance criteria | Observable checks that establish completion |
| Verification | How and where the checks will be run; evidence to attach |
| Dependencies / open questions | Linked blockers and who will resolve them; “None” is valid |
| Implementation notes | Optional developer-owned approach and task breakdown |

Keep owner, status, sprint and priority in GitHub fields rather than duplicating them in issue prose. Titles like “Work on login” or “Improve extraction” need a smaller, testable outcome before selection.

For bugs, capture the environment, reproduction steps, expected behavior, actual behavior, impact and evidence. For discovery, specify the decision it will enable, time budget, evidence to collect and required output. Example: “Evaluate two ways to ingest large plans; budget one developer-day; deliver a recommendation, sample results and follow-up tickets.” Time expiring does not prove the question is answered; document what is still unknown and obtain an explicit reprioritization before continuing.

### Example work issue

**Title:** Filter strategic objectives by agency

**Problem and value:** Agency performance staff need to find their agency's objectives without scanning the full corpus.

**Scope:** Add an agency filter to the objectives view using the existing agency mapping. Exclude bureau-level filtering and changes to extraction.

**Acceptance criteria:**

- Selecting an agency shows only objectives associated with that agency in the agreed test dataset.
- Clearing the filter restores the complete list.
- The no-results state explains that no objectives match.
- The filter can be operated using a keyboard.

**Verification:** Check two agencies with known mappings and a no-results case in staging; attach the result and the tested dataset/version to the issue.

**Dependency:** Confirm the existing agency mapping before selecting the issue for a sprint.

### Ready and Done

**Ready** means the outcome, boundaries and acceptance checks are understandable; important dependencies are known; and developers believe the issue fits in the sprint. This is a local selection checklist. Urgent incident response can begin before the ticket is fully written; capture the essential record as soon as practical.

**Done** means the acceptance checks are satisfied and evidence is linked. For code changes, review is complete, the change is merged, required checks pass and behavior is verified in the agreed environment, initially staging. Update relevant documentation when behavior or operations change. For research or documentation, link the deliverable and record its review. Apply organizational quality requirements as a minimum. Record production deployment separately if it follows later.

If merging a pull request automatically closes an issue before verification, remove the automatic closing keyword or adjust the workflow. Do not let automation label incomplete work Done.

### Changes during a sprint

Ivan and the developers assess incoming urgent work together. Record why it matters now, what work is displaced and how the sprint goal is affected. Preserve the goal when renegotiating scope. If the goal has become obsolete, explicitly reset the sprint through the Product Owner rather than hiding the change. Other ideas enter the ordered backlog.

## Starting and evaluating the trial

Use a one-time 45-minute setup meeting: 00:00–10:00 agree on responsibilities and timer rules; 10:00–20:00 confirm the board and Done criteria; 20:00–35:00 clarify the top candidate issues; 35:00–45:00 confirm availability, the recurring calendar and setup owners. Planning happens after candidates have been prepared.

At the end of each sprint, record:

- Percentage of meetings ending within the scheduled time. Starting target: at least 90%.
- Total meeting minutes, including technical follow-ups; compare with a recent representative week if records are available.
- Sprint goal achieved: yes/no, with evidence and explanation.
- Carryover and blocked work: what caused it and what to change. Do not use ticket counts to compare people.
- A quick team rating: did the structure make it easier to focus and finish work?

Make one adjustment per retrospective. After six weeks, decide whether to keep the cadence, change meeting lengths or address a specific availability problem. If the team chooses to replace daily coordination with asynchronous updates or fewer meetings, describe that honestly as an adaptation of Scrum and measure whether handoffs and blockers still move promptly.

## Starter kit installation

The accompanying ZIP contains three issue forms, a pull request template and a sprint-notes template. Copy the issue forms into `.github/ISSUE_TEMPLATE/` in the appropriate repository and merge the pull request template with any existing template. Review these additions in a pull request before adopting them. The templates appear after they are available on the default branch. [GitHub template setup](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository).

The forms do not create a Project, fields, labels, permissions or calendar events. Configure those separately using the setup above. No labels or assignees are automatically applied, so the files work without repository-specific names. Add the appropriate label when triaging each issue. The form format follows GitHub's [issue form syntax](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms).

## Appendix: What a well-run meeting looks and sounds like

These fictional scenes show the working agreement in practice. The dialogue, tickets and results are illustrative, using U.S. Strategy Data examples; they do not describe actual conversations or completed work. Timestamps indicate elapsed minutes and match the agendas above.

Across these meetings, the pace feels purposeful and people have room to disagree. Participants arrive with enough preparation to spend their shared time making progress. The timer makes a discussion's limits visible. When information is missing, the team names what it needs and who will get it. Nobody has to manufacture certainty to finish on time.

### 1. Sprint planning: a shared goal and a believable plan

At **00:00**, Ivan shares the ordered GitHub backlog. Everyone has read the candidate tickets. He starts the five-minute timer and proposes a goal: an agency user can find their agency's objectives and inspect the supporting source.

> **Ivan:** “At the review, I want us to watch someone do that successfully. Which pieces do we need to make it possible?”

The developers confirm that the existing dataset and agency mapping can support the proposed work. At **05:00**, they check capacity. One developer has a planned absence; another will spend a day supporting an existing service. Those commitments reduce the amount of work available for selection.

At **10:00**, they discuss the agency filter, source links and a proposed export feature. A developer says the first two are feasible together, but export would make the plan fragile.

> **Developer:** “We can deliver the filter and source links with time to review them. Adding export uses up the room we need for things we discover.”
>
> **Ivan:** “Then export stays in the backlog. The filter and source links achieve the goal.”

Someone asks whether the filter should include bureaus. Ivan checks whether that is necessary for this sprint's outcome. It is not, so the note-taker records bureau filtering as a future question and the group continues.

At **25:00**, the developers take the lead. They work out the sequence, agree on the data contract, identify a reviewer and add initial tasks to the selected issues. A disagreement about handling an unusual source link needs an example to resolve. Its owner will supply that example today and work through it with one other developer; the rest of the plan can proceed.

At **40:00**, Ivan reads back the goal, the selected work and the evidence they will show in staging. He asks, “Does anyone see a dependency that makes this plan unworkable?” A developer flags a handoff before the planned absence; they record it. The meeting closes at **45:00**.

**What makes it work:** The team makes an explicit scope trade-off, respects available capacity and leaves with a delivery sequence. Developers can explain why the plan is achievable. Ivan can explain why it matters.

### 2. Daily coordination: work starts moving while everyone is still on the call

At **00:00**, the board is already current. Ivan reminds the group of the sprint goal and asks whether anything now threatens it. The source-link ticket has a blocked label, so they open it first.

> **Developer:** “The test record has no usable source URL. I added the example to the issue. I need help determining whether the link is missing from the input or getting lost during processing.”

Another developer recognizes the dataset and offers to inspect it. The two begin exploring possible causes. After a brief exchange, Ivan intervenes.

> **Ivan:** “We know the question and who can answer it. Can you two investigate after this call and put the finding in the ticket by noon?”
>
> **Developer:** “Yes. If it needs a data correction, I'll describe the change there.”

The note-taker records the owner and update time. The group moves to the filter ticket in review. Its author asks a teammate directly for a review before lunch. The teammate agrees and says they will check keyboard behavior as well as the displayed results.

By **10:00**, the developers have identified the day's useful coordination: one pair will inspect the source record, another person will review the filter, and its author will address review comments. They decide to finish those items before pulling another ticket into progress.

At **13:00**, Ivan reads back the two handoffs. Nobody has another coordination need. The call ends at **14:00**, and only the pair investigating the source link joins the separate follow-up.

**What makes it work:** The board changes the day's behavior. A blocker gets an owner and a deadline; a waiting review gets attention. Everyone leaves knowing what they need from someone else and what they owe in return.

### 3. Backlog refinement: vague requests become work the team can select

At **00:00**, Ivan identifies three upcoming issues. The goal is to make each sufficiently clear for a future planning decision. Everyone has seen their draft descriptions.

At **03:00**, they open “Export selected objectives.” A developer asks which fields the export needs and whether it includes the full corpus or the currently filtered results.

> **Ivan:** “The user needs to take the objectives they're looking at into a briefing. Export the filtered results, including the agency, objective text and source link.”

The note-taker edits the acceptance criteria as they speak. Another developer adds a check that commas and line breaks in objective text survive the export correctly. The group agrees the issue is small enough to select in a sprint.

At **11:00**, they open “Improve extraction.” Nobody can yet say which failure should be fixed or how improvement would be demonstrated.

> **Developer:** “We need to see the actual failures before choosing a fix.”
>
> **Ivan:** “What is the smallest investigation that would let us choose?”

They draft a discovery issue: spend one developer-day comparing extracted objectives with their sources in five selected plans; document failure patterns and recommend the first correction to pursue. A developer will own it. The broad improvement request remains in the backlog, linked to the investigation.

At **19:00**, they discuss “Show source document date.” Someone asks which date: publication, retrieval or extraction. Ivan confirms the user needs publication date, but the team does not know whether it exists consistently in the data. They name an owner to check sample records and update the issue before planning.

At **27:00**, they review the results: export is Ready; the bounded discovery issue is Ready; publication date needs a specific answer. The meeting ends at **29:00**.

**What makes it work:** Ticket text improves during the conversation. The team distinguishes work it understands from questions it still needs to investigate. A useful outcome can be a clearer uncertainty with an owner.

### 4. Sprint review: completed work meets a real user's needs

At **00:00**, Ivan shares the sprint goal and reports that its agreed acceptance checks passed in staging. A relevant agency user has joined to examine the result. The developer who will demonstrate the work has the running product open.

At **03:00**, the developer selects an agency, shows its objectives and opens the supporting source. They also demonstrate clearing the filter and the no-results behavior. Evidence for the remaining checks is linked from the tickets.

The agency user asks to see a second agency. The developer follows that request, letting the user's question guide part of the demonstration. When someone asks about export, Ivan explains that it was left out of this sprint and points to the upcoming issue.

At **18:00**, Ivan opens the feedback discussion.

> **Ivan:** “Imagine you're using this to prepare for a meeting. Where would you still have to stop and look somewhere else?”
>
> **Agency user:** “I can find the objective now. I would still open the plan to check whether it's the current one.”

Ivan asks what would help the user make that judgment. They discuss publication date and a clearer indication of which plan the objective came from. A developer starts explaining possible ways to retrieve those fields. Ivan captures the implementation question on the relevant ticket and keeps the conversation focused on the information the user needs.

At **26:00**, he reads back the implications: publication-date visibility deserves higher priority, and its existing discovery question should be resolved before planning. The user confirms that the team has understood the need. Ivan records the priority decision and its owner, and closes at **30:00**.

**What makes it work:** The demonstration provides evidence of completion, and stakeholder participation changes the team's understanding of what to do next. Feedback becomes a recorded product decision with a next step.

### 5. Retrospective: a candid observation becomes one testable improvement

At **00:00**, everyone spends five quiet minutes writing what helped and what wasted time. Ivan writes too. A developer facilitates the portion concerning meeting behavior so the group can comment freely on how he runs the sessions.

At **05:00**, the facilitator groups the observations. Several people mention that work waited for review. Another says the meetings ended on time, but deferred discussions generated more calls than expected. The group looks at the meeting totals and two examples of tickets that waited.

> **Developer:** “I finished my change Tuesday morning, but I didn't know who would review it. It sat until Thursday.”
>
> **Ivan:** “What could we change so the next person doesn't have to chase an answer?”

A teammate explains that several review requests arrived at once. The group identifies a coordination problem: reviewers were not agreed early enough, and expected review times were invisible.

At **15:00**, they compare a few possible changes. They choose one experiment for the next sprint: before an issue moves to In review, its author confirms a reviewer and records the expected review time in a comment. If the reviewer cannot meet it, they update the author promptly.

> **Facilitator:** “Will this address the delay we just saw? And is it small enough that we'll actually do it?”

The team agrees. They record the concern about extra calls for later consideration, preserving the focus on one experiment. At **23:00**, they name the person who will check whether the experiment happens and agree to inspect how often reviews wait more than one working day. They briefly assess the previous experiment's result and finish at **28:00**.

**What makes it work:** People can describe friction without having to defend themselves. The group uses examples, agrees on one practical change and specifies how it will learn whether that change helped.

### 6. Technical decision session: disagreement ends in a reasoned next step

Three people join: the technical decision owner and two developers with relevant knowledge. They have read a short issue comparing two approaches to ingesting large plans. The recommendation and sample results are already attached.

At **00:00**, the owner states the question: which approach should the team use for the next ingestion pilot? The scope is deliberately limited to that pilot. They name the criteria that matter: handling representative plans, preserving source references and fitting the available implementation effort.

At **03:00**, each developer explains the strongest evidence for an option. One approach performed better on the existing samples, but those samples contain few complex tables. At **10:00**, discussion focuses on whether that gap is material.

> **Developer:** “I'm comfortable with the ordinary pages. We haven't shown that this preserves the relationship between a measure and its target when they're in a table.”
>
> **Decision owner:** “That's a concrete gap. What would we need to see to choose?”

They agree that two identified, table-heavy plans would provide useful evidence. One developer can run both approaches on those plans in half a working day and compare the results against the source pages.

At **20:00**, the decision owner records that the architecture choice remains open pending this check. They specify the samples, comparison criteria, investigation owner and next-day deadline. The owner will post the decision and rationale after reviewing the results; if the evidence remains inconclusive, they will say what is still needed and escalate the scope or timing question.

At **23:00**, everyone agrees they know the next step, so the session ends.

**What makes it work:** A disagreement becomes a bounded request for evidence. The time limit prevents the same arguments from repeating while preserving the responsibility to make an informed decision.

### 7. One-time setup meeting: the team agrees how it will work

All five people have the proposed working agreement open. At **00:00**, Ivan explains the six-week trial and names the problem they are trying to solve: meetings expand, decisions become difficult to track and development time disappears.

> **Ivan:** “I'll run the timer, including when I'm the one talking. If we need more discussion, we'll name the question and arrange the right follow-up.”

A developer asks what happens when a topic is too important to defer. They agree to distinguish an urgent incident requiring an explicit change of plan from an important question that needs a focused session. Someone volunteers to be the backup facilitator and keep Ivan to the same limits.

At **10:00**, they walk a sample issue through the board. “Done” prompts a useful question: does it mean merged, verified in staging or deployed to production? They settle the starting definition and record how production deployment will be tracked.

At **20:00**, they look at the top candidate issues. One is clear enough for planning. Another needs acceptance criteria. A third depends on access that has not been confirmed. The team records who will make the necessary updates; nobody tries to estimate around an unanswered access question.

At **35:00**, they check actual working schedules, agree on meeting overlap and assign the remaining setup tasks: configure the Project, add the templates and send invitations with the timed agendas. They also confirm the first planning date and when its candidate tickets must be ready.

At **44:00**, Ivan asks each person whether they know their next action. Everyone can answer in one sentence. He closes the meeting.

**What makes it work:** The agreement becomes a set of shared expectations with owners and dates. People understand how to participate, how decisions will be recorded and how they can improve the process during the trial.
