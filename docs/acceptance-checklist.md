# Acceptance checklist

Local readiness: inspect the issue forms, PR checklist, operating guide and eight proposals in the audit package. Restore the bundle into a new clone and compare it with the delivered snapshot.

Hosted acceptance: confirm public repository and Project access separately; inspect saved field types, issue count, board, table and roadmap. Trace one accepted issue through its merged PR and verify automatic Status changes. Keep unfinished tasks open. Record unavailable features and any manual fallback.

## Hosted acceptance

Issue #1 stayed open through Backlog → Todo → In Progress → In Review. The middle three moves were manual. The author checked the five field rules and both synthetic records in the diff. Merging PR #9 with `Closes #1` closed the issue. Both the issue and the separate PR item subsequently showed Done without manual updates.

Each public view returned HTTP 200 and project item data in a signed-out request. The two issue forms rendered the four required inputs. Eight issues carry sixteen acceptance criteria. Seven remain open across two open milestones.
