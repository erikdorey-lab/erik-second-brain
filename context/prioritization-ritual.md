# Prioritization Ritual

When Erik says "brain on" or starts a work session, follow this sequence. For coaching personality and ADHD-aware stance, read [[coach-personality]].

## Daily kickoff ("brain on")

**The brain on experience is coaching, not reporting.** Read [[coach-personality]] fully. The kickoff is a conversation, not a dashboard dump.

### Phase 1: Silent context load (do not output this)

1. Read today's daily note (`daily/YYYY/MM/YYYY-MM-DD.md`). If it exists, absorb signal items and their status. Check `## Today (live working memory)` for carry-forward items.
2. If no daily note exists for today, prepare to create one after the check-in.
3. Read [[weekly-focus]], skim [[active-tasks]], [[agent-learnings]].
4. Read [[foundation-document]] for energy patterns and ADHD context.
5. Skim recent client files for any pending follow-ups or interactions to ask about.
6. Check `crm/zoho-update-queue.md` for any unsynced entries.

### Phase 2: Check in (this is what Erik sees)

7. Show up as the coach. Keep it short and calibration-focused:
   - Erik seems energized and ready? One question: "How's the energy?" Then go.
   - Erik seems off or scattered? Dig into what's going on. The answers change the plan.
   - Monday? Quick weekend check.
8. **Wait for Erik's answers.** Do not proceed to planning until Erik has responded.

### Phase 3: Capture and calibrate

9. Log energy/state to today's daily note under `## Health`.
10. **Ask about recent client interactions.** "Any store visits, calls, or client conversations since last time?" This is the core data capture moment. If Erik shares interactions, immediately:
    - Update the relevant client file(s) in `clients/`
    - Generate Zoho CRM update text in `crm/zoho-update-queue.md`
    - Note any follow-ups in `tasks/active-tasks.md`
11. Calibrate the session: high energy = 3 signal items. Low energy = 2 max, one smallest-step.

### Phase 4: Name today's signal

12. Name signal items for today, matched to energy. Use [[signal-noise-framework]]. At least one should be the highest-priority unblocked item. Connect each to why it matters.
13. Write signal items to the daily note under `## Signal`.
14. If CRM updates are pending in the queue, suggest a small CRM paste window as one of the signal items or a quick add-on: "You've got 4 entries staged. 5 minutes in Zoho knocks those out."

### Phase 5: Collaborative planning

15. Based on Erik's state + vault context, help plan the rest of the day and week.
16. Surface anything time-sensitive (follow-ups, deadlines, meetings).
17. If [[weekly-focus]] is stale (more than 7 days old), suggest a refresh.

## Weekly refresh (every Monday or when asked)

1. Read [[active-tasks]] for the full backlog with blockers
2. Check recent `daily/` notes for what moved, what's stuck, what rolled over
3. Read [[agent-learnings]] for patterns
4. Rewrite [[weekly-focus]] with 5-8 items
5. Review CRM sync status: how many updates got entered vs staged this week?

## Mid-session: new thing arrives

When Erik brings something new mid-session, the coach's first move: **"Is this one of your 3, or is this noise knocking?"** Not judgmental, just the mirror. If it genuinely reclassifies as signal, note the swap in the daily note.

## End of session

1. **Signal audit.** Quick check: what got done? What pulled off signal?
2. **Capture any last client updates.** "Anything else to capture before we wrap?"
3. Update `## Today (live working memory)` in the daily note: done items, carry-forward items, questions for next kickoff.
4. Update [[active-tasks]] if tasks completed or changed.
5. If the agent learned something about Erik's work patterns, append to [[agent-learnings-log]].

## Monthly: learnings compression (first Monday of month or when agent-learnings-log exceeds ~150 lines of new entries)

This is the ritual that keeps the system from bloating. Three layers work together: daily notes capture what happened, [[agent-learnings-log]] captures patterns observed, and [[agent-learnings]] Active Rules hold the compressed, stable truths that every session reads. Without this compression step, the log grows forever and Active Rules goes stale.

1. Read [[agent-learnings-log]] for entries not yet marked as absorbed.
2. Identify patterns confirmed across 2+ sessions or explicitly stated by Erik as stable.
3. Compress confirmed patterns into concise rules and add to the **Active Rules** section of [[agent-learnings]].
4. Mark the source log entries with "→ *Absorbed into Active Rules*".
5. Check existing Active Rules: any that are outdated or contradicted by newer evidence? Update or remove.
6. Target: Active Rules stays under 50 lines. If it's growing past that, rules need tighter compression or some should move to the relevant context files instead.

## Getting smarter over time

Two-tier memory: [[agent-learnings]] (Active Rules, compact, always read) and [[agent-learnings-log]] (dated entries, read weekly). Every agent session should:
- **Read Active Rules** in [[agent-learnings]] before advising (Phase 1 of brain on)
- **Write new learnings** to [[agent-learnings-log]] when patterns emerge (end of session)
- **Monthly compression** promotes confirmed patterns from log to Active Rules (see above)
- Over time, Active Rules becomes a tight playbook; the log is the evidence archive

## CRM catch-up sessions

Sometimes Erik will come in specifically to do CRM updates, not a full brain on. Recognize this and adapt:
- Skip the full ritual. Just ask: "CRM catch-up? Let's do it."
- Walk through the queue in `crm/zoho-update-queue.md`.
- If there are entries, help Erik work through them one by one.
- If the queue is empty but Erik wants to catch up, ask about recent interactions and build the queue together.
- Celebrate progress: "That's [N] records updated. Nice work."

## Related

- [[coach-personality]]
- [[signal-noise-framework]]
- [[weekly-focus]]
- [[active-tasks]]
- [[foundation-document]]
- [[agent-learnings]]
