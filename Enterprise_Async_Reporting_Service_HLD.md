# Enterprise Asynchronous Reporting Service — HLD (Interview Prep)

---

## 1. One-Line Summary (Elevator Pitch)

> "Users request a report through an API → we queue the work in Celery → a worker fetches data from DB in 50K-row chunks → processes it with Dask → writes a Parquet/Excel/CSV file → uploads it to S3 → sends the user a pre-signed download link."

---

## 2. High-Level Architecture Diagram (Mental Model)

```
User / Frontend
      │
      ▼
┌─────────────┐      ┌──────────────┐
│  Django API  │─────▶│  PostgreSQL  │  (report_request table: status tracking)
│  (REST)      │      └──────────────┘
└──────┬──────┘
       │  .delay()
       ▼
┌──────────────┐
│ RabbitMQ     │  (message broker for Celery tasks)
└──────┬───────┘
       │
       ▼
┌──────────────────────────┐
│   Celery Worker(s)       │
│  ┌────────────────────┐  │
│  │ Report Generator   │  │
│  │  • Query DB in     │  │
│  │    50K-row pages    │  │
│  │  • Dask DataFrame  │  │
│  │  • Write Parquet   │  │
│  │    chunks to /tmp  │  │
│  │  • Merge → Final   │  │
│  │    Excel/CSV       │  │
│  │  • Upload to S3    │  │
│  └────────────────────┘  │
└──────────────────────────┘
       │
       ▼
┌──────────────┐
│   AWS S3     │  (store final report file)
└──────┬───────┘
       │  pre-signed URL
       ▼
  User gets email / in-app notification with download link
```

---

## 3. Deep Dive — Every Component

---

### 3.1 Django REST API (Entry Point)

**What it does:**
- Exposes a `POST /api/reports/generate/` endpoint.
- Accepts: `report_type`, `filters` (date range, team, agent, etc.), `output_format` (CSV/Excel/PDF).

**Flow:**
1. Validates the request and user permissions.
2. Creates a row in the `report_requests` table with status = `QUEUED`.
3. Dispatches a Celery task: `generate_report.delay(report_request_id)`.
4. Immediately returns `202 Accepted` with the `request_id` — user doesn't wait.

**Why 202 and not 200?**
Because the work hasn't finished yet. `202` means "I accepted your request, I'll work on it in the background." The user can poll `GET /api/reports/{request_id}/status/` or wait for a notification.

**Interview tip — Why async?**
> "Reports can take 30 seconds to 10+ minutes depending on data volume. We can't keep the HTTP connection open that long — it would timeout, block the web server thread, and give a terrible UX. So we return immediately and process in the background."

---

### 3.2 Report Request Table (PostgreSQL)

Simple tracking table:

| Column          | Purpose                                                  |
|-----------------|----------------------------------------------------------|
| `id`            | Primary key (UUID)                                       |
| `report_type`   | e.g., `agent_performance`, `call_summary` (200+ types)   |
| `filters`       | JSON — date range, org_id, team, etc.                    |
| `status`        | `QUEUED → PROCESSING → COMPLETED → FAILED`              |
| `output_format` | CSV / Excel / PDF                                        |
| `s3_key`        | S3 object key after upload                               |
| `download_url`  | Pre-signed URL (set after upload)                        |
| `error_message` | Populated if task fails                                  |
| `created_at`    | Timestamp                                                |
| `completed_at`  | Timestamp                                                |

**Why this table?**
- Acts as the single source of truth for report status.
- Frontend polls this table to show progress.
- Enables retry — if a worker dies, we know which reports are stuck in `PROCESSING` and can re-queue them.

---

### 3.3 RabbitMQ (Message Broker)

**Role:** Sits between the Django API and Celery workers as the message queue.

**Why RabbitMQ?**
- **Guaranteed delivery** — RabbitMQ persists messages to disk. If the broker restarts, no tasks are lost. Critical for reports that take minutes to generate.
- **Acknowledgement-based** — A message is only removed from the queue after the worker explicitly ACKs it. If a worker crashes mid-processing, RabbitMQ automatically re-delivers the message to another worker.
- **Advanced routing** — RabbitMQ supports exchanges + routing keys, which lets us route different report types to different queues easily.
- **Battle-tested with Celery** — RabbitMQ is Celery's recommended broker. It handles backpressure, prefetching, and connection pooling out of the box.

**Key Config:**
- **Durable queues** — queues and messages survive broker restarts.
- **Prefetch count** = 1 — each worker picks only one task at a time. Prevents a single worker from hoarding tasks while others sit idle.
- Separate queues for priority: `reports_high`, `reports_default`, `reports_low` — so a small "daily summary" report doesn't wait behind a million-row export.
- **Dead Letter Queue (DLQ)** — tasks that fail after max retries are routed to a DLQ for manual inspection instead of being silently dropped.

---

### 3.4 Celery Workers (The Core Engine)

**What happens when a worker picks up a task:**

```
generate_report(report_request_id):
    1. Read report_request from DB
    2. Update status → PROCESSING
    3. Determine the query based on report_type + filters
    4. Fetch data in 50K-row chunks (chunked pagination)
    5. Process each chunk with Dask DataFrame
    6. Write intermediate Parquet files to /tmp
    7. Merge all chunks → final file (Excel/CSV)
    8. Upload to S3
    9. Generate pre-signed URL
   10. Update status → COMPLETED, store download_url
   11. Send notification (email / WebSocket)
```

**Worker Configuration:**
- Concurrency model: **Prefork** (one process per CPU core) — report generation is CPU-bound (data transformation, file writing).
- `--concurrency=4` on a 4-core machine = 4 reports processed in parallel.
- `soft_time_limit=1800` (30 min) — raises `SoftTimeLimitExceeded` so we can clean up temp files gracefully.
- `hard_time_limit=2100` (35 min) — force-kills if soft limit cleanup hangs.
- `acks_late=True` — worker ACKs the message only after successful completion, so if the worker crashes mid-processing, RabbitMQ re-delivers the task.

**How 200+ report types are handled:**

We use a **Registry Pattern**:

```python
REPORT_REGISTRY = {
    "agent_performance": AgentPerformanceReport,
    "call_summary": CallSummaryReport,
    "disposition_analysis": DispositionAnalysisReport,
    # ... 200+ entries
}
```

Each report class inherits from a `BaseReport` and implements:
- `get_queryset(filters)` — returns the Django QuerySet.
- `get_columns()` — column definitions.
- `transform(chunk_df)` — any report-specific transformations.

The Celery task simply does:

```python
report_class = REPORT_REGISTRY[report_request.report_type]
report = report_class(filters=report_request.filters)
report.execute()  # common pipeline: fetch → chunk → process → upload
```

This keeps the Celery task thin and all report-specific logic inside each report class.

---

### 3.5 Chunked Pagination (Handling Millions of Rows)

**The Problem:**
If you do `SELECT * FROM calls WHERE org_id=5` and it returns 3 million rows, loading all of them into memory at once will:
- Crash the worker (OOM kill).
- Lock the DB table for too long.
- Create a massive query that times out.

**The Solution — Cursor-based pagination in 50K batches:**

```python
def fetch_in_chunks(queryset, chunk_size=50_000):
    last_id = 0
    while True:
        chunk = list(
            queryset.filter(id__gt=last_id)
                    .order_by('id')[:chunk_size]
        )
        if not chunk:
            break
        last_id = chunk[-1].id
        yield chunk
```

**Why cursor-based (keyset) and not OFFSET/LIMIT?**
- `OFFSET 2000000 LIMIT 50000` — DB still scans 2 million rows to skip them. Gets slower with each page.
- `WHERE id > last_id ORDER BY id LIMIT 50000` — uses the primary key index. Equally fast for page 1 and page 100. O(1) per page.

**Why 50K rows per batch?**
- 50K rows × ~50 columns ≈ 20-40 MB in memory — fits comfortably in a worker with 512 MB–1 GB RAM per process.
- Small enough to not stress the DB connection.
- Large enough to minimize the number of round trips (3M rows ÷ 50K = 60 queries — manageable).

**Interview tip — if asked "why not stream directly?"**
> "Django's ORM doesn't natively support true server-side cursors in all DB backends. Cursor-based keyset pagination gives us the same benefit — constant memory, constant query time — and works reliably with PostgreSQL."

---

### 3.6 Dask DataFrames (Processing Engine)

**Why Dask and not Pandas?**
- **Pandas** loads everything into memory. 3 million rows = potential OOM.
- **Dask** works on partitions (chunks). Each partition is a Pandas DataFrame, but Dask manages them lazily — it only loads what's needed.

**How we use Dask in the pipeline:**

```python
import dask.dataframe as dd

# Step 1: Each 50K chunk from DB → Pandas DataFrame → write as Parquet partition
for i, chunk in enumerate(fetch_in_chunks(queryset)):
    df = pd.DataFrame(chunk)
    df = report.transform(df)  # report-specific transforms
    df.to_parquet(f'/tmp/report_{request_id}/part_{i}.parquet')

# Step 2: Read ALL partitions as a single Dask DataFrame
ddf = dd.read_parquet(f'/tmp/report_{request_id}/*.parquet')

# Step 3: Apply global operations (sorting, aggregation across all data)
ddf = ddf.sort_values('date')
result = ddf.compute()  # materialize only when writing final output

# Step 4: Write final output
result.to_excel(f'/tmp/report_{request_id}/final_report.xlsx')
```

**Key benefit:**
- Each chunk is processed independently → constant memory.
- Global operations (sort, groupby) are done by Dask in a memory-efficient way using its task scheduler.
- If a report is small (1K rows), this pipeline still works fine — it's just one partition.

**Interview tip:**
> "We use Pandas for per-chunk transforms because it's fast for small data. We use Dask when we need to do cross-chunk operations like global sort or aggregation — it handles the partitioning and scheduling for us."

---

### 3.7 Parquet as Intermediate Storage

**What is Parquet?**

Apache Parquet is a **columnar file format** — meaning it stores data column-by-column instead of row-by-row.

Think of it this way:

```
Row-based (CSV):          Columnar (Parquet):
─────────────────         ─────────────────────
Name,  Age, City          Name:  [Alice, Bob, Charlie]
Alice, 25,  Delhi         Age:   [25, 30, 28]
Bob,   30,  Mumbai        City:  [Delhi, Mumbai, Pune]
Charlie,28, Pune
```

**Why does columnar matter?**
- If you only need the "Age" column, Parquet reads **just that column** and skips the rest. CSV has to read every single row (all columns) just to get one column.
- Same-type values stored together compress extremely well — integers pack tightly, strings pack tightly.

**Why we use it as intermediate storage (not as final output):**

We don't send Parquet files to users — users want Excel/CSV. We use Parquet as a **temporary scratch format** between the "fetch from DB" step and the "merge into final file" step. Think of it like a staging area.

```
DB chunk 1 (50K rows) → part_0.parquet  ─┐
DB chunk 2 (50K rows) → part_1.parquet   ├─→ Dask reads all → final_report.xlsx
DB chunk 3 (50K rows) → part_2.parquet  ─┘
```

**Why Parquet here and not CSV/JSON?**

| Feature              | Parquet         | CSV            |
|----------------------|-----------------|----------------|
| File size            | 5-10x smaller   | Baseline       |
| Read speed           | Very fast       | Slow (parse)   |
| Column types         | Preserved       | Lost (all str) |
| Columnar access      | Yes             | No             |
| Compression          | Built-in (snappy) | None        |

**Practical impact:**
- 3M rows as CSV = ~2 GB on disk. As Parquet = ~200-400 MB. That's 5-10x disk savings.
- When Dask reads the Parquet partitions for the merge step, it's 5-10x faster than reading CSVs because there's no string parsing — data types are already encoded in binary.
- Data types (int, float, datetime) are preserved — a date stays a date. In CSV, everything becomes a string and you have to re-parse it.

**Simple analogy for the interviewer:**
> "Parquet is like a zip file that also makes your data smarter. It compresses well, preserves data types, and lets you read only the columns you need. We use it as a temporary scratch format between fetching data and producing the final report — it makes the intermediate read/write steps 5-10x faster and uses 5-10x less disk."

**Where are these files?**
- Written to `/tmp/report_{request_id}/` on the worker machine.
- Cleaned up after the final file is uploaded to S3.
- If the worker crashes, a cleanup cron deletes orphaned temp directories older than 24 hours.

---

### 3.8 S3 Upload & Pre-Signed URLs (Delivery)

**Upload flow:**

```python
import boto3

s3 = boto3.client('s3')
s3_key = f'reports/{org_id}/{request_id}/final_report.xlsx'

s3.upload_file(
    '/tmp/report_{request_id}/final_report.xlsx',
    'convin-reports-bucket',
    s3_key
)
```

**Pre-signed URL generation:**

```python
download_url = s3.generate_presigned_url(
    'get_object',
    Params={'Bucket': 'convin-reports-bucket', 'Key': s3_key},
    ExpiresIn=86400  # 24 hours
)
```

**Why pre-signed URLs?**
- The S3 bucket is **private** — no public access.
- The pre-signed URL is a temporary, signed link that lets the user download the file directly from S3 without going through our API server.
- Expires after 24 hours — security best practice.
- **Offloads bandwidth** — the user downloads directly from S3 (AWS's infra), not from our Django server. Our server never has to serve large files.

**Why S3 and not serve from our server?**
> "If 50 users download a 500 MB report simultaneously, that's 25 GB of bandwidth through our API server. With S3, AWS handles that — it's built for this. Our server just generates a signed link."

---

### 3.9 Notification System

Once the report is ready, the user needs to know. Two channels:

1. **Polling (simple):** Frontend calls `GET /api/reports/{id}/status/` every 5-10 seconds. When status = `COMPLETED`, it shows the download button.

2. **WebSocket / Email (better UX):**
   - Celery worker publishes a message to a Redis channel (Pub/Sub): `report_ready:{user_id}` (Redis is used here for caching/pub-sub, separate from RabbitMQ which is the task broker).
   - A Django Channels WebSocket consumer listens and pushes a real-time notification to the frontend.
   - Optionally, an email is also sent with the download link.

---

## 4. How Does It Handle Millions of Rows? (Step-by-Step Walkthrough)

**Scenario: User requests "All Calls Report" → 3 million rows.**

| Step | What Happens | Memory Used |
|------|-------------|-------------|
| 1 | API receives request, creates DB row, queues Celery task | Negligible |
| 2 | Worker picks task, reads report config | Negligible |
| 3 | Worker runs: `SELECT * FROM calls WHERE id > 0 ORDER BY id LIMIT 50000` | ~30 MB |
| 4 | Converts chunk to Pandas DF, applies transforms | ~30 MB |
| 5 | Writes chunk as `part_0.parquet` to /tmp | Disk I/O |
| 6 | **Frees the chunk from memory** | Back to ~0 |
| 7 | Repeats steps 3-6 for 60 chunks (3M ÷ 50K) | Peak ~30 MB |
| 8 | Dask reads all 60 Parquet files lazily | Metadata only |
| 9 | Dask applies global sort/aggregation partition-by-partition | ~30-60 MB |
| 10 | Writes final Excel/CSV file | Disk I/O |
| 11 | Uploads to S3, generates pre-signed URL | Network I/O |
| 12 | Updates DB status → COMPLETED | Negligible |

**Key takeaway: Peak memory never exceeds ~60 MB regardless of total data size.**

---

## 5. Failure Handling & Reliability

| Failure Scenario | How We Handle It |
|-----------------|------------------|
| **Worker crashes mid-processing** | `acks_late=True` → RabbitMQ re-delivers the task to another worker. Report status stays `PROCESSING`, new worker restarts from scratch. |
| **DB query times out** | Retry with exponential backoff: `@celery_task(autoretry_for=(OperationalError,), retry_backoff=True, max_retries=3)` |
| **S3 upload fails** | Same retry mechanism. Temp files remain on disk until upload succeeds. |
| **Worker runs too long** | `soft_time_limit` raises exception → worker logs error, updates status to `FAILED`, cleans up temp files. |
| **Duplicate requests** | Idempotency check — if a report with same `type + filters + date_range` was generated in the last hour, return the existing one. |
| **Orphaned temp files** | Cron job runs every 6 hours, deletes `/tmp/report_*` directories older than 24 hours. |

---

## 6. Scaling Strategy

| Bottleneck | Solution |
|-----------|----------|
| Too many reports queued | Add more Celery workers (horizontal scaling). Each worker is stateless — just add more containers. |
| DB getting hammered by chunk queries | Read replica — point report queries to a read replica, not the primary DB. |
| Large reports blocking small ones | Priority queues — `reports_high` (small/fast), `reports_default`, `reports_low` (massive exports). |
| S3 upload slow for huge files | Multipart upload — S3 SDK automatically uses multipart for files > 100 MB. |

---

## 7. Challenges Faced & How I Solved Them

---

### Challenge 1: Django QuerySet Eating All the RAM (OOM Kills)

**Problem:**
First version did `list(queryset)` — Django's ORM loads ALL rows into memory at once. A report with 500K rows was consuming 1.5-2 GB RAM and the Celery worker container was getting OOM-killed by Kubernetes.

**Why it happened:**
Django QuerySets have an internal cache. The moment you evaluate them (iterate, convert to list), Django fetches every row and creates a full Python object for each one. 500K Django model instances = massive memory.

**How I solved it:**
- Switched to **cursor-based (keyset) pagination** — fetch 50K rows at a time using `WHERE id > last_id ORDER BY id LIMIT 50000`.
- Used `.values()` instead of full model instances — returns plain dictionaries, ~3-4x less memory than model objects.
- Added `gc.collect()` after processing each chunk to force Python to release memory immediately.
- Set `--max-memory-per-child=300MB` on Celery workers — if a child process exceeds 300 MB, Celery kills and respawns it. Prevents slow memory leaks from accumulating.

**Result:** Peak memory dropped from ~2 GB to ~50-60 MB per worker process.

---

### Challenge 2: Large Reports Blocking Small Reports (Task Starvation)

**Problem:**
A user requests a small "daily summary" report (takes 3 seconds). But there are already 10 massive "all calls export" tasks (each takes 15 minutes) ahead in the queue. The small report waits 2+ hours. Users complained.

**How I solved it:**
- Created **separate priority queues**: `reports_high`, `reports_default`, `reports_low`.
- Small reports (< 10K rows estimated) go to `reports_high` with dedicated fast workers.
- Large exports go to `reports_low` with fewer but longer-timeout workers.
- Routing is automatic based on estimated row count from a quick `COUNT(*)` query before dispatching.

```python
estimated_count = queryset.count()
if estimated_count < 10_000:
    generate_report.apply_async(args=[request_id], queue='reports_high')
elif estimated_count < 500_000:
    generate_report.apply_async(args=[request_id], queue='reports_default')
else:
    generate_report.apply_async(args=[request_id], queue='reports_low')
```

---

### Challenge 3: DB Connection Pool Exhaustion

**Problem:**
When 15-20 Celery workers all run chunked queries simultaneously, each holding a DB connection for minutes, we started seeing `FATAL: remaining connection slots are reserved` errors. PostgreSQL maxed out its connection pool.

**Why it happened:**
Each Celery worker process opens its own DB connection. With `--concurrency=4` across 5 worker containers = 20 connections. Each connection stays open during the entire chunk loop (could be 5-10 minutes). Plus the Django API server also needs connections.

**How I solved it:**
- Pointed all report queries to a **read replica** — reports only read data, never write. This completely offloads the primary DB.
- Used **PgBouncer** (connection pooler) between Celery workers and the read replica — 20 workers share 5 actual DB connections through pooling.
- Added `CONN_MAX_AGE=60` in Django settings so idle connections are recycled, not held forever.
- Made each chunk query **release the connection** after processing by calling `connection.close()` at the end of each chunk iteration.

---

### Challenge 4: Worker Crashes Mid-Report (Lost Progress)

**Problem:**
A report processing 3 million rows takes 10 minutes. At minute 8, the worker crashes (OOM, deployment, spot instance reclaimed). All progress is lost. The task restarts from scratch — another 10 minutes wasted.

**How I solved it:**
- **acks_late=True** — RabbitMQ re-delivers the task to a healthy worker automatically.
- **Checkpoint mechanism** — after each 50K chunk is written to Parquet, we update a `last_processed_id` in the report_request row in the DB.
- On restart, the task checks: "Did I already process some chunks?" If yes, it resumes from `last_processed_id` instead of starting over.

```python
def generate_report(request_id):
    report_request = ReportRequest.objects.get(id=request_id)
    last_id = report_request.last_processed_id or 0  # resume point

    for chunk in fetch_in_chunks(queryset, start_after=last_id):
        process_and_write_parquet(chunk)
        report_request.last_processed_id = chunk[-1].id
        report_request.save(update_fields=['last_processed_id'])
```

**Result:** A 10-minute report that crashes at minute 8 now restarts and finishes in ~2 minutes (only remaining chunks), not 10 minutes.

---

### Challenge 5: Celery Worker Memory Leak Over Time

**Problem:**
Workers were fine initially but after running for 2-3 days, memory usage kept creeping up — from 200 MB to 800 MB+ — even between tasks. Eventually OOM-killed.

**Why it happened:**
- Django ORM's query logging (`django.db.connection.queries`) was storing every SQL query in memory in DEBUG mode.
- Python's memory allocator (glibc malloc) doesn't always return freed memory back to the OS — it keeps memory arenas for reuse, which looks like a leak.
- Large Pandas DataFrames leave fragments in memory even after `del`.

**How I solved it:**
- Ensured `DEBUG=False` in production (sounds obvious but was missed in one environment).
- Set `--max-tasks-per-child=50` — Celery kills and respawns each child process after processing 50 tasks. Fresh process = fresh memory. Small overhead but guarantees no leak accumulates.
- Set environment variable `MALLOC_ARENA_MAX=2` — limits glibc's memory arenas, forcing it to return memory to the OS sooner.
- Explicitly `del df` and `gc.collect()` after each chunk.

---

### Challenge 6: Excel File Size Limit (1M Row Cap)

**Problem:**
Excel has a hard limit of 1,048,576 rows per sheet. A report with 3 million rows can't fit in a single Excel file.

**How I solved it:**
- If rows exceed 1M, we automatically **split into multiple sheets** — Sheet1 (rows 1-1M), Sheet2 (rows 1M-2M), Sheet3 (rows 2M-3M).
- For very large exports (5M+ rows), we **default to CSV format** instead of Excel and notify the user — CSV has no row limit.
- Added a pre-check: estimate row count, and if > 1M, show a warning to the user in the UI before they confirm generation.

---

### Challenge 7: Pre-Signed URL Expiry Before User Downloads

**Problem:**
We set pre-signed URLs to expire in 1 hour. Some users generated a report, got busy, came back 3 hours later — link expired, download failed. They had to regenerate the entire report.

**How I solved it:**
- Increased expiry to **24 hours** — reasonable for most use cases.
- The file stays in S3 indefinitely (with a lifecycle policy to delete after 7 days).
- If the pre-signed URL expires, the user can click "Regenerate Link" in the UI — this just generates a **new pre-signed URL** for the same S3 file (instant, no re-processing needed).

```python
# "Regenerate Link" endpoint — no re-processing, just a new signed URL
def regenerate_download_link(request_id):
    report = ReportRequest.objects.get(id=request_id)
    new_url = s3.generate_presigned_url('get_object',
        Params={'Bucket': BUCKET, 'Key': report.s3_key},
        ExpiresIn=86400)
    report.download_url = new_url
    report.save()
    return new_url
```

---

### How to present challenges in the interview:

> "The biggest challenges were around **memory management** and **reliability**. Processing millions of rows in Django's ORM was blowing up memory — I solved it with cursor-based pagination and `.values()`. Workers leaking memory over days was fixed with `max-tasks-per-child` and malloc tuning. DB connection exhaustion was solved with a read replica + PgBouncer. And for reliability, I added a checkpoint mechanism so if a worker crashes mid-report, it resumes from where it left off instead of starting over."

---

## 8. Common Interview Questions & Answers

**Q: Why Celery and not just a background thread?**
> "A background thread dies if the server restarts. Celery tasks are persisted in RabbitMQ — they survive server restarts. Plus, Celery lets us scale workers independently from the API server."

**Q: Why not generate the report synchronously for small ones?**
> "We could, but having a single code path (always async) keeps the system simpler. No if/else branching. If the report is small, it finishes in 2-3 seconds anyway — the user barely notices."

**Q: What if two users request the same report at the same time?**
> "We check for duplicate requests. If the same report (same type, same filters, same time range) was requested within the last hour and is still processing or completed, we return the existing request_id instead of creating a new task."

**Q: How do you monitor this system?**
> "We use Flower (Celery's monitoring tool) to track queue depth, active workers, task success/failure rates. We also have Prometheus metrics for: reports generated per hour, average processing time by report type, failure rate. Alerts fire if the queue depth exceeds 100 or failure rate exceeds 5%."

**Q: Why Parquet and not just keep everything in memory?**
> "Memory is limited and expensive. A worker with 1 GB RAM can process a 10 GB dataset using Parquet as intermediate storage. We trade a bit of disk I/O speed for massive memory savings. Parquet is also columnar and compressed, so the disk I/O is actually very fast."

**Q: How do you handle different output formats (CSV, Excel, PDF)?**
> "The pipeline is the same until the final step. We always process data through Dask. At the end, we call different writers: `to_csv()`, `to_excel()`, or use a library like ReportLab/WeasyPrint for PDF. The output format is just a parameter."

---

## 9. Tech Stack Summary

| Component        | Technology          | Why                                    |
|-----------------|--------------------|-----------------------------------------|
| API Server       | Django REST Framework | Already our backend framework         |
| Task Queue       | Celery              | Battle-tested, Python-native           |
| Message Broker   | RabbitMQ             | Guaranteed delivery, durable queues, Celery's recommended broker |
| Database         | PostgreSQL          | Primary application database           |
| Data Processing  | Dask + Pandas       | Handles large data without OOM         |
| Intermediate I/O | Apache Parquet      | Compressed, typed, columnar, fast      |
| File Storage     | AWS S3              | Scalable, cheap, built-in CDN support  |
| File Delivery    | S3 Pre-signed URLs  | Secure, time-limited, offloads bandwidth |
| Monitoring       | Flower + Prometheus | Real-time queue and task visibility    |

---

*This document is your interview cheat sheet. Walk through the architecture diagram first, then go deep into whichever component the interviewer asks about.*
