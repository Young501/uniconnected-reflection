# UniConnected — Engineering Reflection

I worked on UniConnected as part of a client-sponsored COMP90082 team capstone at the University of Melbourne. The team’s source repository is private, so this reflection focuses on my contributions to messaging, matching and recommendations, including how we turned client feedback into concrete acceptance decisions.

[Engineering tickets](TICKETS.md)

## My Contributions

- Owned initial frontend implementation and review iterations for messaging actions, including delete, report, edit and official system messages. Teammates supplied backend contracts and refined parts of the final composer and notification flow.
- Connected discovery cards and messaging to match requests. Persisted participation visibility across refresh and carried mute state into homepage recents and unread indicators.
- Contributed Django and frontend changes for match explanations, location privacy, homepage recommendations and profile-improvement prompts. Reused the existing questionnaire to take learners from a recommendation to the relevant change.
- Implemented and locally validated a bounded, organisation-specific team-member preview on feature branches. Reused existing invitation permission and the full Team destination.

## Overview

UniConnected helps students and organisations find and communicate with potential matches. I worked across communication and discovery features in a shared codebase, with delivery tracked through issues, pull requests and review.

## Business Challenge

Participants needed to manage conversations and understand why another participant had been recommended. Both workflows depended on consistent state. A deleted message should behave consistently wherever it appears, and a match explanation should agree with the rules used to calculate the score.

## Tech Stack

Next.js, TypeScript, Chakra UI, React Query, Python, Django REST Framework, PostgreSQL and Vitest.

## System Architecture

```mermaid
flowchart LR
    H[Discovery and homepage] --> Q[Client query and mutation layer]
    M[Messaging interface] --> Q
    Q <--> A[Django APIs]
    A --> R[Matching and conversation logic]
    R --> P[Persisted application state]
```

## Engineering Decisions

I reused the backend’s matching rules across Discover and the homepage and rendered the explanation it returned. After separate frontend and backend work slowed the earlier sprint, I moved to paired changes with a shared API contract. The match explanation was reviewed and merged separately before the homepage relied on it. The UI also used server state to restore a participant’s visibility after refresh. For recommendations, users could inspect a match reason and see a profile-improvement prompt when there was something actionable to complete.

## Technical Challenges

A flexible availability choice could contribute to a score without appearing in its explanation. The fix covered a wildcard selected by either participant, along with literal overlap and missing answers. Messaging had a different consistency problem. Deleting a message needed to preserve its position while removing its content and attachment controls and updating references to it. Editing could require updates to the active conversation, replies and the latest-message preview.

## Outcomes

**Merged.** Messaging, match explanations and homepage recommendation changes are recorded in the merge history. Participants could manage sent messages and see why an opportunity was recommended and which profile details they could complete.

**Verified scope.** Local fixtures, regression checks and review feedback covered failure paths. The organisation-member preview is confirmed on a feature branch and in local checks.

## Reflection

- **Capture client decisions as acceptance cases.** The client-approved empty state and a later QA request for profile prompts overlapped. I would document three agreed states with a reference and sample response for each: no recommendations, a full-score card with actionable gaps and a card with no actionable gaps. A new request could then be assessed against the affected state before implementation.
- **Agree on shared state contracts before integration.** Example responses for match reasons, missing fields and target questionnaires would let both sides work against the same expectations. I would also specify how editing a sent message preserves a draft, and how deletion updates replies and the latest-message preview.
