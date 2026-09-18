# Five-person development team: six-week Scrum trial

Use two-week sprints for three cycles. Replace the existing recurring development meetings with the calendar below. The aim is to finish useful work while making meeting time predictable.

Scrum supplies the framework: a Product Owner, Scrum Master and Developers; a product backlog; a sprint goal and plan; recurring planning, daily coordination, review and retrospective; and a shared Definition of Done. [Official Scrum Guide](https://scrumguides.org/scrum-guide.html).

The short agendas, Jira setup, capacity buffer and facilitation rules below are proposed team settings, not prescribed Scrum rules. Refinement is an ongoing activity; its scheduled sessions here are our convenience. Ivan leads setup and facilitates the first sprint, then the team shares facilitation through a rotation beginning in sprint 2. Product ownership remains with Ivan.

## Responsibilities

| Responsibility | Starting arrangement |
|---|---|
| Product priorities | Ivan maintains the ordered backlog, explains the user need, and resolves scope and priority questions. |
| Facilitation and process improvement | Ivan establishes the process and facilitates sprint 1. From sprint 2, a rotating facilitator runs the timer, protects the agenda, records follow-up ownership and checks progress on agreed process improvements. Name a backup each sprint. |
| Technical delivery | Developers decide implementation, size the work, select a feasible amount and coordinate who does what. Identify a technical decision owner when an issue needs one. |
| Issue coordination | Each selected issue has one assignee responsible for keeping its status and next action current. Others can collaborate. |
| Meeting record | Rotate a note-taker. Record work decisions and actions on the relevant Jira tickets during the meeting; keep shared sprint notes linked from the project. |

Product ownership does not include setting developers' estimates. Facilitation does not require the facilitator to resolve every technical choice or personally clear every blocker. Ivan continues to handle priority decisions and organizational escalations. At the retrospective, explicitly invite feedback on facilitation; the backup can lead that portion.

### Sharing facilitation

Ivan leads the one-time setup meeting and the first two-week sprint to establish the routine. During setup, agree on the initial rotation and record the facilitator and backup for the first three sprints. Starting in sprint 2, a different team member takes the lead for one sprint at a time. Continue the rotation across the team, including Ivan, with swaps to accommodate availability.

The sprint's facilitator owns preparation of the timed agendas, keeps discussions moving and ensures decisions and follow-ups are captured. Ivan prepares product priorities; developers prepare the technical material; the note-taker records the discussion. These responsibilities remain shared so facilitation does not become an additional project-management job for one person.

Confirm the next facilitator and backup before closing each retrospective. Use part of its final seven-minute segment for a brief handover: what helped, which discussions tend to run long and which follow-ups remain open. Record the names in the sprint notes. If the facilitator is absent or needs to participate deeply in a discussion, the backup takes the timer. The rotation itself is a topic for feedback during the trial.

Write one medium-term product goal in the Jira project's description or a linked team page. For example: “Enable agency performance staff to explore strategic priorities and trace results to their source documents.” Then enter a smaller, demonstrable goal on each Jira sprint, such as: “An agency user can filter objectives by agency and open the supporting source.” These are examples to adapt.

## Calendar

Use a consistent overlap window that respects part-time schedules. Confirm actual availability before setting recurring times. Part-time participants attend on their scheduled workdays and leave handoff notes before planned absences; do not require attendance on nonworkdays.

| Meeting | Cadence | Limit | Participants | Required output |
|---|---|---:|---|---|
| Sprint planning | Week 1, Monday | 45 min | All five | One sprint goal, feasible issue selection and initial delivery plan |
| Daily coordination / Daily Scrum | Every working day | 15 min | Developers working on sprint items; the sprint's facilitator keeps time | Updated plan and named blocker follow-ups |
| Backlog refinement | Week 2, Wednesday | 45 min | All five initially | Next three priority issues clarified or assigned a specific follow-up |
| Additional backlog refinement | When the rule below is triggered; before the next planning meeting | Up to 45 min | People needed to clarify the listed issues | Enough upcoming work clarified for a useful planning decision |
| Sprint review | Week 2, Friday | 30 min | Team plus relevant users/stakeholders | Feedback and decisions about what to do next |
| Retrospective | Week 2, Friday, after review | 30 min | Team only | One process experiment, owner and evaluation date |

The standing meetings total 300 minutes per two-week sprint, or 2 hours 30 minutes per week for someone attending everything. This assumes ten working days. A second refinement adds up to 45 minutes for its attendees that sprint; technical working sessions add their actual duration. Track all of these so shorter recurring meetings do not hide an increase in total meeting time.

Developers use daily coordination to organize their work together. The facilitator keeps time and ensures impediments have follow-up owners; participants should address one another. Stakeholder reporting belongs in the review or written updates.

## Timed agendas

All timestamps are elapsed minutes. Put the agenda and relevant Jira links in the calendar invitation. Screen-share the backlog, active sprint board or ticket being discussed.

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

### Backlog refinement — 45 minutes

Beforehand: select the next three issues. Each has a draft problem statement and acceptance criteria.

| Time | Activity |
|---|---|
| 00:00–05:00 | Confirm which three issues most need clarification and the decisions needed. |
| 05:00–17:00 | Issue 1: clarify outcome, boundaries, acceptance checks and unknowns. |
| 17:00–29:00 | Issue 2: same questions. |
| 29:00–41:00 | Issue 3: same questions. |
| 41:00–45:00 | Mark each Ready or assign a named follow-up and date; decide whether a second session is needed. |

Ask the developers whether each item fits comfortably within a sprint. Aim for issues that take roughly one to three working days of effort where feasible. Split larger items into independently verifiable outcomes. The team can refine asynchronously between sessions.

**Rule for a second refinement:** Schedule another session when unresolved discussion across upcoming priority issues would leave the next planning meeting without enough Ready work for the team's expected capacity, and the questions need a shared conversation. Ivan and the facilitator check this at the end of the regular refinement, or earlier if the need is apparent. Record the specific issues and questions, invite the people needed and schedule up to 45 minutes before planning. Use the same agenda structure, shortening it for fewer issues. Keep the existing session's hard stop.

An isolated technical decision goes to a focused technical session; straightforward clarifications can be handled in the issue. The second refinement is conditional, rather than a standing invitation. Start with the 45-minute baseline for this trial and review both its usefulness and the frequency of extra sessions at each retrospective. Repeated extras are a signal to adjust preparation, scope or the recurring cadence.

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
| 23:00–30:00 | Name its owner, success signal and review date; check the previous experiment; confirm the next facilitator and backup with a brief handover. |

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
5. A deferred topic must include the question, Jira ticket link, owner and next update date. The owner works asynchronously or convenes the people needed.
6. Use the final segment to read back actions and owners. End early when the output is complete.
7. Apply the same time limit to everyone's contributions, including Ivan's and the facilitator's. The backup can take the timer when the facilitator is speaking.
8. Urgent incidents can require an explicit change of plan. State the reason, release unnecessary attendees and record the exception.

Useful facilitation phrases:

- “What decision do we need from this discussion?”
- “We have one minute left. Can we decide, or what evidence is missing?”
- “That needs a technical session. Who owns it, and when will the issue be updated?”
- “We've reached the time limit. I'm recording the follow-up and moving us on.”

## Jira setup

Use one Jira software project with a Scrum board for this team's work. Jira Cloud may call projects “spaces” and issues “work items”; this agreement uses project and ticket throughout. The team's Jira edition and project configuration have not been specified, so the setup below states the intended behavior rather than assuming particular administrator menus. These files describe the configuration to apply; they do not configure a live Jira instance.

Use the **Backlog** for ordering and refining future work and the **active sprint board** for daily coordination. Create two-week sprints and enter each sprint's goal in Jira. Ivan ranks the backlog; developers select a feasible set of Ready tickets during planning. Jira's Scrum backlog supports ranking and organizing tickets into sprints. [Atlassian: Scrum backlog](https://support.atlassian.com/jira-software-cloud/docs/use-your-scrum-backlog/).

### Workflow and board

Configure these statuses and map them to corresponding board columns. Where an existing workflow is shared with other teams, ask its administrator to apply an equivalent configuration for this team.

| Status / board column | Jira status category | Team meaning |
|---|---|---|
| To do | To do | Captured work that still needs clarification or a readiness check |
| Ready | To do | Clear enough for developers to select for a sprint |
| In progress | In progress | Implementation or investigation is underway |
| In review | In progress | Awaiting review, verification or requested corrections |
| Done | Done | Meets the team's Done criteria; evidence is linked |

Backlog membership and readiness are different: a Ready ticket may remain in the backlog until selected for a sprint. Use the Sprint field to identify the selected work. Keep Done as the rightmost board column and keep In review outside it, so incomplete verification is not counted as finished sprint work. Ensure each team's workflow status is mapped to a board column. Jira status categories and board mappings are distinct settings. [Atlassian: status categories](https://support.atlassian.com/jira-cloud-administration/docs/what-is-a-workflow-status/), [Atlassian: board columns](https://support.atlassian.com/jira-software-cloud/docs/configure-columns/).

### Ticket types and fields

Start with the project's standard types. The following uses Jira's usual Epic, Story, Task, Bug and Subtask hierarchy; available names can vary by configuration. [Atlassian: work types](https://support.atlassian.com/jira-cloud-administration/docs/what-are-issue-types/).

| Work | Jira type / convention | Example |
|---|---|---|
| Outcome requiring several delivery tickets | Epic | Explore objectives and their supporting sources |
| Small user-facing capability | Story | Filter objectives by agency |
| Technical, operational or documentation work | Task | Configure the staging ingestion job |
| Defect | Bug | Agency filter returns another agency's objectives |
| Bounded investigation | Task with the `discovery` label | Compare two approaches for table-heavy plans |
| Small implementation step within a ticket | Subtask, when useful | Add keyboard interaction checks |

Select Stories, Tasks and Bugs into sprints. Use an Epic to group related outcomes across sprints. Add subtasks only when they help coordinate delivery; use a separate Story or Task for work that needs independent prioritization. Discovery uses the standard Task type and a label, so the trial does not depend on adding a custom Spike type.

| Field | Starting rule |
|---|---|
| Summary | Specific action and outcome |
| Description | Use the matching template in the starter kit |
| Assignee | One coordinating owner for each selected ticket |
| Status | Use the workflow above |
| Sprint | The selected two-week sprint |
| Priority | Use the site's existing priorities; agree which values mean immediate interruption, next and later |
| Parent / Epic relationship | Set when the ticket contributes to a larger outcome |
| Labels | `discovery` for investigations; other labels only when useful |
| Linked work | Link dependencies, source material, code changes and verification evidence |

Ivan maintains the backlog's rank as the order for considering work. Priority expresses urgency; the team can still order tickets within the same priority. Keep sizes informal during the trial; developers need to agree that selected work is feasible, but story points are optional. Put acceptance criteria in the Description so the team can begin without creating extra custom fields.

Use Jira's flag to mark blocked work and add a comment containing the blocker, next action, follow-up owner and next update date. Retain its actual workflow status and clear the flag when the blocker is resolved. Reserve flags for blockers during this trial so the daily meeting can find them reliably. If flagging is unavailable in the team's configuration, agree on a `blocked` label as the fallback. [Atlassian: flag a work item](https://support.atlassian.com/jira-software-cloud/docs/flag-an-issue/).

Initially aim for one active implementation ticket per developer; help finish or review work before starting more. A blocked item still counts as active; make exceptions explicit. Jira holds the delivery status and acceptance evidence. Keep code and code reviews in the team's existing repositories, and put the Jira ticket key and link in the corresponding pull request or merge request.

### Use Jira in each meeting

| Meeting | Open in Jira | Update before closing |
|---|---|---|
| Planning | Ranked backlog and upcoming sprint | Sprint goal, selected tickets, assignees and initial delivery plan |
| Daily coordination | Active sprint board | Statuses, flags, handoffs and blocker comments |
| Refinement | Upcoming priority tickets in the backlog | Description, acceptance criteria, dependencies and Ready status |
| Review | Completed sprint tickets and linked evidence, alongside the running product | Feedback, new or revised tickets and priority decisions |
| Retrospective | Relevant ticket history and linked sprint notes | One improvement action with an owner; next facilitator and backup in the notes |
| Technical decision session | Ticket containing the question and evidence | Decision and rationale, or the next evidence-gathering action |

At sprint close, confirm which tickets meet Done and deliberately return or reschedule unfinished work according to priority. Retain the reason for carryover in the ticket or sprint notes. Keep the sprint goal and delivery record in Jira; use the sprint-notes template in the team's shared document location, linked from the project, for capacity, facilitation handovers and meeting observations. Candid retrospective discussion stays in the team's internal notes.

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

Keep owner, status, sprint and priority in Jira fields rather than duplicating them in the ticket description. Summaries like “Work on login” or “Improve extraction” need a smaller, testable outcome before selection.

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

If a repository integration or automation moves a Jira ticket to Done when code is merged, check that verification is already complete. Otherwise, have it leave the ticket In review until the remaining checks pass. A code merge alone does not satisfy the team's Done criteria.

### Changes during a sprint

Ivan and the developers assess incoming urgent work together. Record why it matters now, what work is displaced and how the sprint goal is affected. Preserve the goal when renegotiating scope. If the goal has become obsolete, explicitly reset the sprint through the Product Owner rather than hiding the change. Other ideas enter the ordered backlog.

## Starting and evaluating the trial

Use a one-time 45-minute setup meeting: 00:00–10:00 agree on responsibilities, timer rules and the facilitation rotation; 10:00–20:00 confirm the board and Done criteria; 20:00–35:00 clarify the top candidate issues; 35:00–45:00 confirm availability, the recurring calendar, the rule for a second refinement, initial facilitator and backup assignments, and setup owners. Planning happens after candidates have been prepared.

At the end of each sprint, record:

- Percentage of meetings ending within the scheduled time. Starting target: at least 90%.
- Total meeting minutes, including technical follow-ups; compare with a recent representative week if records are available.
- Whether a second refinement was needed, why and how long it took; whether the 45-minute baseline is useful.
- Sprint goal achieved: yes/no, with evidence and explanation.
- Carryover and blocked work: what caused it and what to change. Do not use ticket counts to compare people.
- A quick team rating: did the structure make it easier to focus and finish work?
- Whether facilitation felt manageable, the handover was useful and the next facilitator has what they need.

Make one adjustment per retrospective. After six weeks, decide whether to keep the cadence, change meeting lengths or address a specific availability problem. If the team chooses to replace daily coordination with asynchronous updates or fewer meetings, describe that honestly as an adaptation of Scrum and measure whether handoffs and blockers still move promptly.

## Using the Jira starter kit

The accompanying ZIP contains this working agreement, description templates for delivery work, bugs, discovery and epics, a code-review checklist with a Jira reference, and the sprint-notes template. The Markdown files are reusable text templates to copy into the Jira Description editor; they are not importable Jira configuration or forms. Adjust formatting in the editor as needed.

1. Have the project or board administrator establish the Scrum board, statuses and column mappings described above. Use the site's existing fields and work types where possible.
2. For each new ticket, choose Story, Task, Bug or Epic and copy the relevant description template. For discovery, choose Task and add the `discovery` label. Set the actual assignee, priority, parent and sprint in Jira's fields when appropriate.
3. Keep the templates in the team's shared document location and link them from the project, along with the working agreement and sprint notes. Their initial use requires only copying the text; optional template automation can be considered after the trial.
4. Use the code-review checklist in the existing repository's pull request or merge request process, and link the corresponding Jira ticket. Update Jira after verification.
5. Confirm that the facilitator and backup can access the board and edit the relevant work, and designate someone with permission to start and complete sprints. Add the Jira backlog or board link and timed agenda to each meeting invitation.

These files create no tickets, fields, workflows, permissions, automations or calendar events. Apply the setup in the team's chosen Jira environment when it is available.

## Appendix: What a well-run meeting looks and sounds like

These fictional scenes show the working agreement in practice. The dialogue, tickets and results are illustrative, using U.S. Strategy Data examples; they do not describe actual conversations or completed work. Timestamps indicate elapsed minutes and match the agendas above.

Across these meetings, the pace feels purposeful and people have room to disagree. Participants arrive with enough preparation to spend their shared time making progress. The timer makes a discussion's limits visible. When information is missing, the team names what it needs and who will get it. Nobody has to manufacture certainty to finish on time.

### 1. Sprint planning: a shared goal and a believable plan

In the first sprint, at **00:00**, Ivan shares the ranked Jira backlog. Everyone has read the candidate tickets. He starts the five-minute timer and proposes a goal: an agency user can find their agency's objectives and inspect the supporting source.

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

In sprint 2, a developer has taken the facilitation turn. At **00:00**, the Jira active sprint board is already current. The facilitator reminds the group of the sprint goal and asks whether anything now threatens it. The source-link ticket is flagged as blocked, so they open it first.

> **Developer:** “The test record has no usable source URL. I added the example to the issue. I need help determining whether the link is missing from the input or getting lost during processing.”

Another developer recognizes the dataset and offers to inspect it. The two begin exploring possible causes. After a brief exchange, the facilitator intervenes.

> **Facilitator:** “We know the question and who can answer it. Can you two investigate after this call and put the finding in the ticket by noon?”
>
> **Developer:** “Yes. If it needs a data correction, I'll describe the change there.”

The note-taker records the owner and update time. The group moves to the filter ticket in review. Its author asks a teammate directly for a review before lunch. The teammate agrees and says they will check keyboard behavior as well as the displayed results.

By **10:00**, the developers have identified the day's useful coordination: one pair will inspect the source record, another person will review the filter, and its author will address review comments. They decide to finish those items before pulling another ticket into progress.

At **13:00**, the facilitator reads back the two handoffs. Nobody has another coordination need. The call ends at **14:00**, and only the pair investigating the source link joins the separate follow-up. Ivan has contributed where a product question needed his input, and the group has kept moving without relying on him to manage each transition.

**What makes it work:** The board changes the day's behavior. A blocker gets an owner and a deadline; a waiting review gets attention. Everyone leaves knowing what they need from someone else and what they owe in return.

### 3. Backlog refinement: vague requests become work the team can select

At **00:00**, the sprint's facilitator opens the 45-minute agenda and Ivan identifies three upcoming issues. The goal is to make each sufficiently clear for a future planning decision. Everyone has seen their draft descriptions.

At **05:00**, they open “Export selected objectives.” A developer asks which fields the export needs and whether it includes the full corpus or the currently filtered results.

> **Ivan:** “The user needs to take the objectives they're looking at into a briefing. Export the filtered results, including the agency, objective text and source link.”

The note-taker edits the acceptance criteria as they speak. Another developer adds a check that commas and line breaks in objective text survive the export correctly. The group agrees the issue is small enough to select in a sprint.

At **17:00**, they open “Improve extraction.” Nobody can yet say which failure should be fixed or how improvement would be demonstrated.

> **Developer:** “We need to see the actual failures before choosing a fix.”
>
> **Ivan:** “What is the smallest investigation that would let us choose?”

They draft a Jira Task with the `discovery` label: spend one developer-day comparing extracted objectives with their sources in five selected plans; document failure patterns and recommend the first correction to pursue. A developer will own it. The broad improvement request remains in the backlog, linked to the investigation.

At **29:00**, they discuss “Show source document date.” Someone asks which date: publication, retrieval or extraction. Ivan confirms the user needs publication date, but the team does not know whether it exists consistently in the data. They name an owner to check sample records and update the issue before planning.

At **41:00**, they review the results: export is Ready; the bounded discovery issue is Ready; publication date needs a specific answer. The developers point out that the Ready work is still too limited for the next sprint's expected capacity. Two other priority ingestion tickets need shared discussion of scope and dependencies.

> **Facilitator:** “Do those questions need another group conversation before planning?”
>
> **Developer:** “Yes. We need to agree on how those two pieces fit together before we can select them.”
>
> **Ivan:** “Then let's use the second-session rule. Those two tickets are the agenda.”

They identify the questions and participants for a second session of up to 45 minutes before planning. The facilitator owns scheduling it, and the current meeting ends at **45:00**.

**What makes it work:** Ticket text improves during the conversation. The team distinguishes work it understands from questions it still needs to investigate. Extra meeting time has an explicit reason, a limited agenda and the people needed to resolve it.

### 4. Sprint review: completed work meets a real user's needs

At **00:00**, Ivan shares the sprint goal and reports that its agreed acceptance checks passed in staging. A relevant agency user has joined to examine the result. The developer who will demonstrate the work has the running product open.

At **03:00**, the developer selects an agency, shows its objectives and opens the supporting source. They also demonstrate clearing the filter and the no-results behavior. Evidence for the remaining checks is linked from the tickets.

The agency user asks to see a second agency. The developer follows that request, letting the user's question guide part of the demonstration. When someone asks about export, Ivan explains that it was left out of this sprint and points to the upcoming issue.

At **18:00**, Ivan opens the feedback discussion.

> **Ivan:** “Imagine you're using this to prepare for a meeting. Where would you still have to stop and look somewhere else?”
>
> **Agency user:** “I can find the objective now. I would still open the plan to check whether it's the current one.”

Ivan asks what would help the user make that judgment. They discuss publication date and a clearer indication of which plan the objective came from. A developer starts explaining possible ways to retrieve those fields. The sprint's facilitator asks the note-taker to capture the implementation question on the relevant ticket and keeps the conversation focused on the information the user needs.

At **26:00**, Ivan reads back the implications: publication-date visibility deserves higher priority, and its existing discovery question should be resolved before planning. The user confirms that the team has understood the need. The priority decision and its owner are recorded, and the facilitator closes at **30:00**.

**What makes it work:** The demonstration provides evidence of completion, and stakeholder participation changes the team's understanding of what to do next. Feedback becomes a recorded product decision with a next step.

### 5. Retrospective: a candid observation becomes one testable improvement

At **00:00**, the sprint's facilitator opens five quiet minutes for everyone to write what helped and what wasted time. Ivan writes too. The backup leads the portion concerning facilitation so the group can comment freely on how the meetings are run.

At **05:00**, the facilitator groups the observations. Several people mention that work waited for review. Another says the meetings ended on time, but deferred discussions generated more calls than expected. The group looks at the meeting totals and two examples of tickets that waited.

> **Developer:** “I finished my change Tuesday morning, but I didn't know who would review it. It sat until Thursday.”
>
> **Ivan:** “What could we change so the next person doesn't have to chase an answer?”

A teammate explains that several review requests arrived at once. The group identifies a coordination problem: reviewers were not agreed early enough, and expected review times were invisible.

At **15:00**, they compare a few possible changes. They choose one experiment for the next sprint: before an issue moves to In review, its author confirms a reviewer and records the expected review time in a comment. If the reviewer cannot meet it, they update the author promptly.

> **Facilitator:** “Will this address the delay we just saw? And is it small enough that we'll actually do it?”

The team agrees. They record the concern about extra calls for later consideration, preserving the focus on one experiment. At **23:00**, they name the person who will check whether the experiment happens and agree to inspect how often reviews wait more than one working day. They briefly assess the previous experiment's result, then confirm the next facilitator and backup in the sprint notes.

> **Outgoing facilitator:** “The one-minute warning helped. Refinement needed the full 45 minutes, and the extra session cleared the two ingestion tickets. I'll send you the remaining follow-ups.”
>
> **Next facilitator:** “I've got the next sprint. The agendas are ready, and I'll confirm the issue links before each meeting.”

The handover is complete and the meeting finishes at **29:00**.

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

> **Ivan:** “I'll lead the first sprint so we can establish the routine. Starting with sprint 2, we'll rotate facilitation for a sprint at a time. Whoever has the timer gets to keep me to it too.”

A developer asks what happens when a topic is too important to defer. They agree to distinguish an urgent incident requiring an explicit change of plan from an important question that needs a focused session. Someone volunteers to be Ivan's backup in sprint 1, and the team agrees how to share the role after that.

At **10:00**, they walk a sample issue through the board. “Done” prompts a useful question: does it mean merged, verified in staging or deployed to production? They settle the starting definition and record how production deployment will be tracked.

At **20:00**, they look at the top candidate issues. One is clear enough for planning. Another needs acceptance criteria. A third depends on access that has not been confirmed. The team records who will make the necessary updates; nobody tries to estimate around an unanswered access question.

At **35:00**, they check actual working schedules, agree on meeting overlap and assign the remaining setup tasks: configure the Jira Scrum board, link the description templates and send invitations with the timed agendas. They confirm the 45-minute refinement baseline and the rule for scheduling a second session when upcoming work needs more shared discussion. They record facilitator and backup assignments for the first three sprints, the first planning date and when its candidate tickets must be ready.

At **44:00**, Ivan asks each person whether they know their next action. Everyone can answer in one sentence. He closes the meeting.

**What makes it work:** The agreement becomes a set of shared expectations with owners and dates. People understand how to participate, how decisions will be recorded and how they can improve the process during the trial.
