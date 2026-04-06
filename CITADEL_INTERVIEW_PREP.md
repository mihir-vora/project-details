# Citadel — Interview Prep (Simple Words)

Use this as **talking points**. Say it in your own voice. You only need to show you **get the problem**, **how the system fits together**, and **what you would do when things go wrong**.

---

## 1. One-line summary

**Citadel is one Go service that holds all tenant settings and feature switches.** Before, those settings lived in **DynamoDB** (one item per tenant) and often did not match each other. **Onboarding** new tenants was done in **Python** and often **did not finish** (no DB, no bucket, no migrations). Now other services call Citadel over **gRPC**. To read fast, we use **Redis** first, then **PostgreSQL** if Redis does not have it. When we create a tenant, we run **fixed steps in order**; if something breaks, we **undo** the steps we already did.

---

## 2. What problem did you solve?

**Before**

- **Settings in DynamoDB, per tenant**  
  There was no fixed “form” for the data. Over time the data **stopped matching**: someone **deleted a field**, **added a field** that should not be there, or **only half updated** a tenant. Each microservice could **expect different fields**. We had no one clear list of “these fields exist for everyone.”

- **Python onboarding often failed**  
  New tenants should get a **database**, **file storage (S3/OCI)**, and **schema updates (migrations)**. The Python flow often **stopped halfway**. New customers ended up **broken**, and engineers fixed things **by hand**.

**After (Citadel)**

- **Postgres** stores settings in **tables** with **migrations** so the shape of data is **the same for all tenants** and **changes in a controlled way**.

- **One gRPC API** so every service asks Citadel the **same way** — no more random edits to DynamoDB items for business settings.

- **Redis** is only for **speed**: check Redis first, if not there read Postgres and **fill Redis** again.

- **Tenant creation in Go**: steps run **one after another** (and some work in parallel where safe). If a step fails, we **roll back** what we already created so we do not leave a **half-made** tenant.

**Short answer for interviews:**  
*“We used DynamoDB per tenant but the documents went out of sync — wrong or missing fields. Onboarding in Python often did not create DB, storage, or run migrations. Citadel uses Postgres + one API, Redis for speed, and a Go flow with rollback.”*

---

## 3. High-level design (simple picture)

```mermaid
flowchart LR
  subgraph clients["Other services"]
    S1[Service A]
    S2[Service B]
    Sn[Service N]
  end

  subgraph citadel["Citadel"]
    GRPC[gRPC API]
    CTRL[Controller]
    REPO[Data layer]
  end

  subgraph data["Storage and tools"]
    REDIS[(Redis)]
    PG[(PostgreSQL)]
    K8S[Kubernetes]
    OBJ[File storage S3/OCI]
  end

  S1 & S2 & Sn --> GRPC
  GRPC --> CTRL
  CTRL --> REPO
  REPO --> REDIS
  REPO --> PG
  CTRL --> K8S
  CTRL --> OBJ
```

### What each part does (simple)

| Part | What it does |
|------|----------------|
| **Other services** | They need “settings for tenant X” or “is this feature on?” They call Citadel with **gRPC** (fast machine-to-machine calls). |
| **gRPC API** | The list of actions: get config, update config, create tenant, etc. Extra layers add **logging**, **crash recovery**, and **metrics** (how long calls take, errors). |
| **Controller** | **Runs the rules**: what happens when config changes? What are the **steps** to create a tenant? Talks to the data layer, K8s, and storage. |
| **Data layer** | On **read**: try **Redis**; if empty, read **Postgres**, then **save to Redis**. On **write**: update **Postgres**, then **clear or update Redis** so the next read is not old. |
| **Redis** | **Fast memory store**. Each tenant’s settings are stored as **JSON** under a key. Keys **expire** after **12–24 hours** picked **at random** so they do not all expire **at the same second** (that would spike load on Postgres). |
| **PostgreSQL** | **Main database** — this is what we **trust**. Replaced messy DynamoDB docs for **tenant business settings**. Tables and migrations keep data **even and clear**. The app uses **few direct DB connections** because **PgBouncer** sits in front. *DynamoDB can still be used for other things like **service discovery** — not for these tenant settings.* |
| **Kubernetes** | Used to **run migration commands** inside the cluster (e.g. exec into the right pod) so new tenant databases get the **right tables**. |
| **File storage** | A **bucket per tenant** for uploads and file features, created during onboarding. |

---

## 4. How do you handle “2.5M+ requests per day”?

**Quick math**

- 2.5 million ÷ 86,400 seconds in a day ≈ **29 calls per second** on average.
- Busy hours can be higher, but we are still talking **tens to low hundreds** of calls per second — fine for a small service that **mostly reads Redis**.

**Why it works**

1. **Most reads hit Redis** — very light work. Postgres mainly sees **first-time reads after cache expired** and **writes**.
2. **Small DB connection pool** works with **PgBouncer** so we do not open too many connections from the app.
3. **gRPC** is light for **many internal calls**.
4. **More pods**: run several Citadel copies; they all share Redis and Postgres. A **load balancer** splits traffic.

**If they ask “what if traffic doubles?”**  
*“We add more Citadel pods, watch Redis and Postgres, and keep random cache expiry so we do not get one giant spike when many keys go empty at once.”*

---

## 5. What is Redis for?

**Redis is a speed boost, not the master copy.**

- One key per tenant, e.g. `tenant_config:<name>`, holds **JSON** of that tenant’s settings.
- **Read**: Redis → if nothing there, **Postgres** → then **write into Redis** again.
- **Write**: Save to **Postgres** first, then **delete or replace** that tenant’s Redis key so nobody reads old data for long.
- **Expiry time** is **random between 12 and 24 hours** so tenants’ keys **do not all go empty at the same moment** (that would make everyone hit Postgres together).
- **Bulk tools** can fill Redis for many tenants at once after a deploy or fix.
- Sometimes a **region-level** key caches a **list** of configs (depends how you turned it on in code).

**Postgres is always the truth.** Redis can always be rebuilt from Postgres.

---

## 6. Why random cache expiry? (simple)

If **every** key dies at **exactly** the same minute, then **every** service misses Redis **together** and **Postgres gets hammered**.

**Random expiry** spreads those moments out so refresh happens **little by little**.

**One sentence:**  
*“We pick a random lifetime so cache keys don’t all expire together and smash the database.”*

---

## 7. Creating a new tenant — what happens?

**Old way:** Python often **stopped in the middle** — missing database, bucket, or migrations.

**Citadel (Go) way — rough steps**

1. **Save** default tenant row in Postgres (who created it, domain, etc.).
2. **Create** the tenant’s **Postgres database**.
3. **Create** their **storage bucket**.
4. **Run migrations** on app DB and search DB (can run **both at the same time**); often triggered via **Kubernetes**.
5. If **any** step fails: **undo** earlier steps (drop DB, remove bucket, delete row) so you do not leave junk behind.

**Why say this in an interview:** You fixed **half-finished tenants** by making steps **clear** and adding **undo** when something breaks.

---

## 8. Challenges while building Citadel — and how we handled them

Interviewers want **real problems**, not a feature list. Use **one or two** stories in detail; keep the rest as backup. Speak in **simple words** like below.

### 1) Moving from DynamoDB “bags of fields” to Postgres

- **Challenge:** Each tenant could look **different**. Moving to tables meant **mapping old items**, avoiding **lost fields**, and teaching all services **one new contract** (gRPC + protos).
- **How we overcame it:** We defined a **fixed Postgres model** and **sql migrations** so every change is **versioned**. Reads/writes go through **Citadel only**, so the **shape stays under control**. Any one-time **data move** (script or job) copies DynamoDB → Postgres with **checks** so nothing important is left behind.

### 2) Redis fast but easy to be “wrong” for a few seconds

- **Challenge:** If we only relied on **time-based expiry**, users could see **old** settings right after an update. If every key expired **at once**, Postgres would get a **traffic spike**.
- **How we overcame it:** After **every write** to Postgres we **clear or refresh** that tenant’s Redis key. For expiry we use a **random lifetime (about 12–24 hours)** so keys **don’t all go empty together**. Postgres stays the **source of truth**; Redis is a **copy** we can always rebuild.

### 3) Tenant settings are “wide” (many related tables)

- **Challenge:** Loading one tenant meant **many joins / preloads**. Doing that on **every** read is **slow** and loads Postgres.
- **How we overcame it:** We **preload** related tables in one DB round trip where it makes sense, then store a **JSON snapshot** in Redis for the **hot read path**. Most traffic becomes **Redis read + parse**, not a heavy DB query every time.

### 4) Postgres sat behind PgBouncer — app and ORM had to cooperate

- **Challenge:** Connection poolers like PgBouncer (especially **transaction** pooling) can **break** default **prepared statements** from ORMs. Wrong settings also cause **too many** open connections from the app.
- **How we overcame it:** We turned on **simple protocol** / disabled **prepared statements** for this client, used a **small pool** from the app (because PgBouncer already pools), and **short lifetimes** on connections so we don’t keep **stale** connections.

### 5) Tenant creation touches DB, bucket, and migrations — easy to stop halfway

- **Challenge:** The **Python** flow often left tenants **half built** (no DB, no bucket, or no migrations). That is hard to **debug** and **fix by hand**.
- **How we overcame it:** We rewrote the flow in **Go** as **clear steps**: save config → create DB → create bucket → run migrations (app + search can run **together**). If a step fails, we **undo** in **reverse order** (drop DB, delete bucket, remove row) so we don’t leave **orphan** resources.

### 6) Running migrations from the app via Kubernetes

- **Challenge:** Migrations must run **inside the cluster** against the **right** workload — wrong pod or failed **exec** means a **broken** new tenant. Two databases (main + search) **double** the risk.
- **How we overcame it:** We use **Kubernetes** helpers to **find the pod** and **run the migration command** remotely. We run **both** migration tracks and **check errors**; if they fail, we **rollback** the earlier provisioning steps instead of leaving a silent failure.

### 7) Some responses are hard to put in Redis (edge case)

- **Challenge:** A few code paths build objects that are **awkward to serialize** to JSON for cache — caching them wrong causes **bugs** or **panics**.
- **How we overcame it:** On those paths we **skip Redis** and read from **Postgres**, or we only cache a **smaller, safe** view. **Correctness** beats caching every path on day one.

### 8) Updates that must poke other systems (feature flags, etc.)

- **Challenge:** Changing a flag is not only a **DB update** — another service (e.g. live assist, battle card) may need to **know immediately**.
- **How we overcame it:** After a successful **repo update**, the **controller** compares **old vs new** config and runs **small handlers** that call the right **downstream APIs**. That keeps **side effects** in **one place** next to the update, not scattered in every caller.

---

**30-second answer (memorize loosely):**  
*“Biggest pains were: messy DynamoDB data we had to pin down with Postgres and migrations; cache correctness and not hammering DB on expiry — so invalidate on write plus random TTL; heavy tenant graphs — cache a JSON snapshot in Redis; PgBouncer — tune the Go/ORM client; and onboarding that used to die halfway — we rewrote it in Go with steps and rollback, plus K8s-driven migrations.”*

---

## 9. Problems you solved (simple table)

| Problem | What you can say |
|---------|-------------------|
| **Old data in Redis after an update** | We **update Postgres** and then **clear or refresh Redis** for that tenant. |
| **Too many cache misses at once** | **Random** cache lifetime **spreads** load. |
| **Big nested settings** | Load from Postgres with **related rows**; Redis holds one **JSON snapshot**; some rare types might skip Redis. |
| **PgBouncer** | App uses **simple queries** and a **small pool** so it plays well with the connection pooler. |
| **Tenant half-created** | **Rollback** steps so you do not hand-fix orphans. |
| **Seeing issues in prod** | **Metrics**: request time, errors, cache hits vs misses. |
| **Secrets / config** | **AWS Secrets Manager**, **DynamoDB** for things like **service discovery** (not tenant settings), env vars like **Redis URL**. |
| **Old DynamoDB settings** | Every tenant could look **different**; **Postgres + API** makes one **shared shape**. |
| **Old Python onboarding** | Hard to see **where it failed**; **Go + ordered steps + rollback** is **easier to test and repeat**. |

Pick **two or three** you really worked on and add **one real example** each.

---

## 10. Short Q&A (easy words)

**Q: If Redis and Postgres disagree, who wins?**  
**A:** **Postgres.** After we write, we **fix Redis**. There can be a **tiny delay**; we try to **clear cache on every write** so it stays short.

**Q: Why leave DynamoDB for tenant settings?**  
**A:** Items were **free-form** — easy to get **messy** (extra fields, missing fields, different per tenant). **Postgres + migrations** gives **one clear structure** and easier reports. We still use **AWS** for other jobs.

**Q: Why gRPC instead of REST?**  
**A:** **Inside** our own network, gRPC is **compact** and has **typed messages** — good when lots of services call each other.

**Q: What if Redis is off?**  
**A:** Ideally each read **falls back to Postgres** so the service **still works**, just slower. Check your code: Redis errors should behave like **“not in cache”** not **crash**. In prod you run **Redis with backup / failover**.

**Q: Feature flags?**  
**A:** Stored with tenant data; **same read path** and **same Redis idea**; **bulk changes** may need **cache refresh** for many tenants.

**Q: How do you test tenant creation?**  
**A:** **Staging**, maybe a **fake K8s** or test namespace, and **force a failure** on each step to see **rollback** works.

---

## 11. Closing line

*“Before Citadel, tenant settings were in DynamoDB and got messy — wrong fields, missing fields. New tenants were onboarded in Python and often missed database, storage, or migrations. Citadel puts settings in Postgres with one gRPC API, Redis for speed, and a Go onboarding flow with steps and rollback so new tenants actually finish.”*

---

*Matches your Citadel code: gRPC, Redis in front of Postgres, random cache lifetime, PgBouncer-friendly DB setup, K8s for migrations, tenant flow with rollback. Update any small detail if your prod setup differs.*
