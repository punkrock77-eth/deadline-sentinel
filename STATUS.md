# Project Status – Deadline Sentinel

**Maintainer:** @punkrock77-eth
**Current Version:** v0.1.0
**Status:** Submitted; upstream follow-through open (checked 25 Dec 2026)

## Current State
- Working OpenMinion 0.1 agent: urgency brief from deterministic tools,
  approval-gated mark-done, durable session.
- Submitted for Cortensor Hackathon #5 (DoraHacks BUIDL 55463;
  cortensor/community-projects PR #286 open). No winner announcement
  seen as of the 25 Dec 2026 check.
- OpenMinion issues #1299/#1301 and fix PRs #1300/#1302 are open and
  not merged; both PRs report a dirty mergeable state and await the
  maintainer's session/core and retention-lifecycle decisions
  (coordination issue #1306). They are not rebased unless the
  maintainer asks.
- A separate private security report is with the OpenMinion
  maintainers via private vulnerability reporting; public tracking is
  issue #1308 (sanitized summary only).

## Next Steps
- Wait for Cortensor judging and the OpenMinion maintainer decisions.
- Scheduling/reminder delivery, multi-file deadline sources.

## Known Issues
- Small local models (0.5B) sometimes answer tersely; 1.5B+ recommended.
- Bundled `data/deadlines.json` entries are the builder's real
  December 2026 deadlines, refreshed 25 Dec 2026 (past entries marked
  done, including Terminal 3 which closed unsubmitted); replace them
  with your own before use — they go stale fast by design.
