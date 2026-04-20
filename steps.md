# Smart Maritime Document Extractor (SMDE) - Implementation Steps

This document breaks down the entire SMDE assignment into actionable, stepwise tasks to ensure all requirements are met before submission.

## Phase 1: Project Initialization & Setup
- [x] Initialize the project (e.g., Node.js with TypeScript or Python with FastAPI).
- [x] Configure Git repository.
- [x] Set up environment variables and create `.env.example` (must include `LLM_PROVIDER`, `LLM_MODEL`, `LLM_API_KEY`).
- [ ] Set up Docker (`docker-compose.yml` for PostgreSQL database; optionally Redis if required by your queue).
- [ ] Configure the Database ORM/Query Builder (e.g., Prisma, Drizzle, or SQLAlchemy).
- [ ] Create and run initial migrations for the defined schema (`sessions`, `extractions`, `jobs`, `validations`).
- [ ] Set up the queue system (e.g., BullMQ, pg-boss, or in-process queue) for async background processing.
- [ ] Setup testing framework (e.g., Jest, Vitest, or PyTest).
- [ ] Create a basic `README.md` with setup instructions (must take < 5 mins to run).

## Phase 2: Core Services & Utilities
- [ ] **LLM Service:** Create an abstraction layer for the LLM Provider to easily swap models using environment variables without code changes.
- [ ] **LLM Reliability - Timeout:** Implement 30-second timeout handling for LLM API calls.
- [ ] **LLM Reliability - JSON Parsing:** Implement robust JSON extraction (finding outermost `{` and `}` to handle markdown artifacts).
- [ ] **LLM Reliability - Parse Recovery:** Implement a repair prompt mechanism for malformed JSON responses.
- [ ] **File Handling Service:** Implement file upload handling (accept `image/jpeg`, `image/png`, `application/pdf`, enforce 10MB limit). 
- [ ] **Rate Limiting:** Implement rate limiting middleware (10 req/min/IP) that returns `429 RATE_LIMITED` with `Retry-After` header.

## Phase 3: API Endpoint Implementation
### 1. `GET /api/health`
- [ ] Return status, version, uptime, and dependency checks (database, llmProvider, queue).

### 2. `POST /api/extract`
- [ ] Implement query param parsing (`?mode=sync` vs `?mode=async`).
- [ ] Apply Rate Limiting (10 req/min/IP).
- [ ] Implement file validation (size, type).
- [ ] Implement Deduplication logic (check SHA-256 hash against session; return `X-Deduplicated: true` if found without hitting LLM).
- [ ] **Async Mode:** Enqueue job, save to DB (`status: QUEUED`), return `202 Accepted` with `jobId`.
- [ ] **Sync Mode:** Process immediately and return full extraction result (`200`).
- [ ] **LLM Extraction Logic:**
  - [ ] Use the EXACT provided extraction prompt.
  - [ ] Handle image/pdf conversion to base64 for vision models.
  - [ ] Call LLM API.
  - [ ] Handle `confidence: "LOW"`: Implement automatic retry with a more focused prompt (filename + MIME type hints).
  - [ ] **Never Discard:** Store raw response and `status: FAILED` in DB on any total failure.
  - [ ] Save successful extraction to DB.
- [ ] Implement specific Error Code responses (e.g., `UNSUPPORTED_FORMAT`, `FILE_TOO_LARGE`, `LLM_JSON_PARSE_FAIL`).

### 3. `GET /api/jobs/:jobId`
- [ ] Fetch job from DB.
- [ ] Return appropriate status payload (`QUEUED`, `PROCESSING`, `COMPLETE`, `FAILED`).

### 4. `GET /api/sessions/:sessionId`
- [ ] Fetch all documents/extractions for the session.
- [ ] Calculate `overallHealth` (`OK`, `WARN`, `CRITICAL`) based on flags and expiry dates.
- [ ] Return summary JSON.

### 5. `POST /api/sessions/:sessionId/validate`
- [ ] Validate that session has at least 2 documents (`400 INSUFFICIENT_DOCUMENTS` if not).
- [ ] Design and write the **Validation Prompt** for cross-document compliance.
- [ ] Call LLM with the extraction records to assess compliance.
- [ ] Save validation result to `validations` table.
- [ ] Return structured response (overallStatus, missingDocuments, expiringDocuments, etc.).

### 6. `GET /api/sessions/:sessionId/report`
- [ ] Design the structured compliance report schema (demonstrate product thinking for a Manning Agent).
- [ ] Fetch data from DB (extractions + latest validation).
- [ ] Format and return the report (NO new LLM calls here).

## Phase 4: Testing & Refinement
- [ ] Write unit test(s) for JSON repair and extraction logic.
- [ ] Write integration test or create a Postman collection for the happy path.
- [ ] Verify proper TypeScript typing (eliminate `any` types).
- [ ] Ensure NO hardcoded credentials exist.
- [ ] Verify Queue persistence (jobs aren't lost on restart).
- [ ] Test edge cases (invalid file, too large, invalid JSON from LLM).

## Phase 5: Documentation & Written Requirements (Non-Coding)
- [ ] **CODE_REVIEW.md:** 
  - [ ] Review the junior engineer's PR.
  - [ ] Identify hard technical issues (Hardcoded API key, costly/wrong model `claude-opus-4-6`, missing timeout, PII saved to disk permanently, global state memory leak/mutation, broad prompt).
  - [ ] Write constructive feedback with a specific teaching moment (explaining *why* something is wrong).
- [ ] **ADR.md:** Answer the 5 questions directly:
  1. [ ] Sync vs Async defaults and file size concurrency thresholds.
  2. [ ] Queue choice, scaling to 500/min, failure modes.
  3. [ ] LLM Provider Abstraction details.
  4. [ ] Schema design risks and evolution (JSONB vs normalized).
  5. [ ] What was skipped (list at least 3 things and why).
- [ ] **README.md:** Finalize setup instructions.

## Phase 6: Bonus Features (Optional but Highly Recommended)
- [ ] Add webhook support (`webhookUrl` in extract request with HMAC signature).
- [ ] Add Retry endpoint (`POST /api/jobs/:jobId/retry`).
- [ ] Add Expiry alerting query (`GET /api/sessions/:sessionId/expiring?withinDays=90`).
- [ ] Conduct Provider benchmark (compare 2 LLMs) and add findings to ADR.
- [ ] Implement Prompt versioning in DB.

## Phase 7: Final Review & Submission
- [ ] Record 10-15 min Loom Walkthrough:
  - [ ] Live demo of `POST /api/extract` (Sync & Async).
  - [ ] Live demo of `POST /api/sessions/:sessionId/validate`.
  - [ ] 2-min explanation of queue approach.
  - [ ] One thing you'd change with more time.
- [ ] Verify all required files are present in the GitHub repo:
  - [ ] Source Code
  - [ ] `ADR.md`
  - [ ] `CODE_REVIEW.md`
  - [ ] `README.md`
  - [ ] `.env.example`
- [ ] Email the repository link and Loom link to hiring@skycladventures.com.
