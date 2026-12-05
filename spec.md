# AI Mystery Room — Product \& Technical Specification

**Document type:** Single source of truth for spec-driven development  
**Audience:** Codex / coding agents, developers, testers, and project reviewers  
**Status:** Implementation specification for MVP  
**Version:** 1.0.0  
**Last updated:** 2026-10-25

> \*\*Authority rule:\*\* This document is the source of truth for the MVP. If code, an earlier prompt, or an informal suggestion conflicts with this document, follow this document. If a change is required, update this spec first, then update the implementation and tests. Do not silently invent new requirements.

\---

## 1\. Product summary

**AI Mystery Room** is a browser-based interactive detective game. A user supplies a short fictional story or scenario. The application uses Gemini on the backend to turn that input into a complete fictional investigation with a case briefing, suspects, a timeline, clues, and AI-created evidence. The player examines the evidence, selects the person they believe is responsible, and receives a result with a logically supported explanation.

Evidence may include:

* A fictional chat conversation displayed in a messaging-app-style viewer.
* AI-generated scene or object photographs.
* A CCTV-style recording reconstruction made from AI-generated imagery, timestamps, camera metadata, and motion/presentation effects.
* Written evidence such as access logs, receipts, witness statements, or forensic notes.

Every case is fictional. The application must not present generated evidence as authentic records or real surveillance footage.

### 1.1 Product goals

1. Turn a user's scenario into a playable mystery with minimal effort.
2. Make evidence exploration feel immersive and clear on desktop and mobile.
3. Ensure every case has exactly one intended culprit and a defensible solution.
4. Prevent answer leakage until a player has solved the case or exhausted their attempts.
5. Keep generation and storage on the server; never expose the Gemini API key to the browser.
6. Provide friendly error handling when AI generation is slow, invalid, unavailable, or rate-limited.
7. Build a maintainable foundation that can later support accounts, case history, leaderboards, and real generated video.

### 1.2 Non-goals for the MVP

Do **not** implement these unless this spec is amended:

* User registration, login, passwords, social login, or account profiles.
* Public leaderboards, multiplayer, chat between players, or competitive rooms.
* Real law-enforcement workflows, real investigations, or advice for handling actual crimes.
* Uploading user photographs, recordings, or documents.
* Scraping real WhatsApp accounts, CCTV feeds, social networks, or private devices.
* Real-time generated video as a requirement for the main flow.
* Payments, subscriptions, ads, or usage billing UI.
* An admin dashboard.

### 1.3 MVP success criteria

The MVP is successful when a user can enter a fictional prompt, receive a complete case, inspect several evidence types, submit up to three guesses, and see a satisfying explanation without seeing the hidden solution beforehand. The flow must work on a typical desktop and mobile browser, and must not require user authentication.

\---

## 2\. Locked product decisions

These are deliberate defaults. Codex must not pause to ask the user about them.

|Area|MVP decision|
|-|-|
|Product name|AI Mystery Room|
|Primary language|English|
|Stack|MongoDB, Express, React, Node.js (MERN)|
|Language|TypeScript in both client and server|
|Frontend|React + Vite + React Router + Tailwind CSS|
|API / server|Node.js + Express|
|Database|MongoDB via Mongoose|
|AI provider|Gemini, accessed only from server using `@google/genai`|
|Structured case output|JSON schema / structured output, then server-side Zod validation|
|Visual evidence|Gemini-generated image assets where supported by the configured model|
|CCTV evidence|MVP uses AI-created frames in an interactive simulated CCTV player; it is not represented as a real video file|
|Authentication|No accounts; use a server-issued anonymous guest cookie to track attempts per browser|
|Case sharing|Random, unguessable public case ID; anyone with the link may play their own session|
|Attempts|Up to 3 culprit guesses per case per guest session|
|Case size|Exactly 5 suspects and 6–8 evidence items; exactly one culprit|
|Generation flow|Asynchronous status polling with visible progress stages|
|Persistence|MongoDB for case data and guest progress; local disk for generated media in development|
|Media fallback|If generated media fails, keep the case playable and show a clearly labeled media-unavailable/description fallback|
|Design direction|Dark, cinematic detective workspace; readable, accessible, responsive|

### 2.1 Important note about generated CCTV

For the MVP, a CCTV evidence item is created from AI-generated still imagery plus AI-generated event details and a player UI that provides playback controls, timeline scrubbing, timestamp overlays, subtle scan lines, and a short pan/zoom effect. It is a **simulation/reconstruction**, not an actual generated video file. Always label it “AI-generated reconstruction” or equivalent. Keep the media service behind an interface so real AI video generation can be added later without restructuring case logic.

\---

## 3\. Target users and primary user journey

### 3.1 Target user

A curious player who enjoys detective stories, logic puzzles, escape-room challenges, and interactive evidence boards. The user may be a casual player or a student presenting an AI-powered web project.

### 3.2 Happy path

1. User opens the landing page.
2. User enters a fictional scenario (required) and optionally selects mystery type, difficulty, and tone.
3. User accepts the fictional-content notice and clicks **Create Mystery**.
4. The server creates a case record with `generating` status and returns its public ID.
5. The client opens the generation room and polls status, showing specific stages rather than a frozen spinner.
6. When generation completes, the case room displays the title, briefing, objective, and five suspects.
7. The user opens and inspects evidence cards, including message conversations, generated images, CCTV reconstruction, and written records.
8. The user chooses a suspect and clicks **Accuse Suspect**.
9. The UI confirms that an attempt will be used, then submits the guess.
10. If correct, the game reveals the solution and clue-by-clue reasoning. If incorrect, the remaining attempt count is shown and the user can continue investigating until all three attempts are used.
11. On the correct guess or after the third wrong guess, the server returns the solution explanation and the case becomes solved for that guest session. The case remains playable by other visitors in their own sessions.
12. User can restart the same case in a fresh guest session only by using the “Play again” flow that resets local session progress for the case; server-side rate limits still apply.

### 3.3 Core gameplay rules

* A case has exactly one correct culprit.
* The default case contains five suspects.
* The player gets three attempts per anonymous guest session and case.
* The culprit and final solution must never be included in any API response for an uncompleted player session.
* Each suspect has a stable `suspectId`; the client submits IDs, never suspect names as trusted input.
* An incorrect guess must not disclose which evidence item directly proves the answer before the final attempt.
* Once correct or after three wrong attempts, show the final solution and a reasoned explanation tied to evidence IDs.
* The solution explanation must explain red herrings without implying that unsupported facts are established.

\---

## 4\. Scope and requirements

Priority labels:

* **P0:** Required for MVP launch.
* **P1:** Important polish; implement if it does not delay core end-to-end functionality.
* **P2:** Explicitly deferred.

### 4.1 Functional requirements

|ID|Priority|Requirement|Acceptance condition|
|-|-|-|-|
|FR-001|P0|Landing page explains the game and starts case creation|User can reach the creation form from the primary CTA|
|FR-002|P0|Accept user scenario text|Required, trimmed, 50–1,500 characters; validation appears inline|
|FR-003|P0|Support optional mystery type|Options: Any, Theft, Disappearance, Sabotage, Fraud, Secret/Deception, Other|
|FR-004|P0|Support difficulty selection|Easy, Medium, Hard; default Medium|
|FR-005|P0|Support tone selection|Classic Detective, Psychological, Lighthearted; default Classic Detective|
|FR-006|P0|Show fictional-content confirmation|User must check a confirmation box before generation|
|FR-007|P0|Generate a coherent case using Gemini|The validated case contains all required fields and one culprit|
|FR-008|P0|Show generation progress|UI reflects server status/stage and provides failure/retry actions|
|FR-009|P0|Display briefing and five suspects|Each suspect has name, profile, possible motive, alibi, and suspect ID|
|FR-010|P0|Display 6–8 evidence items|Evidence items have category, title, description, time/source metadata, and content|
|FR-011|P0|Display fictional chat evidence|Chat is rendered from structured messages in an app-created messaging UI|
|FR-012|P0|Display AI-generated image evidence|Image is served from the media endpoint or a labeled fallback is shown|
|FR-013|P0|Display CCTV reconstruction|Player supports play/pause, seek, timestamp, and visible AI-reconstruction label|
|FR-014|P0|Display written evidence|Logs, reports, receipts, or witness statements are readable and linked to the timeline|
|FR-015|P0|Allow evidence to be opened in detail|Clicking/tapping a card opens a modal or side panel with keyboard support|
|FR-016|P0|Allow suspect selection|Selected state is visually distinct and works on touch devices|
|FR-017|P0|Submit accusation|Confirmation precedes submission; attempts are validated server-side|
|FR-018|P0|Reveal outcome only at the correct time|Solution is withheld until correct answer or attempts exhausted|
|FR-019|P0|Explain the solution|Explanation cites evidence IDs and maps facts to conclusion|
|FR-020|P0|Persist case data|Refreshing a case URL does not lose the case or evidence|
|FR-021|P0|Track anonymous progress|Same guest cookie retains attempts and solved state on refresh|
|FR-022|P0|Provide shareable case URL|A visitor with the URL can play with independent guest progress|
|FR-023|P0|Handle generation errors|User sees a friendly message, retry guidance, and no stack trace|
|FR-024|P0|Keep Gemini API credentials server-side|No Gemini key appears in client bundle, HTML, logs, or API responses|
|FR-025|P0|Mark all case assets as fictional/AI-generated|UI labels are visible in the briefing and evidence viewers|
|FR-026|P0|Rate-limit expensive actions|Case creation and image generation are rate-limited per IP/guest session|
|FR-027|P1|Copy/share case link|Browser share API when available; copy-link fallback otherwise|
|FR-028|P1|Evidence filters|Filter by All, Messages, Images, CCTV, Documents|
|FR-029|P1|Timeline view|Show key events and map evidence to event times|
|FR-030|P1|Restart case locally|Clear current case progress only after explicit confirmation and create a new anonymous session token for that browser/case|
|FR-031|P2|Accounts and case history|Not part of MVP|
|FR-032|P2|Actual generated video|Not part of MVP; preserve adapter interface for later|

### 4.2 Quality requirements

* **Reliability:** A valid text-generated case must remain playable if one or more media assets fail. Missing media must never make the answer impossible to submit.
* **Performance:** Landing page should render promptly; case API payload should remain under approximately 500 KB excluding media bytes. Media should load separately.
* **Responsive design:** Support widths from 360 px upward. No core action should require hover.
* **Accessibility:** Semantic landmarks, visible focus, keyboard-operable modals, labels for controls, contrast appropriate for dark UI, reduced-motion support.
* **Maintainability:** Shared types and validation schema; provider/service boundaries; centralized error handling.
* **Security:** Server-side input validation, escaped text rendering, safe media paths, CORS allowlist, Helmet, rate limits, secrets in environment variables.
* **Privacy:** No account data is collected. Do not log full user prompts or generated solution content in production logs. Add a short privacy note explaining prompts are sent to Gemini for generation.

\---

## 5\. Product experience and UI specification

### 5.1 Brand and visual direction

Use an atmospheric detective-workspace aesthetic, but keep readability ahead of decoration.

* **Theme:** Dark charcoal/navy backgrounds; off-white primary text; muted slate secondary text; amber/gold as the principal accent; red only for danger/error states; green only for success.
* **Surfaces:** Evidence cards, suspect cards, drawers, and panels use subtle borders and restrained shadows. Avoid excessive glow, bright gradients, or crowded dashboard styling.
* **Typography:** One clean sans-serif for body/UI and an optional restrained display face for case titles. Ensure body text remains readable on mobile.
* **Icons:** Use a consistent icon set (Lucide is acceptable). Never use an icon without an accessible label when the icon alone is the control.
* **Motion:** Short transitions and subtle CCTV playback effects. Respect `prefers-reduced-motion`.
* **Fiction label:** Always show a visible badge/label such as “FICTIONAL CASE · AI-GENERATED EVIDENCE.” The label must not be hidden in a tooltip only.

Suggested design tokens (adjust only for consistent implementation):

```css
:root {
  --color-bg: #0b1020;
  --color-panel: #121a2b;
  --color-panel-raised: #182338;
  --color-border: #28354b;
  --color-text: #eef2f8;
  --color-muted: #a1aec2;
  --color-accent: #e4b85f;
  --color-danger: #e36d6d;
  --color-success: #6ac7a0;
  --radius-card: 16px;
}
```

These tokens are guidance, not a reason to delay functionality.

### 5.2 Routes

Use React Router with the following routes:

|Route|Purpose|
|-|-|
|`/`|Landing page and creation form|
|`/case/:publicId/generating`|Generation status/progress|
|`/case/:publicId`|Active mystery room|
|`/case/:publicId/result`|Optional result route; must still use guest-specific result access|
|`\*`|Friendly not-found page|

Route redirects are allowed where helpful. A route must never reveal the solution simply because its URL has a “result” segment; the API must authorize solution visibility using guest progress.

### 5.3 Landing page

Must contain:

* Brand/logo text: **AI Mystery Room**.
* One-line proposition: “Your story. A case file. Can you find the truth?”
* Three-step summary: Describe a scenario → Examine AI-created evidence → Accuse the culprit.
* Scenario textarea with character counter and inline validation.
* Mystery type, difficulty, and tone selectors.
* Fictional-content confirmation checkbox and concise note: “Use fictional scenarios. Do not include real people’s private information or allegations.”
* Primary CTA: **Create Mystery**.
* Small note that case generation may take a little time and uses Gemini AI.

Do not require account creation. Do not include fake testimonials, fake usage counts, or fake social proof.

### 5.4 Generation page

Must show:

* Case title if already available, otherwise “Building your case file…”.
* A short, non-blocking status line.
* Progress stages: `planning\_case`, `building\_evidence`, `creating\_visuals`, `checking\_consistency`, `ready`.
* Poll status endpoint every 1.5–2 seconds while active, with backoff after repeated request failures; stop polling on ready/failed.
* A maximum UI wait of 90 seconds, after which show a “still working” state and a retry/status check action. Do not falsely mark the backend job failed solely because the browser wait elapsed.
* On failure: plain-language explanation and **Try Again** button. Retrying must create a new generation request only after confirmation, not duplicate requests on every render.

### 5.5 Mystery room page

Desktop layout:

* Top bar: brand, case ID/short label, case title, share control, visible fictional evidence label.
* Left/primary column: case briefing, timeline, evidence gallery.
* Right column or sticky panel: five suspect cards and accusation controls.
* Evidence detail opens in a modal or right-side drawer.

Mobile layout:

* Single column.
* Case briefing and suspect section reachable without horizontal scrolling.
* Evidence cards use a responsive two-column grid when enough width exists and one column on narrow screens.
* Suspects can be scrolled or selected without overlapping the evidence controls.
* Accusation CTA stays available but must not cover content or the focused control.

### 5.6 Case briefing component

Display:

* Case title.
* Brief overview (about 80–180 words).
* Incident date/time and fictional location.
* Objective/investigation question.
* Case difficulty and category.
* A reminder to use evidence rather than guessing.
* Clear “fictional case” indicator.

Do not display culprit, final solution, hidden motive truth, or solution-only facts.

### 5.7 Suspect cards

Each card displays:

* Name.
* Portrait/visual only if available and safe; visual portraits are optional in MVP. Do not add unrelated real people’s photos.
* Short profile.
* Relationship to the incident or victim/object.
* Publicly known possible motive (may be misleading, but must remain consistent with the story).
* Stated alibi.
* Evidence links associated with that suspect, when those references do not directly reveal the solution.

Click/tap selects a suspect. Selected state must use more than color alone (border + check/icon + accessible selected state). Do not expose hidden suspect fields through client-side props or HTML.

### 5.8 Evidence cards and viewers

All evidence cards show a sequential label (e.g. E-01), title, category, evidence date/time or “time unknown,” a one-line summary, and an open action.

Supported evidence types:

1. **`chat\_log`**: Render an app-authored messaging interface from structured message data. Include sender display name, timestamp, message text, and optional fictional attachment caption. Do not use WhatsApp logos or claim to connect to WhatsApp; label it “Fictional chat transcript.”
2. **`image`**: Display the generated image with caption, creation/source metadata, and a label “AI-generated image evidence.” Use a separate detail view/lightbox with zoom fit and close button.
3. **`cctv\_reconstruction`**: Show the generated frame(s) in a player-style panel with play/pause, seek bar, start/end timestamps, camera ID, timestamp overlay, subtle noise/scan-line effects, and a visible “AI-generated reconstruction — not real footage” label. If actual video is not generated, playback is a visual simulation; do not present it as an MP4 recording.
4. **`document`**: Display report, receipt, access log, note, or witness statement as a styled document.
5. **`timeline\_entry`**: Display an event with timestamp and short detail.

Evidence detail behavior:

* Modal/drawer closes with close button, Escape, and backdrop click if safe.
* Focus moves into the modal and returns to the opener on close.
* Do not lose the user's selected suspect when opening/closing evidence.
* Evidence data is text-rendered, never inserted as raw HTML.

### 5.9 Timeline

Show the sequence of relevant events in local case time. Evidence references link to the associated evidence viewer. Use explicit timezone or label the timeline times as fictional case-local time. Timezone ambiguity must not produce contradictions in the story.

### 5.10 Accusation and result states

Before submission:

* Require a selected suspect.
* Button label: **Accuse Suspect**.
* Confirmation dialog says one of the three attempts will be used.
* Disable duplicate submissions while request is pending.

Incorrect guess with attempts remaining:

* Show “That accusation does not fit the full evidence.” Do not over-explain or expose the culprit.
* Show attempts remaining (e.g. “2 attempts left”).
* Keep all evidence accessible.

Correct guess:

* Show success state and reveal the culprit explanation.
* Highlight the decisive evidence items by ID.
* Explain how the evidence supports the conclusion and why key red herrings were misleading.

Three incorrect guesses:

* Reveal the intended culprit and full explanation.
* Do not shame the player. Offer **Review Evidence** and **Play Again**.

The result must distinguish deduction from certainty: “In this fictional case, the intended solution is…”

\---

## 6\. Case generation rules and quality gate

Gemini must be treated as a content generator, not the authority for application security, business rules, or solution secrecy. The server owns validation and access control.

### 6.1 Case constraints

Each completed case must contain:

* `title`: 3–90 characters.
* `summary`: 80–180 words.
* `incident`: fictional incident description.
* `caseDateTime`: ISO date/time string or consistent fictional time value.
* `location`: fictional place name, not a precise real private address.
* `category`: one supported category.
* `difficulty`: easy, medium, or hard.
* Exactly five suspects.
* Exactly one `culpritSuspectId` that matches one suspect's ID.
* Between six and eight evidence items.
* At least one `chat\_log`, one `image`, one `cctv\_reconstruction`, and two `document` items.
* A coherent event timeline that aligns with evidence timestamps.
* At least three clues that support the intended solution, of which at least one is strong/direct and at least two are corroborating.
* At least one plausible red herring that does not contradict the final facts.
* A solution explanation referencing evidence IDs.
* A clear explanation of why each major alternative suspect is not the intended culprit.

A case failing any mandatory rule must not be marked ready. Run a deterministic server-side validator first, then optionally use a second Gemini consistency check. On a recoverable failure, retry structured case generation at most once with a targeted repair prompt. If it still fails, mark the job failed with a generic retry message and log a non-sensitive diagnostic code.

### 6.2 Difficulty expectations

* **Easy:** The decisive clue is relatively clear; evidence mostly corroborates it; limited ambiguity.
* **Medium:** The decisive clue requires combining at least two evidence items; one or two red herrings exist.
* **Hard:** Multiple clues must be cross-referenced across timeline, messages, and documents; avoid unfair leaps or facts introduced only in the solution.

Difficulty must change reasoning complexity, not the number of suspects or attempts.

### 6.3 Internal consistency validator

Implement a function such as `validateCase(caseData)` that checks:

* Required fields and type correctness via Zod.
* Exactly five distinct suspect IDs and names.
* Exactly one culprit ID exists and belongs to a suspect.
* Evidence IDs are unique.
* Every solution evidence reference exists.
* Mandatory evidence type counts are satisfied.
* Every timestamp is parseable or explicitly marked unknown.
* No evidence refers to a missing suspect ID.
* Timeline events do not have impossible ordering unless explicitly described as a clock error/red herring.
* `correctAnswer` and solution-only fields are not part of public DTOs.
* Word and character limits.

Semantic review should check that the culprit can be deduced using facts already present in visible evidence and not by guessing or relying on hidden knowledge. A model-based semantic consistency check may supplement deterministic validation but cannot replace it.

### 6.4 Fiction, privacy, and misuse rules

* Treat the user's scenario as inspiration for fiction, not verified fact.
* Do not use real names, personal phone numbers, actual addresses, or identifying real-world allegations in generated cases. The generation prompt must fictionalize names and places.
* If the input directly requests an allegation or investigative dossier about an identifiable real person, do not create the case as written. Ask Gemini to transform it into a fully fictional scenario without retaining identifying details; if that cannot be done safely, return a validation error asking the user to revise the prompt.
* Do not generate realistic credentials, real account identifiers, or actual contact details. Phone numbers in fictional chats should be omitted or use clearly fictional placeholder formats.
* Never fetch or generate “proof” about real people. All evidence is invented for entertainment.
* Avoid graphic violence and explicit gore. Mystery genres can include theft, disappearance, deception, sabotage, fraud, and non-graphic fictional crimes.
* UI must clearly state this is entertainment and not a real investigation.

\---

## 7\. Gemini integration

### 7.1 Integration rules

* Use the official `@google/genai` JavaScript SDK in the server project.
* Use the current Interactions API / structured-output capability documented by Google at implementation time. If the SDK API changes, update this section and the adapter implementation together.
* Keep all Gemini-specific code inside `server/src/services/ai/` behind a `GeminiProvider` interface.
* Use schema-constrained structured output for core case JSON, then parse it with Zod on the server. JSON output from a model is still untrusted input.
* Keep text generation and image generation behind separate methods and configurable model IDs.
* Make no Gemini API calls from React.
* Never store a Gemini API key in source control or a `VITE\_` environment variable.
* Do not send user secrets, application cookies, database connection strings, or internal stack traces to Gemini.

Official reference links:

* Gemini API getting started: https://ai.google.dev/gemini-api/docs/get-started
* Structured output: https://ai.google.dev/gemini-api/docs/structured-output
* Image generation: https://ai.google.dev/gemini-api/docs/image-generation
* API key security: https://ai.google.dev/gemini-api/docs/api-key

### 7.2 Provider interface

Implement this conceptual interface:

```ts
export interface GeminiProvider {
  generateCase(input: CaseGenerationInput): Promise<unknown>;
  generateEvidenceImage(input: EvidenceImageInput): Promise<GeneratedImageResult>;
  checkCaseConsistency(input: CaseConsistencyInput): Promise<ConsistencyResult>;
}

export interface GeneratedImageResult {
  bytes: Buffer;
  mimeType: "image/png" | "image/jpeg" | "image/webp";
  providerModel: string;
}
```

The exact SDK method calls belong only in the provider implementation. Do not expose SDK response types outside the AI service. The provider must throw typed errors such as `AI\_RATE\_LIMIT`, `AI\_TIMEOUT`, `AI\_INVALID\_OUTPUT`, `AI\_UNAVAILABLE`, and `AI\_CONTENT\_BLOCKED` so application code can respond consistently.

### 7.3 Environment-configurable model names

Use model IDs from environment variables rather than scattering literals through the code:

* `GEMINI\_API\_KEY` — required on server.
* `GEMINI\_TEXT\_MODEL` — model appropriate for structured text output.
* `GEMINI\_IMAGE\_MODEL` — image-generation-capable model.
* `GEMINI\_CONSISTENCY\_CHECK` — `true` or `false`, default `true` in development and `false` only if generation latency or quota requires it.

Do not assume every model supports every modality. At startup, validate required configuration and provide a clear server error if `GEMINI\_API\_KEY` is missing. Model capability checks should be documented in the provider and handled gracefully.

### 7.4 Case-generation prompt contract

Use a carefully maintained system instruction similar in intent to the following (improve wording as needed, but preserve all constraints):

```text
You are a mystery-game author. Create a fully fictional, fair-play detective case
based only on the user's scenario inspiration. All people, organizations, places,
conversations, records, and events must be invented. Do not claim that any output
is a real record or real evidence. Do not use identifying details about real people.

Return only data matching the provided JSON schema. Create exactly five suspects,
one and only one culprit, and 6–8 evidence items. Include a fictional chat log,
an image-evidence description, a CCTV reconstruction description, and at least two
written documents. Create a consistent timeline. Provide at least three clues
supporting the culprit and one plausible red herring. The culprit must be deducible
from evidence shown to the player. The final explanation may not introduce new facts
that are absent from the case briefing or evidence. Reference evidence by IDs.

Do not put the culprit's identity, secret motive, or answer explanation into any
public-facing summary, evidence title, evidence summary, or suspect field that would
make the answer obvious. Store solution-only facts in the explicit solution fields.
No graphic gore, no real personal data, and no real-world allegations.
```

Include the scenario, type, difficulty, tone, content limits, and a reminder that the scenario is inspiration rather than fact. Use a JSON schema that matches the app's case contract. The full prompt must not depend on the model inventing its own field names.

### 7.5 Structured case data contract

Use the following TypeScript shape as the implementation target. It may be split into smaller schemas, but field meaning and security boundaries must remain the same.

```ts
export type Difficulty = "easy" | "medium" | "hard";
export type MysteryCategory =
  | "theft"
  | "disappearance"
  | "sabotage"
  | "fraud"
  | "secret\_deception"
  | "other";

export type EvidenceType =
  | "chat\_log"
  | "image"
  | "cctv\_reconstruction"
  | "document"
  | "timeline\_entry";

export interface Suspect {
  suspectId: string; // generated server-side after parsing, e.g. S-01
  name: string;
  ageBand?: string; // e.g. "adult"; do not require exact age
  profile: string;
  relationshipToIncident: string;
  possibleMotive: string;
  alibi: string;
}

export interface ChatMessage {
  messageId: string;
  senderSuspectId: string;
  displayName: string;
  sentAt: string;
  text: string;
  attachmentCaption?: string;
}

export interface EvidenceItem {
  evidenceId: string; // E-01, E-02...
  type: EvidenceType;
  title: string;
  summary: string;
  createdAt?: string;
  sourceLabel: string;
  relatedSuspectIds: string\[];
  relatedTimelineEventIds: string\[];
  content: {
    text?: string;
    messages?: ChatMessage\[];
    imagePrompt?: string; // internal generation prompt; never returned as UI content
    mediaAssetPath?: string; // internal server path/key; public DTO gets a safe URL
    cctv?: {
      cameraId: string;
      startAt: string;
      endAt: string;
      sceneDescription: string;
      eventBeats: Array<{ timeOffsetSeconds: number; description: string }>;
      frameAssetPaths: string\[];
    };
    document?: {
      documentType: string;
      authorLabel: string;
      body: string;
    };
  };
}

export interface TimelineEvent {
  eventId: string;
  occurredAt: string;
  title: string;
  description: string;
  evidenceIds: string\[];
}

export interface Solution {
  culpritSuspectId: string;
  explanation: string;
  decisiveEvidenceIds: string\[];
  supportingEvidenceIds: string\[];
  redHerringExplanations: Array<{
    suspectId: string;
    explanation: string;
    evidenceIds: string\[];
  }>;
  suspectExclusions: Array<{
    suspectId: string;
    explanation: string;
    evidenceIds: string\[];
  }>;
}

export interface InternalCaseContent {
  title: string;
  summary: string;
  incident: string;
  caseDateTime: string;
  location: string;
  category: MysteryCategory;
  difficulty: Difficulty;
  suspects: Suspect\[];
  evidence: EvidenceItem\[];
  timeline: TimelineEvent\[];
  solution: Solution; // server-only; NEVER included in public case DTO
}
```

**Implementation notes:** The exact raw JSON schema sent to Gemini must use only fields supported by Gemini structured output. Generate internal IDs in application code when useful; do not trust the model to create globally unique IDs. Internal file paths and `imagePrompt` must not be returned to the client. Avoid returning the `solution` object anywhere before the guest's session is eligible to see it.

### 7.6 Media generation strategy

For each case, create:

* One AI-generated still image for the `image` evidence item.
* One AI-generated scene frame for the CCTV reconstruction by default. A second frame is optional if budget/latency permits.

The image prompt must be derived from the validated case facts, depict fictional locations/objects, contain no visible legible text that is needed for deduction, and avoid real-person likeness. Put essential facts in structured evidence metadata rather than relying on image text recognition.

Store generated image bytes using the media-storage adapter and return only a safe media URL to the client. Use randomized file names or internal asset IDs; do not use user-supplied filenames. Validate image MIME type and maximum file size before storage.

The CCTV player creates playback visuals from the frame(s) and `eventBeats`. Include camera timestamp, camera ID, vignette, scan lines, subtle noise, and a camera pan/zoom. Keep the effect low-motion and respect reduced-motion settings. Clearly label this as AI-generated reconstruction.

If image generation fails:

1. Retry at most once for transient failures.
2. If still failing, preserve the evidence metadata and text description.
3. Mark that asset as unavailable and display a clearly labeled placeholder.
4. Do not mark the entire case failed when the case JSON is valid.

Do not use web search or stock photos to fill missing AI assets. Optional future video generation must be implemented behind a new provider method and feature flag; it must not change the public case JSON contract.

### 7.7 Data separation and answer secrecy

Maintain separate types:

* `InternalCaseContent` includes `solution` and private generation metadata.
* `PublicCaseDTO` includes briefing, suspects, safe evidence data, timeline, progress state, and guest-specific attempt count, but excludes solution and solution-only fields.
* `CaseResultDTO` includes solution explanation only after the session has solved the case or exhausted attempts.

Do not rely on the React UI to hide a solution that was already sent in the API response. Never include the solution in HTML comments, hydration data, initial page state, logs shown to users, or static JSON files.

\---

## 8\. Architecture

### 8.1 High-level architecture

```text
React + Vite client
  ├─ Landing / Case creation form
  ├─ Generation status page (polling)
  ├─ Mystery room / evidence viewers
  └─ Accusation + result state
          │ HTTPS JSON API
          ▼
Express + TypeScript server
  ├─ Routes / controllers
  ├─ Request validation + rate limiting
  ├─ Case service / public DTO mapper
  ├─ Guest-session + attempt service
  ├─ Generation orchestration
  ├─ Gemini provider adapter
  └─ Media storage adapter
       │                │
       ▼                ▼
MongoDB           Local media in dev
(Mongoose)        (replaceable storage adapter)
```

### 8.2 Separation of concerns

* **Routes/controllers:** Parse request, call services, map output to DTOs, return standard errors. No Gemini prompts or business logic in route handlers.
* **Services:** Case lifecycle, attempt limits, answer checking, generation orchestration, consistency validation, and guest progress.
* **Models:** Mongoose schemas and indexes.
* **AI provider:** Gemini client calls and error normalization.
* **Media storage:** Save/read generated assets; do not couple case logic to local paths.
* **Validation:** Zod schemas shared between client/server where appropriate. Server validation is authoritative.
* **Client state:** Server data is authoritative; use TanStack Query or a small equivalent for fetching/mutations, and local state for UI-only concerns.

### 8.3 Suggested repository structure

```text
ai-mystery-room/
├── README.md
├── spec.md
├── package.json                  # optional root scripts/workspaces
├── client/
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   └── src/
│       ├── app/
│       │   ├── App.tsx
│       │   ├── router.tsx
│       │   └── providers.tsx
│       ├── components/
│       │   ├── layout/
│       │   ├── ui/
│       │   ├── evidence/
│       │   ├── suspects/
│       │   ├── timeline/
│       │   └── generation/
│       ├── pages/
│       │   ├── HomePage.tsx
│       │   ├── GeneratingPage.tsx
│       │   ├── CaseRoomPage.tsx
│       │   ├── ResultPage.tsx
│       │   └── NotFoundPage.tsx
│       ├── hooks/
│       ├── lib/
│       ├── styles/
│       └── types/
├── server/
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── app.ts
│       ├── server.ts
│       ├── config/
│       ├── routes/
│       ├── controllers/
│       ├── middleware/
│       ├── models/
│       ├── schemas/
│       ├── services/
│       │   ├── cases/
│       │   ├── gameplay/
│       │   ├── generation/
│       │   ├── ai/
│       │   └── media/
│       ├── utils/
│       └── tests/
└── .env.example
```

Codex may adjust exact file names to avoid unnecessary folders, but preserve the service boundaries and keep frontend/server concerns separate.

### 8.4 Suggested packages

Client:

* `react`, `react-dom`, `react-router-dom`
* `@tanstack/react-query` (recommended for API data/polling)
* `tailwindcss`, `lucide-react`
* `zod`
* `vitest`, `@testing-library/react`, `@testing-library/user-event`, `jsdom`

Server:

* `express`, `mongoose`, `zod`
* `@google/genai`
* `helmet`, `cors`, `express-rate-limit`
* `cookie-parser` only if needed; parsing may also be implemented with a small tested utility
* `pino` or another structured logger that supports redaction
* `vitest` or `jest`, `supertest`

Use supported, mutually compatible stable versions at implementation time. Do not install multiple libraries for the same purpose without a specific need. Avoid adding Redis, a queue service, or a full state-management library to the MVP.

\---

## 9\. API contract

Base path: `/api`  
Content type: `application/json` unless a successful media response is requested.  
All errors use the standard error shape below.  
Use an `/api/health` endpoint for deployment checks.

### 9.1 Standard error shape

```json
{
  "error": {
    "code": "VALIDATION\_ERROR",
    "message": "Please revise the scenario and try again.",
    "requestId": "req\_...",
    "details": \[]
  }
}
```

* `code` is stable and machine-readable.
* `message` is safe for display.
* `requestId` correlates with server logs.
* `details` is optional and must not include secrets, model prompts, internal paths, or answer data.
* In production, never return stack traces.

### 9.2 `POST /api/cases`

Creates a generation job.

Request:

```json
{
  "scenario": "A rare manuscript disappears from a small museum during a private event.",
  "category": "theft",
  "difficulty": "medium",
  "tone": "classic\_detective",
  "fictionConfirmed": true
}
```

Validation:

* Scenario trimmed length 50–1,500 characters.
* Category and difficulty must be supported enum values.
* Tone must be supported enum value.
* `fictionConfirmed` must be `true`.
* Unknown properties are rejected or stripped consistently (prefer reject in server requests).

Response: `202 Accepted`

```json
{
  "caseId": "opaque-random-public-id",
  "status": "generating",
  "stage": "planning\_case",
  "statusUrl": "/api/cases/opaque-random-public-id/status"
}
```

Set a secure anonymous guest cookie if one is not present. Use a random, unguessable `publicId` with at least 128 bits of entropy. Do not use sequential MongoDB IDs as public IDs.

### 9.3 `GET /api/cases/:publicId/status`

Returns only generation status:

```json
{
  "caseId": "opaque-random-public-id",
  "status": "generating",
  "stage": "creating\_visuals",
  "message": "Creating the visual evidence…",
  "updatedAt": "2026-10-25T06:30:00.000Z"
}
```

Allowed `status`: `generating`, `ready`, `failed`.  
Allowed `stage`: `planning\_case`, `building\_evidence`, `creating\_visuals`, `checking\_consistency`, `ready`, `failed`.

When ready, return a safe route URL but do not return solution data. Polling must not trigger additional AI generation.

### 9.4 `GET /api/cases/:publicId`

Returns `PublicCaseDTO`, including guest-specific progress.

Example (abbreviated):

```json
{
  "caseId": "opaque-random-public-id",
  "status": "ready",
  "case": {
    "title": "The Missing Manuscript",
    "summary": "...",
    "incident": "...",
    "caseDateTime": "2026-10-21T19:30:00Z",
    "location": "The fictional Alderwick Museum",
    "category": "theft",
    "difficulty": "medium",
    "suspects": \[],
    "evidence": \[],
    "timeline": \[]
  },
  "playerProgress": {
    "attemptsUsed": 0,
    "attemptsRemaining": 3,
    "solved": false,
    "solutionRevealed": false,
    "previousGuesses": \[]
  }
}
```

Requirements:

* Do not include `solution`, `culpritSuspectId`, image prompts, raw file paths, or private generation metadata.
* `previousGuesses` may contain guessed suspect IDs and whether each was incorrect; it must not reveal the culprit by inference beyond already-obvious user guesses.
* Use a DTO mapper and explicit allowlist. Never serialize the Mongoose document directly.
* If the case is `generating`, respond with `409 CASE\_NOT\_READY` or a consistent response agreed by the client/server implementation.
* If no case exists, return `404 CASE\_NOT\_FOUND`.

### 9.5 `POST /api/cases/:publicId/accusations`

Request:

```json
{ "suspectId": "S-03" }
```

Response for an incorrect guess with attempts remaining:

```json
{
  "correct": false,
  "attemptsUsed": 1,
  "attemptsRemaining": 2,
  "solved": false,
  "solution": null
}
```

Response for a correct guess:

```json
{
  "correct": true,
  "attemptsUsed": 1,
  "attemptsRemaining": 2,
  "solved": true,
  "solution": {
    "culpritSuspectId": "S-03",
    "explanation": "...",
    "decisiveEvidenceIds": \["E-02", "E-05"],
    "supportingEvidenceIds": \["E-01", "E-06"],
    "redHerringExplanations": \[],
    "suspectExclusions": \[]
  }
}
```

Response after the third incorrect guess includes the solution for that guest session and `solved: false`, `solutionRevealed: true`. Do not rename `solved` to mean “solution visible”; the fields have separate meanings.

Validation and behavior:

* Validate the case exists and is ready.
* Validate the suspect ID belongs to that case.
* Enforce three attempts per `(case, guest session)` on the server.
* Prevent race conditions/double-clicks from counting duplicate simultaneous requests as multiple attempts. Use an atomic update/transaction or optimistic concurrency approach.
* If attempts are exhausted, do not accept further guesses; return the already-revealed result for that session.
* If the session already solved the case, return its existing result without accepting another guess.
* Return generic errors without leaking solution details on invalid cases or unauthorized states.

### 9.6 `GET /api/cases/:publicId/result`

Retrieves a result after a page refresh. This endpoint is necessary because the result returned by the accusation mutation is not persisted in frontend memory.

Behavior:

* Look up the case and the current guest session's `PlayerProgress`.
* Return the solution only if that guest's progress has `solved=true` or `solutionRevealed=true` due to exhausting all attempts.
* If the guest is not eligible to see the solution, return `409 RESULT\_NOT\_AVAILABLE` with a safe message.
* If eligible, return the same `CaseResultDTO` shape used by the accusation response.
* Do not accept a `guestSessionHash` or session identifier from the request body/query string; derive it from the HttpOnly cookie.

### 9.7 `POST /api/cases/:publicId/restart`

P1 optional. Reset only the current guest's progress for the current case by deleting or resetting that case's `PlayerProgress` record, using the guest cookie to identify the record. Do not rotate the global guest cookie, because that would reset progress for every case in the browser. Require explicit confirmation in the UI. Do not delete the shared case or another visitor's progress. If not implemented, omit the button and route entirely rather than showing a broken control.

### 9.8 `GET /media/:assetId`

Serves only generated assets that are associated with a valid case/evidence item. The server must map asset IDs to storage records and must not accept arbitrary filesystem paths. Set correct `Content-Type`, `X-Content-Type-Options: nosniff`, and caching headers. Do not allow path traversal. An asset URL alone must not expose case solutions.

### 9.9 `GET /api/health`

Returns basic service status, e.g. `{ "status": "ok" }`. Do not include environment variables, database credentials, or API keys. A separate internal readiness check may verify MongoDB connection without exposing details publicly.

\---

## 10\. MongoDB data model

Use Mongoose. All timestamps are stored in UTC. Add indexes deliberately. Do not store generated image bytes inside MongoDB documents.

### 10.1 `Case` collection

Suggested fields:

```ts
interface CaseDocument {
  \_id: ObjectId;
  publicId: string; // unique random ID used in URL
  status: "generating" | "ready" | "failed";
  stage: "planning\_case" | "building\_evidence" | "creating\_visuals" | "checking\_consistency" | "ready" | "failed";
  input: {
    scenarioText: string;
    category: MysteryCategory | "any";
    difficulty: Difficulty;
    tone: "classic\_detective" | "psychological" | "lighthearted";
  };
  content?: InternalCaseContent;
  mediaAssets: Array<{
    assetId: string;
    evidenceId: string;
    kind: "image" | "cctv\_frame";
    mimeType: string;
    storageKey: string;
    status: "ready" | "unavailable";
  }>;
  errorCode?: string; // safe enum only; no stack trace or prompts
  generationModel?: string;
  createdAt: Date;
  updatedAt: Date;
  readyAt?: Date;
}
```

Indexes:

* Unique `{ publicId: 1 }`.
* `{ status: 1, updatedAt: 1 }` for stale generation cleanup/operations.
* Optional TTL index on `createdAt` for the retention policy below; only enable after choosing a retention duration and confirming product expectations.

The internal `content.solution` is stored only server-side. A public response must use an allowlisted DTO mapper.

### 10.2 `PlayerProgress` collection

```ts
interface PlayerProgressDocument {
  \_id: ObjectId;
  caseId: ObjectId;
  guestSessionHash: string; // hash of anonymous cookie, never store raw cookie
  attempts: Array<{
    suspectId: string;
    correct: boolean;
    createdAt: Date;
  }>;
  solved: boolean;
  solutionRevealed: boolean;
  createdAt: Date;
  updatedAt: Date;
}
```

Indexes:

* Unique compound `{ caseId: 1, guestSessionHash: 1 }`.
* `{ updatedAt: 1 }` for optional cleanup.

Use an opaque random cookie value with sufficient entropy; hash it with a server-side utility before database storage. Cookie settings: `HttpOnly`, `SameSite=Lax`, `Path=/`, `Secure` in production, and a reasonable max age (e.g. 30 days). Do not use the guest cookie as authentication for private real-world data; it is only a game-progress identifier.

### 10.3 Optional `GenerationEvent` collection

Do not add a generation-events collection unless it materially simplifies reliable status polling. The `Case.stage` field and `updatedAt` are sufficient for MVP progress. Logs can record stage transitions with request/case correlation IDs but must avoid recording full user prompt or solution details.

### 10.4 Data retention

For MVP, document a configurable retention setting. A reasonable starting default is to retain generated cases for 30 days, then delete associated media and progress records. Do not enable a MongoDB TTL index on parent cases unless media cleanup is guaranteed; a periodic cleanup routine or explicit deletion flow must remove files first. If a retention job is out of scope, document that manual cleanup is required for local development and do not claim automatic deletion.

\---

## 11\. Generation lifecycle and failure handling

### 11.1 Lifecycle

1. Validate request and apply rate limit.
2. Create `Case` with `status=generating`, `stage=planning\_case`, public ID, and input metadata.
3. Respond `202 Accepted` immediately.
4. Run background generation in the server process for MVP. Keep the orchestration in a service, never in the controller.
5. Generate structured case JSON through Gemini.
6. Validate with Zod and deterministic case checks.
7. If invalid, issue at most one targeted repair/re-generation attempt.
8. Update stage to `building\_evidence` / `checking\_consistency` while preparing evidence.
9. Generate required visual evidence with bounded concurrency.
10. Save assets through the storage adapter; update media status.
11. If media is unavailable after retry, store an unavailable marker and preserve textual evidence.
12. Run final validator against all evidence and solution IDs.
13. Set `status=ready`, `stage=ready`, `readyAt` and update timestamp.
14. On non-recoverable failure, set `status=failed`, `stage=failed`, store a safe internal error code, and expose only a friendly UI message.

### 11.2 Background task caveat

A fire-and-forget task inside the Express process is acceptable for the local MVP only. Implement stale-job recovery at server startup: find jobs that remain `generating` beyond the configured timeout, mark them failed with a retryable code, and never silently reveal incomplete cases. Keep the generation function independent so a durable queue can replace it later. Do not introduce Redis solely for MVP.

### 11.3 Timeouts and retry policy

* Set an explicit timeout per Gemini request and a total generation timeout.
* Retry only transient failures such as network failures, 429, and 5xx, with bounded exponential backoff and jitter.
* Do not endlessly retry content blocks, invalid configuration, or deterministic validation errors.
* Limit core case generation to at most two full generation attempts (initial + one repair).
* Limit each image asset to at most two attempts.
* Never have the frontend repeat `POST /api/cases` automatically when a response is slow. Use the returned `caseId` and poll status.
* Ensure every asynchronous task handles errors and updates case status. Avoid unhandled promise rejections.

### 11.4 Error categories

|Code|Meaning|User-facing behavior|
|-|-|-|
|`VALIDATION\_ERROR`|Invalid form/request|Show field-level message|
|`CONTENT\_NOT\_SUPPORTED`|Scenario cannot be safely fictionalized|Ask user to revise the scenario|
|`AI\_RATE\_LIMIT`|Gemini quota/rate limit|Explain temporary capacity limit; allow retry later|
|`AI\_TIMEOUT`|Model request timed out|Offer retry|
|`AI\_INVALID\_OUTPUT`|Schema/semantic validation failed|Show generic generation failure and retry|
|`AI\_CONTENT\_BLOCKED`|Provider blocked generation|Ask user to change scenario|
|`AI\_UNAVAILABLE`|Provider/network unavailable|Offer retry and preserve no partial solution|
|`CASE\_NOT\_READY`|Player opened case too soon|Show generation status|
|`CASE\_NOT\_FOUND`|Unknown public ID|Show not-found page|
|`ATTEMPTS\_EXHAUSTED`|Player used all guesses|Show result only to that guest session|
|`RATE\_LIMITED`|Local/API limit exceeded|Ask user to wait before retrying|
|`INTERNAL\_ERROR`|Unexpected application failure|Generic error with request ID|

\---

## 12\. Security, privacy, and abuse protection

### 12.1 Secrets and configuration

* Keep `GEMINI\_API\_KEY`, `MONGODB\_URI`, cookie signing/hash secrets, and other credentials in server-side environment variables.
* Commit only `.env.example`, never `.env`.
* Never prefix server secrets with `VITE\_`.
* Redact secrets from logs and errors.
* Add `.env`, local media folders, build artifacts, and logs to `.gitignore`.

### 12.2 API security

* Use Helmet with a reasonable Content Security Policy compatible with the app.
* Configure CORS to allow only configured frontend origins; do not use wildcard origins with credentials.
* Rate-limit `POST /api/cases` more strictly than read endpoints. Suggested initial limits: 3 create requests per 15 minutes per IP and 10 accusations per minute per IP/session; tune for development and deployment.
* Add request-body size limits.
* Validate all request bodies/parameters using Zod.
* Escape/render all user and generated strings as text; do not use `dangerouslySetInnerHTML` for scenario/evidence text.
* Generate random public case IDs and asset IDs.
* Prevent path traversal in media retrieval; map asset IDs to storage keys on the server.
* Do not include the culprit in public DTOs, logs, or error payloads.
* Consider CSRF risks when using cookies; use same-site cookie policy, origin checks for mutations, and avoid cross-origin credentialed requests where possible.

### 12.3 Abuse and generation-cost controls

* Enforce max scenario length before calling Gemini.
* Do not permit a client-supplied model ID or arbitrary Gemini parameters.
* Limit one active generation per new case request, and deduplicate duplicate client submits using a client request ID/idempotency key if feasible.
* Limit image generation concurrency to two or less per case.
* Set global generation concurrency and request limits for the server.
* Apply safe per-IP limits even if a guest cookie can be rotated.
* Do not create a loop where polling triggers more model calls.

### 12.4 Privacy disclosures

Add a short privacy/AI notice near the creation form and in the footer:

* The scenario is sent to Gemini to create the fictional case.
* Do not enter private, confidential, or identifying information.
* Cases and generated media may be stored for a limited period for gameplay.
* The app is for entertainment and is not a real investigative service.

\---

## 13\. Frontend data and state management

### 13.1 State ownership

Server state:

* Case generation status.
* Case briefing, suspects, evidence, timeline.
* Attempt count and result visibility.

Client-only state:

* Currently selected suspect.
* Evidence filter.
* Open evidence modal/drawer.
* Confirmation dialog visibility.
* Temporary form values.

Do not store the hidden culprit in local storage or client state before the server returns a permitted result.

### 13.2 Loading, empty, and error states

Every data-driven page must account for:

* Initial loading.
* Generation in progress.
* Empty optional media.
* Not found.
* Provider/generation failure.
* Network failure and retry.
* Stale state after a guess was submitted in another tab using the same guest cookie/session.
* Attempts exhausted.

Use clear copy and meaningful actions rather than blank panels or endless spinners.

### 13.3 Polling behavior

* Poll only the status endpoint during generation.
* Use 1.5–2 second polling initially, then back off to 4–5 seconds after repeated network errors.
* Cancel polling on navigation, component unmount, or terminal status.
* Do not create multiple poll loops from rerenders.
* If page reloads, resume polling using the public case ID in the URL.

### 13.4 API client

Create one typed API client helper that:

* Prefixes a configured API base URL.
* Uses `credentials: "include"` for the anonymous session cookie when API is same-site/cross-origin configured appropriately.
* Parses the standard error envelope.
* Surfaces request IDs to UI in error states.
* Does not log full response bodies in production.
* Uses AbortController for cancellable fetches.

\---

## 14\. Environment configuration and local setup

### 14.1 Server `.env.example`

```dotenv
NODE\_ENV=development
PORT=4000
CLIENT\_ORIGIN=http://localhost:5173
MONGODB\_URI=mongodb://127.0.0.1:27017/ai\_mystery\_room
GEMINI\_API\_KEY=replace\_me
GEMINI\_TEXT\_MODEL=replace\_with\_supported\_text\_model
GEMINI\_IMAGE\_MODEL=replace\_with\_supported\_image\_model
GEMINI\_CONSISTENCY\_CHECK=true
GUEST\_COOKIE\_NAME=amr\_guest
GUEST\_COOKIE\_MAX\_AGE\_DAYS=30
PUBLIC\_CASE\_RETENTION\_DAYS=30
MAX\_ACTIVE\_GENERATIONS=3
MAX\_SCENARIO\_LENGTH=1500
```

Model IDs are intentionally placeholders in `.env.example`; check the official Gemini model catalog and account availability before use. Never invent a default model and assume it supports structured text and images.

### 14.2 Client `.env.example`

```dotenv
VITE\_API\_BASE\_URL=http://localhost:4000/api
```

Only public configuration belongs in client env variables.

### 14.3 Local setup expected in README

The README must provide verified, sequential instructions for:

1. Prerequisites (Node.js LTS, npm, MongoDB local service or Atlas URI, Gemini API key).
2. Installing dependencies for `client` and `server`.
3. Creating local `.env` files from examples.
4. Starting MongoDB.
5. Running client and server in separate terminals.
6. Running tests, lint, and type checks.
7. Troubleshooting missing environment variables, MongoDB connection failures, quota/rate limits, and failed image generation.

Do not claim the project is runnable until a developer has actually tested the documented commands.

\---

## 15\. Testing plan

Use unit tests, integration tests, and a small end-to-end smoke test. Mock Gemini in all standard automated tests; live Gemini calls should be an opt-in manual check so routine tests do not incur cost or depend on external quotas.

### 15.1 Unit tests — required

* Scenario/request Zod validation (minimum/maximum length, enum validation, fictional confirmation).
* Case schema validation and every invariant in Section 6.3.
* Public DTO mapper excludes `solution`, `culpritSuspectId`, prompts, filesystem paths, and internal fields.
* Media fallback behavior.
* Guest cookie generation and hashing utilities.
* Attempt logic: first wrong answer, second wrong answer, correct answer, third wrong answer, duplicate submit, post-solve submit, attempts-exhausted state.
* Time/timeline normalization.
* Gemini error normalization and retry categorization.

### 15.2 API integration tests — required

* `POST /api/cases` rejects invalid scenario and creates a generation job for valid input.
* Status endpoint returns only status metadata and never answer data.
* Case endpoint with an unknown ID returns 404.
* A case cannot be accused before ready.
* Case read payload omits solution fields even when MongoDB stores them.
* A correct accusation reveals the solution only to that guest session.
* A different guest cookie does not inherit another player's attempts or result.
* Three wrong guesses reveal the result only to the submitting guest session.
* Invalid suspect IDs are rejected.
* Duplicate concurrent accusations cannot exceed the three-attempt limit.
* Media endpoint rejects unknown asset IDs and path traversal attempts.
* Rate limits return a stable error envelope.

### 15.3 Frontend tests — required

* Form validation and creation submission.
* Generation page renders stages and stops polling when ready/failed.
* Case page renders suspects and evidence types.
* Evidence modal opens/closes and supports keyboard behavior.
* Suspect selection and accusation confirmation work on keyboard and touch-sized controls.
* Incorrect/correct/exhausted results show correct attempt counts and solution visibility.
* Missing image shows fallback without breaking evidence layout.

### 15.4 End-to-end smoke checklist

1. Open `/` and create a mystery with a valid fictional prompt.
2. Confirm a case ID is returned and the generation page appears.
3. Wait for success or trigger a mocked failure; ensure progress is accurate.
4. Open the ready case and refresh it; the case remains visible.
5. Open chat, image, CCTV, and document evidence.
6. Submit one wrong guess, refresh, and verify attempts persist.
7. Submit a correct guess (in test fixture) and verify the explanation appears.
8. Open same public link in a separate guest session and verify independent progress and no solution leak.
9. Test mobile layout at 360 px width.
10. Verify browser devtools/network responses do not contain `solution` before eligibility.

### 15.5 Commands

Set up scripts so the repository supports equivalents of:

```bash
npm run dev
npm run build
npm run lint
npm run typecheck
npm test
```

If a root workspace is not used, document the exact commands from `client` and `server`. All required checks must pass before the implementation is considered done.

\---

## 16\. Definition of done

The MVP is complete only when all P0 requirements are implemented and the following are true:

* \[ ] The app builds with no TypeScript errors.
* \[ ] Server and client run using documented local commands.
* \[ ] MongoDB connection and required indexes are configured.
* \[ ] Gemini case generation uses structured output and server-side validation.
* \[ ] User can create a case from the landing page and follow generation status.
* \[ ] Ready case contains five suspects and 6–8 evidence items with all mandatory types.
* \[ ] AI-generated visual evidence can be stored and served safely, with a usable fallback.
* \[ ] CCTV reconstruction is clearly marked as simulated AI-generated evidence.
* \[ ] User can inspect evidence and submit up to three guesses.
* \[ ] Correct guess or third wrong guess reveals the solution for that guest session only.
* \[ ] Public case API responses never leak the culprit or solution prematurely.
* \[ ] Separate guest sessions using the same public link have independent progress.
* \[ ] API key is never exposed to the client.
* \[ ] Error, loading, empty, and unavailable-media states are implemented.
* \[ ] Core tests, lint, type checks, and build pass.
* \[ ] README setup and environment instructions are accurate.
* \[ ] No fake buttons, placeholder routes, or dead-end CTAs remain in the MVP UI.

\---

## 17\. Implementation phases for Codex

Implement incrementally. Do not generate the entire application in one unreviewable pass. After each phase, run checks and update the README if behavior or commands changed.

### Phase 1 — Foundation

Deliver:

* Repository structure and TypeScript configuration.
* React/Vite client and Express server.
* Environment parsing/validation.
* MongoDB connection and Mongoose models.
* Health endpoint, standard error handler, request IDs, logging with redaction.
* Base layout, responsive styling tokens, route skeletons.

Acceptance: client and server start; health endpoint works; lint/typecheck/build pass.

### Phase 2 — Case API and deterministic gameplay

Deliver:

* Shared domain types and Zod schemas.
* Case CRUD/read/status DTO mappers.
* Guest cookie and `PlayerProgress` handling.
* Accusation and attempt rules.
* Mock generation fixture for local development/tests.

Acceptance: API integration tests pass, including solution-leak prevention. At this point a seeded/mock case can be played end-to-end without Gemini.

### Phase 3 — Gemini text generation

Deliver:

* `GeminiProvider` adapter using `@google/genai`.
* Environment-configurable model names.
* Structured-output generation, Zod validation, deterministic invariant checks, one repair attempt.
* Generation status stages and recoverable failure handling.

Acceptance: with a valid configured API key/model, a new case becomes ready using Gemini; invalid/unavailable generation is handled safely; mock tests remain deterministic.

### Phase 4 — Evidence rendering and generated media

Deliver:

* Chat transcript viewer.
* Document viewer.
* AI-generated image generation and media storage adapter.
* CCTV reconstruction player from generated frame(s).
* Media URL mapping, asset validation, and labeled fallbacks.

Acceptance: all mandatory evidence types appear and remain usable if image generation fails. The UI does not claim simulated CCTV is real footage.

### Phase 5 — Complete mystery room UX

Deliver:

* Landing page form.
* Generation progress page.
* Case briefing, suspects, timeline, evidence filters/details.
* Accusation confirmation, attempts counter, results and explanation.
* Share/copy controls if P1 fits.
* Mobile and keyboard accessibility polish.

Acceptance: the entire flow can be completed without manual API calls and no P0 controls are inert.

### Phase 6 — Hardening and release checks

Deliver:

* Rate limits, headers, cookie settings, origin checks, and privacy notice.
* Tests from Section 15.
* Error states, stale-job recovery, safe logs, README setup, `.gitignore`.
* Final responsive and answer-leak audit.

Acceptance: all Definition of Done items are checked off. Record known limitations honestly in README.

\---

## 18\. Instructions to Codex when using this specification

1. **Read the whole `spec.md` before coding.** Treat it as the requirement baseline.
2. Inspect the existing repository before creating or overwriting files. Preserve working code unless it conflicts with this spec.
3. Implement one phase at a time in the order in Section 17. Do not skip validation/tests to make progress appear faster.
4. Use shared TypeScript types and Zod schemas to prevent client/server contract drift.
5. Create a working mock/fixture path before integrating Gemini. The application must be testable without a paid/live AI call.
6. Do not expose Gemini keys, internal paths, prompts, or solution fields in client responses.
7. Never use a frontend-only hiding mechanism for the correct answer. The server controls when the solution is returned.
8. Do not add unrequested features such as authentication, admin panels, leaderboards, or payments.
9. If a detail is unspecified, choose the simplest secure option consistent with this spec and document the choice. Do not stop for routine clarifications.
10. After every phase, run tests, lint, type checks, and build; fix failures before continuing.
11. If a provider model name or SDK call is outdated, consult the linked official Gemini docs, update the adapter and this spec, and keep the rest of the application provider-independent.
12. Do not claim functionality is complete unless it is implemented and tested. Report remaining limitations precisely.

### Final expected deliverables

* Working MERN application matching this spec.
* `spec.md` (this document) retained in the repository root.
* `.env.example` files without real secrets.
* README with verified setup/run/test commands.
* Automated tests covering game rules, DTO secrecy, and core API behavior.
* A short completion report listing implemented phases, checks run, and any remaining known limitations.

\---

## 19\. Change-control rule

When requirements change:

1. Edit this spec first.
2. Update the relevant shared types/schema/API contract.
3. Implement the change.
4. Add or update tests for the new behavior.
5. Update README and this spec's version/date if the change is material.

Do not let prompt text, AI model output, UI mockups, or generated code override the product rules in this document.

