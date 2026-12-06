# Engineering tickets · UniConnected

[Project reflection](README.md)

**Reading guide:** Merged means a change was integrated into source history; Implemented describes recorded implementation work; Feature branch or Development iteration indicates work whose final integration is not established here; Technical review and Research do not imply implementation. Verified locally, Verified workflow and Deployment checks recorded indicate the specific checks described, not a comprehensive assurance of production behaviour.

**Acceptance vs evidence:** Acceptance criteria are illustrative scenarios unless the evidence section specifically reports a completed check. Example data is fictional; source code, private issue links and internal records are excluded.

The UNIC identifiers come from the original team tracker. Contribution boundaries remain explicit, including team-owned API contracts and follow-up work.

This client-sponsored COMP90082 case covers contributions to a shared team application. Original issue records and pull request links remain in the private review material.

## Start here — selected engineering decisions

- [UNIC-48 — Persist mute state across messaging and homepage](#unic-48)
- [UNIC-59 — Delete a message while preserving conversation position](#unic-59)
- [UNIC-126 — Explain the signals behind a match score](#unic-126)
- [UNIC-127 — Return eligible and explainable homepage suggestions](#unic-127)
- [UNIC-129 — Preview organisation team members on the homepage](#unic-129)

---

<a name="unic-53"></a>

## UNIC-53 · Report an eligible message

**Merged**

**Problem**

People needed to report inappropriate messages from the conversation, including enough detail for review and feedback if it had already been reported.

**My contribution / approach**

I implemented the initial frontend report action, category form and outcome handling against the team’s API. I treated a duplicate report as information rather than as a generic failure.

**Acceptance criteria**

- An eligible incoming message offers Report. The form requires a reason and allows optional details.
- An existing report or duplicate response shows an informational state.
- A failed submission keeps the form recoverable. Ineligible messages do not offer the action.

**Evidence and scope**

The initial frontend work was mine and the backend contract came from the team. The frontend change was merged.

### Implementation detail · Keep duplicate reports and delivery failures distinct

**Problem**

The initial report dialog needed to remain useful during a slow or failed request. A duplicate report is also a different outcome from an unsuccessful submission.

**My contribution / approach**

I connected the eligible message action to an explicit form submission. A duplicate response preserves the fact that the message was previously reported, while a failed request keeps the learner’s entered reason available for retry.

**Acceptance criteria**

- Submit an eligible report twice against a synthetic response contract. The second outcome communicates that it is already reported.
- Return a temporary server error and confirm the reason can be reused on retry.
- An ordinary successful submission updates the reported status for that message.

**Evidence and scope**

Evidence includes the authored report implementation, duplicate-handling follow-up and the merged frontend change.

<a name="unic-59"></a>

## UNIC-59 · Delete a message while preserving conversation position

**Merged**

**Problem**

Removing a message outright could break the order of the conversation or leave its old content and attachment actions visible through a reply.

**My contribution / approach**

I implemented the initial delete interaction and updated message rendering after the accepted response. The display keeps a removed-message placeholder so neighbouring messages and the conversation order remain understandable.

**Acceptance criteria**

- Deleting an eligible message leaves a placeholder in the original position.
- The old text and attachment actions are removed, including from quoted references that depend on the message.
- Cancelling preserves the message. A rejected request leaves the user able to retry.

**Evidence and scope**

The frontend change was merged. Reviewers refined the final visuals, confirmation and tests.

<a name="unic-57"></a>

## UNIC-57 · Edit an eligible existing message

**Merged**

**Problem**

People needed to correct a recent message without rewriting the whole conversation. The active thread, quoted replies and recent preview could otherwise show different text.

**My contribution / approach**

I owned the initial frontend edit implementation and response updates. The accepted implementation reuses the composer and preserves an existing draft when edit is cancelled. A teammate corrected that composer integration during review.

**Acceptance criteria**

- An eligible message can be edited and shows its revised text and edit marker after save.
- Reply references and the latest-message preview reflect the saved update where applicable.
- Cancelling an edit restores the existing composer draft. An ineligible or expired message cannot enter edit mode.

**Evidence and scope**

The frontend pull request merged. The initial work and the team’s final composer behaviour are credited separately.

### Implementation detail · Track edit expiry and keep long messages inside the conversation

**Problem**

The edit action had to expire without constantly rebuilding message UI. Long text and official notices also needed to stay readable on narrow screens.

**My contribution / approach**

I used the API’s existing message timing fields to derive edit eligibility and stabilised the expiry updates. In related messaging fixes I preserved official notice line breaks and allowed the message row and bubble to shrink around unbroken text.

**Acceptance criteria**

- At the edit-window boundary, a synthetic message loses its edit action at the expected time.
- An official notice keeps its intended line breaks.
- A narrow conversation containing a very long unbroken word does not push the message row beyond the layout.

**Evidence and scope**

Authored timing, wrapping and regression commits are present in the merged messaging line. The accepted composer integration includes teammate refinements.

<a name="unic-61"></a>

## UNIC-61 · Render official system messages distinctly

**Merged**

**Problem**

An official notification may have no ordinary sender information. Its rendering and available actions needed to depend on the server’s message type.

**My contribution / approach**

I implemented the initial official-message rendering branch against the backend type. Team members refined targeted visibility and the final notification flow.

**Acceptance criteria**

- An official message renders even when ordinary sender metadata is absent.
- A normal message with similar wording stays a normal message.
- Official messages suppress irrelevant ordinary message actions and respect the server-provided audience.

**Evidence and scope**

The frontend change merged with team refinements. Server-side audience rules are a team dependency.

<a name="unic-48"></a>

## UNIC-48 · Persist mute state across messaging and homepage

**Merged**

**Problem**

Muting a conversation should reduce its interruptions while keeping the thread accessible. Local state alone could be lost after refresh.

**My contribution / approach**

I connected mute/unmute actions to persisted conversation state and incorporated that state into homepage recents and notification UI. I validated the normal flow and the handling of a system message that requires action.

**Acceptance criteria**

- Mute an eligible thread and refresh. The thread remains accessible in Messaging and is omitted from homepage recents.
- Ordinary unread presentation reflects mute. Action-required system prompts follow the feature contract.
- Unmute and reload to confirm the server state and UI agree.

**Evidence and scope**

The frontend mute pull request merged. The historical review notes describe the notification cases.

### Implementation detail · Carry mute behaviour into recents and notification refresh

**Problem**

Adding a mute control only to the thread left related UI surfaces out of sync. Requirements differed for normal unread alerts and messages requiring action.

**My contribution / approach**

I followed persisted mute state across the active conversation, homepage recents and unread indicators. I also worked on notification refresh for the open thread so changes to message relevance and mute state would appear in the normal UI flow.

**Acceptance criteria**

- Mute a synthetic thread, refresh, and verify ordinary recents and unread treatment follow the persisted result.
- An action-required notice follows the existing product exception rather than inheriting the ordinary unread rule.
- Unmute and revisit the homepage. The next UI refresh reflects the current thread state.

**Evidence and scope**

Authored recent-list, indicator and refresh commits are present in the merged frontend feature.

<a name="unic-67"></a>

## UNIC-67 · Connect discovery cards to scoped match requests

**Merged**

**Problem**

A participant could request a match from Discover, where the selected role affects which participation identity is valid. The first view also had to survive refresh.

**My contribution / approach**

I integrated the Discover control with the existing match backend. I used role-specific participation data and the server’s confirmed result for requests and visibility. This avoided deriving visibility from temporary UI choices.

**Acceptance criteria**

- A valid discovery action produces one pending request and a clear success or error state.
- A reciprocal action shows the server-confirmed result and renders the correct follow-up control.
- Changing discovery visibility and reloading restores the persisted state.

**Evidence and scope**

The frontend request integration merged. The lifecycle and authoritative server contract were team dependencies.

### Implementation detail · Restore visibility choice after a match response

**Problem**

After reciprocal confirmation the UI could reopen a visibility prompt or lose the current selection after refresh. Temporary UI state was a poor source for the participant’s choice.

**My contribution / approach**

I rehydrated visibility from the backend participation state and consumed the automatic prompt once per confirmation. I kept manual choices available next to the current status, and used confirmed backend outcomes for submission and reciprocal feedback.

**Acceptance criteria**

- Accept a synthetic reciprocal request and verify the visibility prompt opens at most once for that confirmation.
- Change visibility, reload and confirm the displayed result matches the stored participation.
- Reopening the manual controls still offers applicable choices. An API error is shown as a failure.

**Evidence and scope**

The authored visibility refresh, prompt and toast changes are present with the merged match-request feature.

<a name="unic-69"></a>

## UNIC-69 · Render structured actions inside official messages

**Merged**

**Problem**

Some match notifications require a response from the conversation. Displaying them as ordinary text left users without that action.

**My contribution / approach**

I consumed the structured notice and linked its control to the existing response workflow. A successful response updates the available controls so a resolved action is not offered again.

**Acceptance criteria**

- An eligible official notice renders the matching action and can submit once while pending.
- After a successful action the updated notice reflects the resolved state.
- An ordinary text message does not render structured action controls. A failed request remains recoverable.

**Evidence and scope**

The contribution is evidenced alongside the merged match-request UI. Backend lifecycle and notification infrastructure were team work.

### Implementation detail · Render recipient-scoped actions with server labels

**Problem**

Official messages can carry actions without the same surrounding context as normal messages. Controls must retain the server-provided label and appear with the correct notice.

**My contribution / approach**

I retained the system message identity for context-free actions, used supplied labels, and made errors visible when the response action was rejected. I also added a visual marker for recipient-scoped match messages using the provided privacy state.

**Acceptance criteria**

- A context-free test notice still submits its own message identity and shows the label from the API.
- A resolved or rejected action changes the interface consistently with the returned result.
- A recipient-scoped notice shows its marker. A normal message or unrestricted notice does not gain that marker.

**Evidence and scope**

The authored system action, label and recipient scope UI changes are present in the merged feature. Server audience enforcement remains team scope.

<a name="unic-126"></a>

## UNIC-126 · Explain the signals behind a match score

**Merged**

**Problem**

A flexible availability selection could contribute to the score without appearing in the displayed breakdown. That made the result hard to explain.

**My contribution / approach**

I worked on paired Django and frontend changes so Discover could render structured reasons from the same matching rules used by the backend. I covered flexibility on either side as well as ordinary overlap, and allowed the UI to render while explanation fields were absent during rollout.

**Acceptance criteria**

- Literal overlap produces the expected availability reason.
- A flexible choice by either participant can be represented where it contributed to the score. Missing answers do not invent an overlap.
- Both sides of Discover render the backend explanations and handle an older response without breakdowns.

**Evidence and scope**

The backend and frontend explanation changes both merged. The case describes the accepted behaviour, independent of interim migrations.

<a name="unic-127"></a>

## UNIC-127 · Return eligible and explainable homepage suggestions

**Merged**

**Problem**

The homepage needed relevant suggestions for students and organisations, with an explanation and clear treatment when the viewer’s profile lacked useful inputs.

**My contribution / approach**

I reused the existing matching rules, scoped eligibility to the viewer’s role and returned structured reasons and missing profile information. The API served results that the frontend could render without recomputing the score or exposing precise personal location.

**Acceptance criteria**

- The student and organisation fixtures receive suggestions within their corresponding role and eligibility scope.
- A profile with no eligible candidates returns a valid empty result.
- A relevant profile update is reflected after the expected data refresh. Distance remains a backend signal.

**Evidence and scope**

The backend recommendation change merged, with feature-snapshot test records retained privately.

### Implementation detail · Handle location privacy and missing distance preference

**Problem**

The recommendation service needed to use distance as a signal without exposing a personal address. A viewer with no distance preference needed an actionable way to improve matches.

**My contribution / approach**

I adjusted the backend recommendation output to preserve address privacy and included missing distance preference in profile-improvement data. The UI can use the distance match result independently of a precise address.

**Acceptance criteria**

- A synthetic location match can be scored without including a private street address in the recommendation response.
- A synthetic viewer with no distance preference receives the corresponding improvement reason.
- The recommendation response for someone with a complete profile omits that missing-field reason.

**Evidence and scope**

Authored location-privacy, distance-preference and related backend tests are present in recommendation history.

<a name="unic-128"></a>

## UNIC-128 · Show match reasons and actionable profile improvements

**Merged**

**Problem**

A list of recommendation cards could show a score without making it clear what contributed or what the user could improve.

**My contribution / approach**

I built the UI for backend-ranked recommendations and per-card explanations. I used an inline disclosure for missing profile information and sent the user to the corresponding existing profile edit flow.

**Acceptance criteria**

- The display order, scores and reasons match the backend response.
- An actionable missing field links to the right profile input. A fully matched card does not show an irrelevant improvement prompt.
- The recommendation list handles the approved empty state, keyboard navigation and small-screen layouts.

**Evidence and scope**

The frontend recommendation change merged. The feature-snapshot test results remain in the private materials.

### Implementation detail · Reuse the profile questionnaire from a recommendation

**Problem**

A recommendation can tell the viewer what is missing, but sending an existing participant to a blank form risks discarding prior answers and makes improvement hard to verify.

**My contribution / approach**

I wired the improvement action to the existing questionnaire in edit mode with the participant’s stored answers. I used server-supplied match reasons, preserved the approved empty state and adjusted question labels where the return payload differed.

**Acceptance criteria**

- An eligible synthetic profile opens the existing questionnaire with prior answers filled.
- Save the suggested field, refresh the recommendation data and verify the expected improvement status is reflected.
- With no recommendation cards, retain the client-approved empty state and its Update profile action. Do not append an improvement section, even if the API returns prompts.
- With cards present, show actionable backend prompts grouped by opportunity, even if every card scores 100%. Omit the section if there are no actionable prompts.

**Evidence and scope**

The frontend feature and its authored follow-ups are in merged history. The QA replay confirmed a synthetic score changed after a profile update. A later review used synthetic cards to verify that full scores can coexist with actionable prompts, and separately checked the client-approved empty state.

<a name="unic-129"></a>

## UNIC-129 · Preview organisation team members on the homepage

**Feature branch · Verified locally**

**Problem**

An eligible organisation user needed a quick view of relevant team members and a route to the complete Team screen.

**My contribution / approach**

I implemented a bounded preview across the homepage contract and frontend. It uses the current organisation’s membership, excludes the viewer and reuses existing invitation permissions and member presentation.

**Acceptance criteria**

- An eligible synthetic organisation user sees the allowed teammates and a route to the full Team view.
- A non-organisation user, empty membership or a user without invite permission receives the corresponding empty or restricted UI.
- Changing membership then refreshing produces current results. The mobile layout remains usable and the lookup stays bounded.

**Evidence and scope**

The feature is present on tracked branches and has a local verification record. Merge and production release remain unconfirmed.

### Implementation detail · Split the team preview into a bounded API and permission-aware card

**Problem**

The homepage already had a new recommendations shelf. Adding team management there would duplicate controls and make mobile layout crowded.

**My contribution / approach**

I extended the organisation homepage response with a bounded preview of other members, total and invite permission. In the frontend I put the read-only preview below recommendations alongside recent messages, with a link to the full Team flow. The card uses the existing component conventions and responsive stacking.

**Acceptance criteria**

- The API returns only the viewer’s organisation, excludes the current user and bounds the preview while keeping a correct overall member count.
- The organisation homepage shows a route to all members. An empty organisation shows an invite path only when the permission allows it.
- Student and mobile fixtures retain their existing layout and homepage behaviour.

**Evidence and scope**

Both authored feature branches exist and local verification recorded full frontend and backend test runs. Merge and release remain unverified.
