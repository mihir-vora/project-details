# Automated Agent Coaching System — Interview Prep

---

## 1. The Problem We Are Solving

**Context**: Convin is a conversation intelligence platform. Companies have hundreds of call-center agents making thousands of calls daily. After each call, an AI audit system scores agents on parameters like "Objection Handling," "Greeting," "Product Knowledge," etc.

**The Problem**:

- Managers manually reviewed scores, identified weak agents, created training material, and assigned coaching — this took **hours per week per manager**.
- Training content was **generic** — every agent got the same material regardless of their specific weakness.
- No way to track if an agent actually completed and improved from coaching.

**What We Built**:
An automated system that:

1. **Detects** which agents are underperforming and on which specific parameters
2. **Generates** personalized training modules using LLM (ideal call examples, real bad-performance clips)
3. **Tracks** completion end-to-end with role-based access for managers and agents

---

## 2. High-Level Design (HLD)

```
                        ┌─────────────────────────┐
                        │    COACHING SETTINGS     │
                        │  (Citadel Config Store)  │
                        │                          │
                        │ • frequency: daily/weekly │
                        │ • threshold: 70%         │
                        │ • parameters, teams      │
                        │ • clip variant: AI/Peer  │
                        └────────────┬─────────────┘
                                     │ reads config
                                     ▼
┌──────────────┐    triggers    ┌──────────────────┐
│  SCHEDULER   │───────────────►│   ORCHESTRATOR   │
│  (Chronos /  │   cron job     │  (Celery Task)   │
│  Celery Beat)│                │                  │
└──────────────┘                └───────┬──────────┘
                                        │
                          ┌─────────────┼─────────────┐
                          │  fan-out    │             │
                          │  group()    │             │
                          ▼             ▼             ▼
                    ┌──────────┐  ┌──────────┐  ┌──────────┐
                    │  Rep 1   │  │  Rep 2   │  │  Rep N   │
                    │  Task    │  │  Task    │  │  Task    │
                    └────┬─────┘  └────┬─────┘  └────┬─────┘
                         │             │             │
              ┌──────────┴─────────────┴─────────────┘
              │
              ▼
    ┌───────────────────────────────────────────────────┐
    │           PER-REP COACHING PIPELINE               │
    │                                                   │
    │  1. SCORE ENGINE                                  │
    │     └─ Query audit scores → pick lowest N params  │
    │                                                   │
    │  2. MODULE BUILDER (per parameter)                │
    │     ├─ AI Improvement Clips (LLM + TTS → audio)  │
    │     ├─ Bad Performance Clips (real call snippets) │
    │     └─ Peer Clips (verified good clips)           │
    │                                                   │
    │  3. NOTIFICATIONS                                 │
    │     └─ Email / In-app / WhatsApp                  │
    └───────────────────┬───────────────────────────────┘
                        │
                        ▼
    ┌───────────────────────────────────────────────────┐
    │              LLM SERVICE LAYER                    │
    │                                                   │
    │  GptServiceFactory (Factory Pattern)              │
    │  ├─ ConvinGptClient (prod → GPT microservice)    │
    │  └─ MockGptClient  (dev/test → fixed responses)  │
    │                                                   │
    │  Services:                                        │
    │  • TranscriptSummaryService                       │
    │  • CoachingClipsService                           │
    └───────────────────────────────────────────────────┘
                        │
                        ▼
    ┌───────────────────────────────────────────────────┐
    │              DATA & CACHE LAYER                   │
    │                                                   │
    │  PostgreSQL ─── Models (Session, Module, Clips,   │
    │                 Stats)                             │
    │  Redis ──────── Distributed locks, clip cache     │
    │                 (sorted sets), transcript summary  │
    │  S3 ─────────── Audio clips, call recordings      │
    │  Chronos ────── Scheduler service (cron jobs)     │
    └───────────────────────────────────────────────────┘
```

---

## 3. HLD Components — Explained Simply

### A. Coaching Settings (Configuration Layer)

**What it is**: A Pydantic-validated configuration stored in Citadel (an external config service). Each org/tenant has its own settings.

**What it controls**:


| Setting                  | Options                                           | Purpose                               |
| ------------------------ | ------------------------------------------------- | ------------------------------------- |
| `frequency`              | daily, weekly, custom                             | How often coaching triggers           |
| `frequency_days`         | Binary string "0110100"                           | Which days of the week (for custom)   |
| `data_range`             | yesterday, last_2_days, last_7_days, week_to_date | How much call data to analyze         |
| `parameter_threshold`    | 1-100 (e.g., 70)                                  | Score below this = needs coaching     |
| `parameters_per_session` | 1-5                                               | Max weak areas per session            |
| `ai_coaching_variant`    | AI or Peer                                        | Use LLM-generated clips or peer clips |
| `assignment_logic`       | team, organization, subteam                       | Scope for content sharing             |
| `reminder_settings`      | days, recipients, expiry                          | When to remind and who to alert       |


**Interview line**: "All coaching behavior is config-driven and Pydantic-validated. Managers change settings via UI, no code deployment needed. If a setting is invalid, Pydantic rejects it at validation time."

---

### B. Scheduler (Triggering Service)

**What it is**: The system that decides *when* to run coaching generation.

**How it works**:

1. Manager sets frequency in Settings UI (daily / weekly / custom days)
2. When settings are saved, a task `create_daily_criteria_report_event_setting` runs
3. This task reads the frequency config and builds a **cron expression**:
  - **Daily** → `0 0 * * `* (midnight every day)
  - **Weekly** → `0 0 * * 3` (midnight every Wednesday, based on selected day)
  - **Custom** → `0 0 * * 1,3,5` (Mon, Wed, Fri — based on binary string)
4. Registers this cron with **Chronos** (our scheduler microservice) or **Celery Beat** (fallback)
5. At the scheduled time, Chronos/Celery Beat fires the `create_coaching_sessions` task

**Two scheduler backends**:

- **Chronos** (primary): External microservice, supports multi-tenant cron + one-time jobs
- **Celery Beat** (fallback): Django-Celery-Beat with `CrontabSchedule`, controlled by `USE_CELERY_BEAT` flag

**Interview line**: "We use a `PeriodicTasksManager` abstraction that supports both Chronos (our scheduler service) and Celery Beat. When a manager changes coaching frequency from daily to weekly, we regenerate the cron expression and re-register the job — no restart needed."

**If interviewer asks "Why not just use Celery Beat?"**:
"Celery Beat is single-process and doesn't scale well for multi-tenant SaaS. Chronos is our centralized scheduler that handles all tenants' cron jobs, with proper persistence and failure alerts."

---

### C. Orchestrator (Coaching Session Creator)

**What it is**: The Celery task that coordinates the entire coaching generation.

**Flow**:

1. Reads `CoachingSettings` → checks `create_coaching` flag (early exit if disabled)
2. Computes date range based on `data_range` setting (yesterday, last 7 days, etc.)
3. Gets all active agents filtered by configured `team_ids`
4. Fans out using `chain(group([per_rep_tasks]), report_task)`:
  - `group()` → all rep tasks run **in parallel** across Celery workers
  - `chain()` → after all complete, `send_coaching_report` fires

**Interview line**: "We use Celery's `group()` for parallelism — 100 agents = 100 parallel tasks across workers. Then `chain()` ensures the summary report email goes out only after all are done."

---

### D. Score Engine

**What it is**: Queries the audit system to find which parameters an agent is weak on.

**How**:

1. Queries `Score` model for the agent within the date range
2. Filters where `score_percentage < threshold` (e.g., below 70%)
3. Orders by score ascending (worst first)
4. Picks top N (configured `parameters_per_session`, max 5)

**Interview line**: "If an agent scored 40% on Objection Handling and 65% on Greeting, both below the 70% threshold — both become coaching topics. We always pick the weakest first."

---

### E. Module Builder

**What it is**: For each weak parameter, builds a learning module with staged content.

**Three types of clips**:


| Clip Type                 | Source                                                        | Purpose                                  |
| ------------------------- | ------------------------------------------------------------- | ---------------------------------------- |
| **AI Improvement Clips**  | LLM generates ideal conversation → TTS converts to audio → S3 | "Here's what a perfect call sounds like" |
| **Bad Performance Clips** | Agent's actual call snippets where they scored low            | "Here's what you did — self-reflect"     |
| **Peer Clips**            | Verified good clips from teammates on same parameter          | "Here's how your colleague handled it"   |


**Module stages** (rep progresses through):

1. `ParameterDescription` → What this parameter means and why it matters
2. `BadPerformanceClip` → Your actual bad call snippet
3. `AIClips` / `PeerClips` → The ideal/good example to learn from

**Interview line**: "Each module is a mini-lesson with three stages. The rep sees what they did wrong, then hears the ideal version. It's like a diff between bad and good."

---

### F. LLM Service Layer

**Design**: Factory + Strategy pattern.

```
GptClient (Abstract Base)
├── ConvinGptClient  →  POST to GPT microservice (production)
└── MockGptClient    →  Returns fixed JSON (development/testing)

GptServiceFactory
├── get_transcript_summary_service()
└── get_coaching_clips_service()
```

**Config toggle**: `Coachings.GPT.Client = "convin"` (production) or `"mock"` (dev/test)

**Interview line**: "Switching LLM providers is a config change, not a code change. We use Factory pattern so the business logic never knows which client it's talking to."

---

### G. Permission System


| Permission                 | Who               | What They Can Do                       |
| -------------------------- | ----------------- | -------------------------------------- |
| `ManageCoaching`           | Managers          | Create, edit, delete coaching sessions |
| `AssignCoaching`           | Managers + Admins | Assign sessions to specific reps       |
| `ReceiveCoaching`          | Agents            | Appear in assignable user lists        |
| `ViewEditCoachingSettings` | Admins only       | Change coaching configuration          |


**Interview line**: "A manager can assign coaching but can't change the threshold settings. An agent can view and complete only their own sessions. Admin has full access."

---

## 4. How Coaching Is Triggered — Full Scheduling Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    TRIGGER FLOW                              │
│                                                              │
│  1. Manager opens Settings UI → sets frequency = "weekly"    │
│     and selects "Wednesday"                                  │
│                                                              │
│  2. Backend saves settings → fires Celery task:              │
│     create_daily_criteria_report_event_setting()             │
│                                                              │
│  3. Task reads settings:                                     │
│     frequency = WEEKLY                                       │
│     frequency_days = "0010000"  (Wednesday = index 2)        │
│                                                              │
│  4. Builds cron: EventInterval.for_weekly(day_of_week="2")   │
│     → cron_expr = "0 0 * * 2"                               │
│                                                              │
│  5. Registers with scheduler:                                │
│     PeriodicTasksManager.schedule_cron_job(                  │
│       job_id = "coaching_session_creation",                  │
│       task_name = "coachings.tasks.create_coaching_sessions",│
│       cron_expr = "0 0 * * 2"                               │
│     )                                                        │
│                                                              │
│  6. Every Wednesday midnight → Chronos fires                 │
│     create_coaching_sessions()                               │
│                                                              │
│  7. If manager changes to "daily" → step 2-5 repeat          │
│     → cron becomes "0 0 * * *" → runs every day              │
└─────────────────────────────────────────────────────────────┘

Frequency Examples:
  daily    → "0 0 * * *"      → Every day at midnight
  weekly   → "0 0 * * 3"      → Every Wednesday at midnight
  custom   → "0 0 * * 1,3,5"  → Mon, Wed, Fri at midnight
```

**If interviewer asks: "What if the manager changes frequency while a coaching job is running?"**
→ "The `schedule_cron_job` uses `update_or_create` — it replaces the old cron with the new one. The currently running job completes normally; only future triggers change."

---

## 5. End-to-End Example Flow

**Scenario**: Company "TechCorp" has 50 agents. Settings: weekly coaching on Wednesday, threshold 70%, 3 parameters per session, AI clips enabled.

```
WEDNESDAY 12:00 AM
│
├─ Step 1: TRIGGER
│  Chronos fires create_coaching_sessions()
│
├─ Step 2: SETTINGS & DATE RANGE
│  Reads config → data_range = "last_7_days"
│  Computes: start = last Wednesday, end = this Wednesday
│
├─ Step 3: FAN OUT
│  Gets 50 active agents from configured teams
│  Creates Celery group: 50 parallel tasks
│  chain(group([rep_1_task, rep_2_task, ..., rep_50_task]), report_task)
│
├─ Step 4: PER-REP TASK (example: Agent "Ankit")
│  │
│  ├─ 4a. SCORE QUERY
│  │  Queries Ankit's audit scores for last 7 days
│  │  Finds: Objection Handling (40%), Greeting (65%), Closing (55%)
│  │  All below 70% → 3 parameters selected (sorted worst-first)
│  │
│  ├─ 4b. SESSION CREATION (inside transaction.atomic)
│  │  Creates CoachingSession + CoachingSessionStats for Ankit
│  │  Sets due date, reminders from settings
│  │
│  ├─ 4c. MODULE 1: "Objection Handling" (score: 40%)
│  │  │
│  │  ├─ Transcript Summary (team-level, cached)
│  │  │  Redis cache miss → acquire lock → call LLM
│  │  │  "Team handles refund disputes, billing complaints..."
│  │  │  Cache result with TTL → release lock
│  │  │  (Next agent on same team → cache HIT, skip LLM)
│  │  │
│  │  ├─ AI Improvement Clip
│  │  │  LLM generates ideal objection-handling conversation
│  │  │  TTS converts text → WAV audio → upload to S3
│  │  │  Store in Redis sorted set for reuse
│  │  │
│  │  └─ Bad Performance Clip
│  │     Find Ankit's actual call where he scored 40%
│  │     Trim relevant audio segment → upload to S3
│  │
│  ├─ 4d. MODULE 2: "Closing" (score: 55%) → same process
│  │
│  ├─ 4e. MODULE 3: "Greeting" (score: 65%) → same process
│  │
│  └─ 4f. NOTIFICATION
│     Send: "Ankit, you have a new coaching session. Due by next Tuesday."
│     Channel: email + in-app (from notification_settings)
│
├─ Step 5: ALL REPS DONE → REPORT
│  send_coaching_report() collects results from Redis cache
│  Builds summary: "45 sessions created, 3 failed (no scores), 2 skipped"
│  Emails report to configured manager emails
│
├─ Step 6: AGENT COMPLETES COACHING (over next few days)
│  │
│  ├─ Ankit opens session → watches bad clips → listens to AI clips
│  │  Progress tracked: ParameterDescription → BadClip → AIClip
│  │  Each clip view → ClipStats update → ModuleStats hook
│  │
│  └─ SESSION COMPLETION
│     All 3 modules done ✓
│     → CoachingSessionStats.status = COMPLETED
│     Manager gets completion notification
│
└─ DONE
```

---

## 6. Concurrency Handling

### Problem 1: 10 agents on the same team → transcript summary called 10 times

**Solution**: Redis distributed lock + cache per team

```
Lock key:  "{subdomain}:coachings:team:{team_id}:transcripts:summary:lock"
Cache key: "{subdomain}:coachings:team:{team_id}:transcripts:summary:storage"
TTL: 5 minutes (lock), configurable (cache)
```

First task acquires lock → calls LLM → caches → releases. Other 9 tasks find cache → skip LLM.

### Problem 2: AI clips for same parameter generated concurrently by multiple workers

**Solution**: Redis lock + sorted set as clip pool

- Lock per (team, parameter) prevents duplicate generation
- Generated clips stored in Redis sorted set with epoch timestamps
- Each rep gets clips after their "last used" epoch (no repeats)
- Worst case: duplicate generation, but idempotent — no data corruption

### Problem 3: Session creation must be all-or-nothing

**Solution**: `transaction.atomic()` wrapping the entire per-rep flow

- If clip creation fails → session + modules all roll back
- Notifications sent via `transaction.on_commit()` → only after successful commit

### Problem 4: Celery worker crashes mid-task

**Solution**: `acks_late=True` + `autoretry_for` with exponential backoff

- `acks_late`: task acknowledged only after completion, not on receive
- If worker dies, RabbitMQ re-queues the task
- `retry_backoff=True` + `retry_jitter=True` prevents thundering herd
- Max 5 retries before giving up

### Problem 5: Priority tasks blocked by heavy analytics work

**Solution**: Separate Celery queues

- **Priority queue**: Emails, reminders, notifications (low latency needed)
- **Analytics queue**: Internal peer clips, reporting (can wait)
- **Default queue**: Periodic scheduling tasks

---

## 7. Challenges & How We Solved Them

### Challenge 1: LLM-Generated Content Was Generic

**Problem**: Early clips said things like "Thank you for calling, how can I help?" — too generic, agents didn't find it useful.
**Solution**: Built `TranscriptSummaryService` that analyzes real team conversations first. Feeds actual customer personas, common pain points, and call flow patterns as context to every LLM call.
**Result**: Clips now reflect real scenarios the agent would face. Engagement improved.

### Challenge 2: Coaching Generation Was Too Slow at Scale

**Problem**: Each session needs 3-4 LLM calls. For 100 agents, that's 300-400 LLM calls sequentially = hours.
**Solution**: Three-layer optimization:

1. **Parallel execution**: Celery `group()` processes all reps concurrently
2. **Team-level caching**: Transcript summary and scenario cached per team (10 reps = 1 LLM call, not 10)
3. **Clip pooling**: AI clips stored in Redis sorted sets, reused across reps

**Result**: 100-agent generation: ~2 hours → ~15 minutes.

### Challenge 3: Tracking Session Completion Across Multiple Modules

**Problem**: A session has multiple modules + optional assessment. Each module has multiple clips completing at different times. How to know when the session is "done"?
**Solution**: Hook-based cascade (no polling):

- Clip viewed → `ClipStats` updates → triggers `ModuleStats` check
- All clips in module done → `ModuleStats` complete → triggers `SessionStats` check
- Session complete only when ALL modules done
**Result**: Real-time completion tracking with zero cron overhead.

### Challenge 4: Swapping LLM Providers Without Downtime

**Problem**: Needed to switch from one LLM to another without breaking production.
**Solution**: Factory + Strategy pattern:

- Abstract `GptClient` base class with `call_feature()` contract
- `GptServiceFactory` reads config → instantiates correct client
- Config change: `Coachings.GPT.Client = "convin"` → done
- `MockGptClient` for tests → zero LLM cost in CI
**Result**: Provider switch = config update, zero code changes.

---

## 8. Quick-Fire Interview Answers

**Q: Why pre-generate coaching instead of on-demand?**
→ "LLM calls take 3-5 seconds each. Pre-generating in batch means agents get instant access. Also allows the manager to review sessions before delivery."

**Q: How do you handle if LLM is down?**
→ "Celery retry with exponential backoff, max 5 retries. If all fail, that agent is skipped but others continue. Errors collected in the coaching report email so managers know."

**Q: Why Redis for caching and not the database?**
→ "Three reasons: (1) clips are ephemeral with TTL — Redis handles expiry natively, (2) we need atomic operations like distributed locks and sorted sets, (3) sub-millisecond reads for concurrent workers."

**Q: What if two managers change settings at the same time?**
→ "Settings are stored in Citadel with last-write-wins. The cron job is re-registered via `update_or_create`, so the last saved frequency wins. Currently running jobs complete normally."

**Q: What's the database schema look like?**
→ "Key models: `CoachingSession` → has many `CoachingModule` → has many `Clip`. Session has `CoachingSessionStats`, module has `CoachingModuleStats`, clip has `ClipStats`. Stats models track progress and drive the completion cascade via hooks."

**Q: How do you test this system?**
→ "`MockGptClient` returns deterministic responses. Factory switches to mock via config. Unit tests validate module creation logic without hitting any LLM. Integration tests in staging use real LLM."

---

## 9. Key Design Patterns (if asked)


| Pattern              | Where                                      | Why                                              |
| -------------------- | ------------------------------------------ | ------------------------------------------------ |
| **Factory**          | `GptServiceFactory`                        | Swap LLM clients without touching business logic |
| **Strategy**         | `ConvinGptClient` vs `MockGptClient`       | Same interface, different implementations        |
| **Observer/Hook**    | Clip → Module → Session completion cascade | React to state changes without polling           |
| **Cache-Aside**      | Transcript summary, clip pool              | Avoid redundant expensive LLM calls              |
| **Distributed Lock** | Redis locks for summary/clips              | Prevent concurrent duplicate generation          |
| **Fan-Out/Fan-In**   | Celery `chain(group(), report)`            | Parallel per-rep processing, then aggregate      |


---

## 10. Opening Line for Interview

> "I built an automated coaching platform that analyzes each agent's call performance scores, identifies their weakest areas, and generates personalized training — including LLM-created ideal call examples and real bad-performance clips for self-reflection. The entire pipeline is orchestrated through Celery with configurable scheduling (daily/weekly/custom), Redis-based concurrency control, and a pluggable LLM layer using Factory pattern."

