# UniConnected — Engineering Reflection

I worked on UniConnected as part of a client-sponsored COMP90082 team capstone at the University of Melbourne. The team’s source repository is private, so this reflection focuses on my contributions to messaging, matching and recommendations, including how we turned client feedback into concrete acceptance decisions.

[Engineering work log](TICKETS.md) — [UNIC-48](TICKETS.md#unic-48), [UNIC-59](TICKETS.md#unic-59), [UNIC-126](TICKETS.md#unic-126), [UNIC-127](TICKETS.md#unic-127), [UNIC-128](TICKETS.md#unic-128), [UNIC-129](TICKETS.md#unic-129).

## My role

I owned the initial frontend messaging actions and review iterations (reporting, editing, deletion and system messages); teammates supplied backend contracts and refined parts of the final composer and notification flow. I contributed Django and frontend changes to explainable matches and homepage recommendations, including location privacy. The organisation-member preview was implemented and locally checked on feature branches, not claimed as merged.

**Stack:** Next.js, TypeScript, Chakra UI, React Query, Django REST Framework, PostgreSQL and Vitest.

## One source of truth for matching and messaging

```mermaid
flowchart TD
    D[Discover] --> A[Discover matching endpoint]
    H[Homepage] --> E[Homepage recommendations endpoint]
    A --> R[Shared matching rules and reasons]
    E --> R
    M[Messaging interface] --> C[Query and mutation layer]
    C --> B[Conversation API]
    B --> S[(Persisted state)]
    B --> C
    C --> M
    C --> V[Recents and unread indicators]
```

## Engineering choices

### Matching explanations must agree with the score

A flexible availability choice could contribute to a score without appearing in the explanation. The scoring rule was therefore not enough: the resulting reason had to represent both participants correctly.

I worked on paired backend/frontend changes so the frontend renders structured explanations from the rules the backend uses. A missing explanation field remains renderable during rollout. Distance can be used for matching without exposing a precise personal address.

An illustrative edge case: if one participant selects a flexible availability option and the other selects a specific time, the explanation should agree with the score whenever the rule awards that match. If answers are missing, the application should not invent a reason.

### A message exists in more than one view

Deleting a message must preserve the conversation position while removing the message content and attachment controls. Editing can affect replies and the latest-message preview. Muting affects both recents and unread indicators. I worked on the frontend actions against team API contracts and made the state transitions consistent across these views.

### Change the way the team collaborates

Earlier frontend and backend work was split and slowed the sprint when the integration depended on unresolved response details. I moved to paired changes with a shared API contract. The explanation work was reviewed and merged before the homepage depended on it. This was an engineering process decision, not just a technical one.

### Reconcile QA feedback with the client-approved empty state

QA asked for profile-improvement prompts even when there were no recommendation cards. The client had already approved an empty state with one action to update the profile. In the review iteration I kept that empty state intact and documented it as an exception to the QA request. When cards existed, the interface showed actionable gaps returned by the backend, grouped by opportunity, even if every displayed match scored 100%. Those became distinct acceptance cases for the recommendation UI.

## Results

Messaging changes, match explanations and recommendation work are recorded as merged. Local checks and reviewer feedback covered several failure cases. The bounded organisation-member preview has local verification on feature branches; merge and release are not asserted.

## Reflection

I would write the client-approved empty state and the full-score-with-actionable-gaps example into the acceptance criteria before implementation. Giving each state a reference design and example response would let the frontend and backend agree on which behaviour a later QA request changes.

For recommendations, I would preserve the backend as the scoring authority and keep reason generation tied to the same rule evaluation. If candidate volume grew, I would assess eligibility filtering and bounded retrieval before considering cached scoring. Any cached result would need a clear invalidation policy when a profile changes.

For messaging, I would explicitly model the affected query views before adding more actions. A small update can have a surprisingly wide consistency surface.
