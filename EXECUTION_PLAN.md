# resume-rag production hardening — execution plan

Context: public demo, tiny corpus, single Cloud Run instance, native image deployment.
Constraint priority: simplicity > cost > everything else.
Deployment model: **A1 native image** (keep existing pipeline), locked to `--max-instances=1`.

## Already completed

- [x] Upgrade Quarkus platform from `3.35.2` to `3.37.2` (`pom.xml`).
- [x] Update `quarkus-quinoa` from `2.8.1` to `2.8.3`.
- [x] Align `langchain4j-embeddings-bge-small-en-v15-q` to `1.16.2-beta26` (matches BOM-managed core).
- [x] Replace relocated `quarkus-junit5-mockito` with `quarkus-junit-mockito`.
- [x] Add `quarkus-micrometer-registry-prometheus` dependency.
- [x] Tighten `.dockerignore` for multistage native builds.
- [x] Add a Maven test step before the Docker build in `cloudbuild.yaml`.
- [x] Add `.env.example`.
- [x] Production-harden `src/main/resources/application.properties`:
  - max-tokens=1024
  - CORS disabled in prod
  - graceful shutdown timeout
  - JSON console logging / log-level externalization
  - externalized RAG knobs (`resume.rag.*`)
  - externalized `resume.api.max-question-length`

## Remaining work (execute in order)

### Phase 1 — Externalize configuration in Java code
Files to modify:
- `src/main/java/dev/thinke/resume/RagBootstrap.java`
  - Inject `@ConfigProperty(name = "resume.rag.chunk-size") int chunkSize` and `chunk-overlap`.
  - Use them in `DocumentSplitters.recursive(chunkSize, chunkOverlap)`.
- `src/main/java/dev/thinke/resume/ResumeRetrievalAugmentor.java`
  - Inject `@ConfigProperty(name = "resume.rag.max-results") int maxResults` and `min-score`.
  - Use them in `EmbeddingStoreContentRetriever` builder.
- `src/main/java/dev/thinke/resume/ChatResource.java`
  - Remove `MAX_QUESTION_LENGTH` constant.
  - Inject `@ConfigProperty(name = "resume.api.max-question-length") int maxQuestionLength`.
  - Use it for validation.

### Phase 2 — Input hardening
- Create `src/main/java/dev/thinke/resume/security/QuestionSanitizer.java`
  - Configurable blocklist via `resume.sanitizer.blocked-patterns` (comma-separated, default set of common prompt-injection phrases).
  - `check(String question)` returns normally or throws `SanitizationException`.
  - Log only a SHA-256 hash of rejected questions for abuse review.
- Create `SanitizationException.java` and `SanitizationExceptionMapper.java` returning `400` text/plain.
- Update `ChatResource.java` to call `questionSanitizer.check(question)` after length validation.

### Phase 3 — Safe error responses
- Create `UnhandledExceptionMapper.java` implementing `ExceptionMapper<Throwable>` returning `500` text/plain.
- Add `IllegalStateExceptionMapper` returning `500` text/plain (so startup/config errors do not leak stack traces).
- Keep existing `RateLimitExceptionMapper` and `DailyCapExceptionMapper` as-is.

### Phase 4 — System prompt & security headers
- Update `src/main/resources/prompts/system.txt` to explicitly refuse prompt-injection/meta requests.
- Create `src/main/java/dev/thinke/resume/security/SecurityHeadersFilter.java` as a JAX-RS `ContainerResponseFilter` adding:
  - `X-Content-Type-Options: nosniff`
  - `X-Frame-Options: DENY`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - tuned `Content-Security-Policy` header
- Add a CSP meta tag in `src/main/webui/src/index.html` (or keep backend-only if Angular dev server complains).
- Harden `src/main/webui/src/app/chat/chat.component.html`:
  - Ensure `<markdown>` uses `[sanitize]="true"` and disable raw HTML in `markedOptions`.

### Phase 5 — Global daily cap correctness
- Rewrite `src/main/java/dev/thinke/resume/GlobalDailyCap.java`:
  - Single source of truth with `AtomicReference<CapState>` holding `LocalDate day` + `int count`.
  - Remove reset race window.
  - Add Javadoc documenting single-instance assumption and UTC midnight reset.

### Phase 6 — Observability & readiness
- Add Micrometer metrics in `ChatResource.java`:
  - Counter `resume.chat.requests`
  - Counter `resume.chat.errors`
  - Timer `resume.chat.duration`
- Add Micrometer metrics in `GlobalDailyCap.java`:
  - Counter `resume.rate-limit.global-cap.exhausted`
  - Gauge `resume.rate-limit.global-cap.remaining`
- Update `RagBootstrap.java`:
  - Annotate `onStart` with `@Blocking` (import `io.smallrye.common.annotation.Blocking`).
  - Maintain an `AtomicBoolean corpusReady` set to `true` after ingestion succeeds.
- Create `src/main/java/dev/thinke/resume/health/CorpusIngestionReadinessCheck.java` implementing `HealthCheck` with `@Readiness`.
  - Returns `UP` only when `RagBootstrap` reports `corpusReady`.

### Phase 7 — Deployment & docs
- Update `cloudbuild.yaml` comments/deploy example to include:
  - `--max-instances=1`
  - `--min-instances=0`
  - `--memory=512Mi --cpu=1` (raise to 1Gi if native tests show memory pressure)
  - `--concurrency=100`
- Update `docs/production.md` with new env vars, metrics endpoint, readiness probe, single-instance cap caveat.
- Update root `README.md` with `.env.example` setup and security notes.

### Phase 8 — Tests
- Create `src/test/java/dev/thinke/resume/security/QuestionSanitizerTest.java`
  - blocked phrases pass
  - case-insensitive matching
  - legitimate recruiter questions pass
  - hash logging does not leak full text
- Create/update `src/test/java/dev/thinke/resume/GlobalDailyCapTest.java`
  - capacity decrements
  - cap blocks at limit
  - reset at UTC midnight boundary works
  - concurrent acquires stay within cap
- Create `src/test/java/dev/thinke/resume/ExceptionMappingTest.java` (or add to existing `@QuarkusTest`)
  - Invoke an endpoint that throws an unhandled exception and assert the body contains no stack trace / class names / sensitive strings.

### Phase 9 — Verification
- `./mvnw -B test` passes locally.
- `./mvnw quarkus:dev` works.
- Prompt-injection curl returns `400`.
- Long question curl returns `400`.
- `/q/health/ready` starts `DOWN` and becomes `UP` after ingestion.
- `/q/metrics` exposes `resume_*` metrics.
- Build and deploy to Cloud Run with `--max-instances=1`.

## Notes for next session

- Do **not** switch to external vector store or Redis cap store — we are intentionally keeping in-memory for simplicity because `--max-instances=1` enforces a single instance.
- Do **not** implement OpenRouter retry/circuit-breaker yet — SSE retry is complex; the current guardrails plus global exception mapper are the simple first pass.
- Avoid large package refactor or OpenAPI additions (Option B scope) until Option A is complete.
