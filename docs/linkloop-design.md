# LinkLoop — App Design Document

**Status:** Draft v1
**Date:** 2026-07-18

LinkLoop is a family app that lets parents/guardians send links (web articles,
YouTube/TikTok videos, social media posts, etc.) to their children, verifies
that the child genuinely viewed and engaged with the content, and applies
configurable consequences — both rewards and penalties — based on engagement.

---

## 1. Goals and Non-Goals

### Goals
- Let parents send any URL to a child's device with a due date and an
  expected engagement level.
- Measure *real* engagement (not just "the link was tapped") via an in-app
  URL interceptor / instrumented browser.
- Make consequences configurable per family: allowance adjustments,
  screen-time restrictions, device-usage limits, and positive rewards.
- Be transparent to the child: they can always see what is expected of them,
  by when, and what happens either way.
- Comply with child-privacy regulation (COPPA, GDPR-K / Age Appropriate
  Design Code).

### Non-Goals
- General web filtering / content blocking (that's a parental-control
  category of its own; we integrate with those tools rather than replace them).
- Covert surveillance. LinkLoop never hides from the child that engagement
  is being measured. This is both an ethical stance and a practical one —
  platform review guidelines (Apple/Google) reject covert child monitoring.
- Monitoring the child's *other* browsing. Only links sent through LinkLoop
  are instrumented.

---

## 2. Personas

| Persona | Needs |
|---|---|
| **Parent / Guardian** | Send links, set expectations and deadlines, see honest engagement reports, configure consequences, manage multiple children. |
| **Child (8–17)** | Clear queue of "things to look at", low-friction viewing, visibility into their own standing, ability to dispute ("I did watch it"). |
| **Co-parent / second guardian** | Shared visibility and shared consequence policy so children get consistent rules. |

---

## 3. System Overview

```mermaid
flowchart LR
    P[Parent App] -->|send link + policy| API[LinkLoop Backend]
    API -->|push notification| C[Child App]
    C -->|opens link in| WV[Instrumented Viewer\n(in-app browser / player)]
    WV -->|engagement events| API
    API -->|verdict + ledger update| ENG[Engagement Engine]
    ENG -->|consequence actions| CONS[Consequence Executors]
    CONS --> ST[Screen-time APIs\n(iOS Family Controls / Android)]
    CONS --> AL[Allowance ledger /\npocket-money integrations]
    API -->|reports| P
```

Three main components:

1. **Parent app** (iOS/Android + web dashboard) — sending, policy
   configuration, reporting.
2. **Child app** (iOS/Android) — link inbox, instrumented viewer, standing
   dashboard.
3. **Backend** — assignment lifecycle, engagement scoring, consequence
   engine, family/account management.

---

## 4. Core Flow: Send → View → Verify → Consequence

1. **Send.** Parent shares a URL into LinkLoop (share-sheet extension or
   in-app). They pick: which child(ren), a deadline (e.g. "by Sunday 6pm"),
   a required engagement level (see §6), an optional note ("this is about
   the school trip"), and optionally a comprehension check.
2. **Notify.** Child gets a push notification and the link appears in their
   LinkLoop inbox with the deadline and requirement clearly stated.
3. **View.** Tapping the item opens the content inside LinkLoop's
   instrumented viewer (§5). Engagement telemetry streams to the backend.
4. **Verify.** The Engagement Engine scores the session against the required
   level and produces a verdict: `engaged`, `partial`, `not_engaged`, or
   `unverifiable` (§6.4).
5. **Consequence.** On deadline expiry (or immediately on completion), the
   Consequence Engine applies the family's configured outcome (§7). Both
   parent and child are notified of the result.
6. **Dispute.** The child can flag a verdict ("the video wouldn't load");
   the parent can override any verdict manually. Parent override always wins.

Assignment state machine:

```
SENT → SEEN → IN_PROGRESS → { ENGAGED | PARTIAL | NOT_ENGAGED | UNVERIFIABLE }
   \____________ deadline passes with no completion ____________→ EXPIRED
DISPUTED and PARENT_OVERRIDDEN can follow any terminal state.
```

---

## 5. The URL Interceptor (Instrumented Viewer)

The core technical idea: links sent via LinkLoop are **rewritten to a
LinkLoop redirect URL** (`https://go.linkloop.app/a/<assignment-id>`) and are
only "creditable" when opened through the child app, which renders them in an
instrumented surface.

### 5.1 Interception layers

| Layer | Purpose |
|---|---|
| **Redirect URL** | Every assignment gets a unique tokenized URL. Opening it anywhere records *click* (weakest signal) and deep-links into the child app when installed. |
| **In-app WebView** (child app) | Articles and generic web pages render in a WebView with an injected measurement script: dwell time, scroll depth, visibility (page must be foreground), interaction events (taps/scrolls as liveness signals). |
| **Native player wrappers** | YouTube via the iFrame Player API (reports play/pause/seek/percent-watched). Vimeo similar. Audio/podcast via native player callbacks. |
| **Opaque-content fallback** | TikTok, Instagram, and most social apps prohibit embedding and can't be instrumented. LinkLoop opens them externally, measures only *time-away-then-returned* as a weak proxy, and relies on a comprehension check (§6.3) for verification. This limitation is surfaced honestly to the parent at send time: "Engagement for TikTok links can only be verified with a question." |

### 5.2 Anti-gaming measures

Children are excellent adversarial testers. Mitigations:

- **Foreground requirement:** timers pause when the app is backgrounded or
  the screen locks (app lifecycle + page visibility API).
- **Liveness sampling:** occasional lightweight "still there?" taps during
  long content — used sparingly (max 1 per 3 minutes) so it doesn't punish
  genuine viewing.
- **Playback-rate and seek detection:** watching a 10-minute video in 40
  seconds via seeking scores as `partial` at best.
- **Scroll-velocity sanity checks:** flick-scrolling an article to the
  bottom in 5 seconds ≠ reading it.
- **Comprehension checks** (§6.3) as the strongest signal, especially for
  content we can't instrument.
- We deliberately **do not** use camera-based attention tracking. It's
  invasive, unreliable, and disproportionate for this use case.

---

## 6. Engagement Model

### 6.1 Required engagement levels (chosen by parent at send time)

| Level | Requirement |
|---|---|
| **Opened** | Link opened in the child app. |
| **Viewed** | Content-type-specific threshold met (§6.2). |
| **Understood** | *Viewed* + comprehension check passed. |
| **Acknowledged** | *Viewed* + a short free-text reply to the parent ("what did you think?"). |

### 6.2 Default "Viewed" thresholds by content type

| Content type | Default threshold (parent-adjustable) |
|---|---|
| Article / web page | ≥70% scroll depth AND dwell ≥ max(45s, words ÷ 400 wpm) |
| YouTube / embeddable video | ≥80% watched at ≤1.5× speed, ≤2 large seeks |
| Short-form video (TikTok, Reels, Shorts) | Uninstrumentable → falls back to *Understood* (question required) or *Opened* |
| PDF / document | ≥80% of pages displayed, dwell scaled to length |
| Social post (text/image) | Dwell ≥ 15s (short content; question recommended) |

### 6.3 Comprehension checks

- Parent writes 1–3 questions manually, **or** LinkLoop generates them from
  the content (LLM-assisted; article text or video transcript). Parent
  reviews generated questions before sending.
- Multiple-choice or short answer; short answers are LLM-graded with parent
  visibility into the child's actual answer (parent can overturn grading).
- Retry policy configurable (default: 2 attempts, then `partial`).

### 6.4 Verdicts

`engaged` / `partial` / `not_engaged` / `unverifiable`. The `unverifiable`
verdict exists so that platform limitations (§5.1 fallback) never silently
count against the child — by default `unverifiable` applies **no penalty**
and prompts the parent to follow up in person.

---

## 7. Consequence Engine

### 7.1 Design principles

- **Rewards first.** Behavioral research and child-development guidance both
  favor positive reinforcement; the product defaults to reward-based
  policies, with penalties as an opt-in layer.
- **Bounded and proportionate.** Hard caps (e.g. penalties can never reduce
  allowance below a parent-set floor, never restrict device access to
  emergency contacts/calls, never affect school-required apps).
- **Transparent and predictable.** The child sees the exact policy up front:
  "If not viewed by Sunday: 30 min less game time Monday." No surprise
  punishments.
- **Reversible.** Every applied consequence can be undone by the parent with
  one tap, and auto-expires.

### 7.2 Configurable consequence types

| Type | Mechanism | Notes |
|---|---|---|
| **Allowance adjustment** | Internal allowance ledger (LinkLoop tracks pocket money) or integrations (GoHenry, Greenlight, Spriggy, Revolut <18) via their APIs where available | e.g. −$2 per missed link, +$1 per streak week. Floor and weekly cap enforced. |
| **Screen-time restriction** | iOS: Family Controls / ManagedSettings / DeviceActivity frameworks (requires Apple's Family Controls entitlement). Android: companion child-app using UsageStats + our device-admin profile, or delegation to Google Family Link routines where possible | e.g. reduce daily entertainment-app budget by 30 min for 1 day. Never blocks phone/SMS/emergency. |
| **App/category timeouts** | Same platform frameworks; category-scoped (e.g. games, social) | e.g. games unavailable until the link is completed ("gate" mode). |
| **Bedtime tightening** | Shift device downtime start earlier by N minutes | Capped at 60 min. |
| **Rewards** | Allowance bonus, screen-time bonus, streak badges, parent-defined perks ("choose Friday dinner") | Streaks: N consecutive on-time engagements → bonus. |

### 7.3 Policy configuration model

Policies are per-family, overridable per-child and per-assignment:

```yaml
policy:
  default_deadline: 48h
  grace_period: 12h            # late-but-done downgrades to 'partial', not 'missed'
  on_engaged:      { allowance: +1.00, streak: +1 }
  on_partial:      { }          # no penalty by default
  on_not_engaged:  { screen_time: -30m/1d, category: games }
  on_expired:      { allowance: -2.00 }
  on_unverifiable: { }          # never auto-penalize
  caps:
    allowance_floor: 5.00/week
    max_screen_time_penalty: 60m/day
    penalty_cooldown: 1/day     # at most one penalty applied per day
  escalation: off               # optional: repeated misses escalate within caps
```

### 7.4 Execution

Consequences are jobs with an `applied_at` / `expires_at` lifecycle, an audit
log visible to both guardians, and idempotent apply/revert operations against
the platform APIs. If a platform API fails (e.g. child device offline), the
job retries and the parent is told the consequence is *pending*, never
silently dropped.

---

## 8. Child Experience (deliberately first-class)

- **Inbox:** cards showing content preview, who sent it, why (parent note),
  deadline countdown, and the stakes ("worth +$1 / miss = −30 min games").
- **My standing:** current streak, allowance ledger, any active restrictions
  and when they expire.
- **Dispute button** on every verdict, with a required reason; notifies the
  parent.
- **Age-appropriate modes:** simplified UI + read-aloud for under-10s;
  more autonomy signals for teens (e.g. "snooze to tonight" self-scheduling).
- **No dark patterns:** no shame screens, no public leaderboards between
  siblings by default.

---

## 9. Data Model (core entities)

```
Family(id, name, policy_id)
Guardian(id, family_id, auth, role)
Child(id, family_id, birth_year, device_ids[], policy_overrides)
Assignment(id, child_id, sender_id, url, canonical_url, content_type,
           required_level, deadline, note, quiz_id?, state, verdict,
           created_at, completed_at)
EngagementSession(id, assignment_id, started_at, ended_at,
                  events[] {ts, type, payload},   # scroll, visibility, play, seek…
                  computed {dwell_s, scroll_pct, watch_pct, liveness_score})
Quiz(id, questions[], grading_mode) / QuizAttempt(...)
Policy(id, yaml_blob, version)                    # versioned; assignments pin a version
ConsequenceJob(id, child_id, assignment_id, type, params,
               state, applied_at, expires_at, reverted_by?)
LedgerEntry(id, child_id, amount, reason, assignment_id?)
AuditEvent(id, family_id, actor, action, subject, ts)
```

Retention: raw engagement events are aggregated into session summaries and
deleted after 30 days; only summaries and verdicts are kept. Content of the
links themselves is never stored beyond metadata (title, favicon, duration).

---

## 10. Backend API Sketch

```
POST   /assignments                    # parent sends a link
GET    /assignments?child_id=…&state=…
POST   /assignments/{id}/sessions      # child app opens the viewer
POST   /sessions/{id}/events           # batched telemetry (signed, rate-limited)
POST   /assignments/{id}/quiz-attempts
POST   /assignments/{id}/dispute
POST   /assignments/{id}/override      # guardian only
GET    /children/{id}/standing         # streaks, ledger, active consequences
PUT    /families/{id}/policy
GET    /families/{id}/audit
```

Telemetry events are signed with a per-session key issued to the child app to
raise the bar against spoofed "I watched it" requests from outside the app.

---

## 11. Platform & Stack Recommendation

| Layer | Choice | Rationale |
|---|---|---|
| Mobile apps | React Native (or Flutter) with **native modules** for iOS Family Controls / Android usage-stats & device policy | Shared UI; the restriction APIs are unavoidably native. |
| Backend | TypeScript (NestJS/Fastify) + PostgreSQL + Redis (queues for consequence jobs & telemetry ingestion) | Boring, reliable, easy to hire for. |
| Telemetry pipeline | Batched HTTPS events → queue → scoring worker | No streaming infra needed at this scale. |
| Quiz generation/grading | LLM API (content → questions; short-answer grading) with parent review gate | Keeps humans in the loop. |
| Web dashboard | Next.js | Parent reporting & policy editing. |

**Platform-approval note:** iOS Family Controls requires applying to Apple
for the entitlement, and both stores require the app to be honest, visible
parental-control software (it is). Screen-time enforcement ships as a
fast-follow; **MVP enforces allowance-ledger consequences only**, which need
no OS entitlements.

---

## 12. Privacy, Safety & Compliance

- **COPPA / GDPR-K:** verifiable parental consent at child-account creation;
  data minimization (§9 retention); no ads, no third-party trackers in the
  child app; child data never sold or used for model training.
- **Transparency to the child:** onboarding explains, in age-appropriate
  language, exactly what is measured. The child can view every data point
  collected about them.
- **Two-guardian consent option** for separated families: consequence policy
  changes can require both guardians to approve.
- **Abuse guardrails:** hard product-level caps on penalties (they exist even
  if a parent maxes out every setting); emergency communication is never
  restrictable; in-app guidance nudges families toward reward-weighted
  policies; support process for a child reporting misuse.

---

## 13. MVP → Roadmap

**MVP (3–4 months):** parent send flow + share extension, child inbox,
instrumented WebView + YouTube wrapper, engagement levels *Opened/Viewed*,
allowance ledger consequences, basic reporting, disputes/overrides.

**v1.1:** comprehension checks (manual authoring), streak rewards, web
dashboard, pocket-money app integration (one provider).

**v1.2:** iOS Family Controls screen-time enforcement (post-entitlement),
Android enforcement, LLM-generated quizzes, policy escalation, second
guardian flows.

**Later:** classroom/team variant (teachers/coaches sending required
viewing), sibling household analytics, more allowance providers.

---

## 14. Key Risks

| Risk | Mitigation |
|---|---|
| Short-form platforms (TikTok) can't be instrumented | Honest `unverifiable` verdict + comprehension-check fallback; set parent expectations at send time (§5.1). |
| Apple entitlement rejection / delay | MVP ships with allowance consequences only (§11). |
| Children gaming the telemetry | Layered anti-gaming (§5.2); comprehension checks as ground truth; parent override. |
| Punitive misuse harming the parent–child relationship | Reward-first defaults, hard caps, transparency, audit log (§7.1, §12). |
| Telemetry spoofing | Signed per-session events, server-side scoring only (§10). |
