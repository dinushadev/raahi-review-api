# Technical Plan: Review Replies API

**Status:** Draft, submitted for review before implementation
**Scope:** Providers reply to reviews written about them (one reply per review)

> Note: `docs/review_system_mvp_requirements.md` lists provider replies as out of scope for the MVP. Assessment 1 supersedes that constraint. The README and requirements doc will be updated during implementation.

---

## 0. Scope Decision: Provider Reviews Only

Replies apply to **`provider_reviews` only**, not `traveler_reviews`.

- `provider_reviews` holds reviews *about providers*, written by travelers. These are the only reviews a provider is "the one being reviewed" in.
- `traveler_reviews` holds reviews *about travelers*, written by providers. A provider replying there would be replying to their own review. A traveler replying would need a new role flow that is out of scope.
- Because reviews live in two tables, a single FK cannot point at both. Limiting to `provider_reviews` keeps a real foreign key (a polymorphic `review_type` + `review_id` would have none).

---

## 1. Database Schema Design

### Table: `provider_review_replies`

| Column | Type | Constraints | Default |
|---|---|---|---|
| `id` | `uuid` | PRIMARY KEY | `uuid_generate_v4()` |
| `review_id` | `uuid` | NOT NULL, FOREIGN KEY → `provider_reviews(id)` ON DELETE RESTRICT | |
| `provider_id` | `uuid` | NOT NULL, composite FOREIGN KEY `(review_id, provider_id)` → `provider_reviews(id, provider_id)` | |
| `reply_text` | `varchar(1000)` | NOT NULL, CHECK `char_length(reply_text) BETWEEN 20 AND 1000` | |
| `created_at` | `timestamptz` | NOT NULL | `now()` |
| `updated_at` | `timestamptz` | NOT NULL | `now()` |
| `deleted_at` | `timestamptz` | NULL (NULL = active, set = soft-deleted) | `NULL` |

### Constraint details

- **Foreign key to the review:** `review_id → provider_reviews(id)`. `ON DELETE RESTRICT` because reviews are soft-deleted in this system and rows are never physically removed. A physical delete must not silently erase replies.
- **Foreign key to the provider:** there is no `providers` table (it was dropped in migration `1738600000000-TwoTableReviewSchema`), so a plain FK to providers is impossible. Instead, `provider_reviews` gets a new `UNIQUE (id, provider_id)` constraint, and the reply references `(review_id, provider_id)` as a composite FK. The database then guarantees a reply's `provider_id` always equals the review's `provider_id`. A reply can never be linked to the wrong provider, even if application code has a bug.
- **One reply per review:** a **partial unique index**, `UNIQUE (review_id) WHERE deleted_at IS NULL`. One *active* reply per review is enforced by the database, and a provider can write a new reply after soft-deleting the old one.
- **Length check:** a CHECK constraint mirrors the DTO validation (20–1000), so bad data cannot get in through any other path.

### Indexes

| Index | Columns | Why |
|---|---|---|
| `uq_provider_review_replies_review_active` (partial unique) | `(review_id) WHERE deleted_at IS NULL` | Enforces one active reply per review. Also serves the batched lookup when listing reviews (`review_id IN (...) AND deleted_at IS NULL`). |
| `idx_provider_review_replies_provider` | `(provider_id)` | Look up all replies by a provider (provider dashboard, admin moderation later). |
| `UQ_provider_reviews_id_provider` (on existing table) | `(id, provider_id)` | Required target for the composite FK. |

### Timestamp type

The new table uses `timestamptz` instead of the repo's existing `timestamp`. The 48-hour window compares `created_at` to the current time, and `timestamp` without a timezone is ambiguous when the database and Node processes run in different timezones. `timestamptz` removes that risk.

---

## 2. API Endpoints

All endpoints:
- Base path: `/api/provider/reviews/:review_id/reply`. The `/provider` prefix routes authentication to the provider JWT secret in `UserContextMiddleware`.
- Guards: `AuthGuard` + `RolesGuard`, `@Roles('provider')`.
- Local dev auth: headers `x-user-id: <provider uuid>` and `x-user-role: provider`.
- `review_id` is validated with `ParseUUIDPipe` (invalid UUID → 400).
- Errors use the existing `HttpExceptionFilter` format: `{ "code": string, "message": string, "details"?: unknown }`.

**Reply object** (returned by POST and PUT):
```json
{
  "id": "5b0f6c1e-8d3a-4d6a-9a52-2f1c9e7b4a10",
  "review_id": "a1b2c3d4-0000-4000-8000-000000000001",
  "provider_id": "123e4567-e89b-12d3-a456-426614174000",
  "reply_text": "Thank you for travelling with us, we hope to see you again soon!",
  "created_at": "2026-11-26T10:00:00.000Z",
  "updated_at": "2026-11-26T10:00:00.000Z"
}
```

### 2.1 Create Reply

- **`POST /api/provider/reviews/:review_id/reply`**
- **Purpose:** the reviewed provider replies to a review about them.
- **Access:** role `provider`, and `user.id` must equal the review's `provider_id`.

Request:
```json
{ "reply_text": "Thank you for travelling with us, we hope to see you again soon!" }
```

Response `201 Created`: the reply object above.

| Status | When |
|---|---|
| 201 | Reply created |
| 400 | `reply_text` missing, not a string, shorter than 20 or longer than 1000 characters after trimming; `review_id` is not a UUID; unknown extra fields (global `forbidNonWhitelisted`) |
| 401 | No or invalid authentication |
| 403 | Role is not `provider`, or the review is about a different provider |
| 404 | Review does not exist |
| 409 | The review already has an active reply |
| 422 | Review is not `APPROVED` (PENDING, HIDDEN or DELETED reviews cannot be replied to) |

### 2.2 Update Reply

- **`PUT /api/provider/reviews/:review_id/reply`**
- **Purpose:** edit the reply text within 48 hours of creation.
- **Access:** role `provider`; only the reply's author (`reply.provider_id === user.id`).

Request:
```json
{ "reply_text": "Thank you for the kind words, we look forward to hosting you again!" }
```

Response `200 OK`: the updated reply object (`updated_at` changes, `created_at` does not).

| Status | When |
|---|---|
| 200 | Reply updated |
| 400 | Validation failure (same rules as create) |
| 401 | No or invalid authentication |
| 403 | Role is not `provider`, or the reply belongs to another provider |
| 404 | The review has no active reply (never replied, or soft-deleted) |
| 410 | More than 48 hours have passed since the reply's `created_at` |

### 2.3 Delete Reply

- **`DELETE /api/provider/reviews/:review_id/reply`**
- **Purpose:** soft-delete the reply. The row stays in the database with `deleted_at` set.
- **Access:** role `provider`; only the reply's author.

Request body: none.

Response `204 No Content`.

| Status | When |
|---|---|
| 204 | Reply soft-deleted |
| 400 | `review_id` is not a UUID |
| 401 | No or invalid authentication |
| 403 | Role is not `provider`, or the reply belongs to another provider |
| 404 | The review has no active reply (including already deleted) |

Deleting is allowed at any time, with no 48-hour restriction. The window applies to edits only.

### 2.4 View Replies (extension of an existing endpoint)

- **`GET /api/providers/:provider_id/reviews`** and **`GET /api/provider/:provider_id/reviews`** (both already exist and share one service method).
- Each review now includes its `id` and a `reply` object, or `null`.

Response `200 OK`:
```json
{
  "average_rating": 4.5,
  "total_reviews": 2,
  "reviews": [
    {
      "id": "a1b2c3d4-0000-4000-8000-000000000001",
      "rating": 5,
      "review_text": "Great trip",
      "reviewer_name": "Asha",
      "is_verified": true,
      "created_at": "2026-11-25T09:00:00.000Z",
      "reply": {
        "id": "5b0f6c1e-8d3a-4d6a-9a52-2f1c9e7b4a10",
        "reply_text": "Thank you for travelling with us, we hope to see you again soon!",
        "created_at": "2026-11-26T10:00:00.000Z",
        "updated_at": "2026-11-26T10:00:00.000Z"
      }
    },
    {
      "id": "a1b2c3d4-0000-4000-8000-000000000002",
      "rating": 4,
      "review_text": null,
      "reviewer_name": null,
      "is_verified": false,
      "created_at": "2026-11-24T09:00:00.000Z",
      "reply": null
    }
  ]
}
```

### Error response format (all endpoints)

```json
{
  "code": "GONE",
  "message": "Reply edit window has expired",
  "details": null
}
```
`details` is only present for validation errors, where it is the array of failed rules. Codes come from `HttpExceptionFilter`: `BAD_REQUEST`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `GONE`, `UNPROCESSABLE_ENTITY`.

---

## 3. Business Logic

### 3.1 Only one reply per review
Two layers, as the assessment requires:
1. **Application check:** before inserting, look for an active reply (`review_id = :id AND deleted_at IS NULL`). If one exists, throw `ConflictException` (409).
2. **Database guarantee:** the partial unique index on `review_id WHERE deleted_at IS NULL`. If two requests race past the application check, the second insert fails with Postgres error `23505`. The service catches it and returns the same 409. This is the same pattern `ReviewsService.create` uses.

### 3.2 Only the reviewed provider can reply
1. `RolesGuard` with `@Roles('provider')` rejects other roles (403).
2. The service loads the review from `provider_reviews` by id (404 if absent).
3. It requires `review.provider_id === user.id`; otherwise `ForbiddenException` (403).
4. The reply's `provider_id` is copied from the review, never from the request body. The composite FK enforces the match in the database too.

### 3.3 48-hour edit window
- `const REPLY_EDIT_WINDOW_HOURS = 48;` is a separate constant from the review window, which is 24 hours in `reviews.service.ts`.
- On update: `Date.now() - reply.created_at.getTime() > REPLY_EDIT_WINDOW_HOURS * 60 * 60 * 1000` → `GoneException` (410), consistent with the review edit window.
- The window is measured from the **reply's** `created_at`, not the review's. Edits do not extend it, since `created_at` never changes.
- Plain millisecond arithmetic is used instead of the existing `setHours` pattern, which mutates a Date copy and is harder to read.

### 3.4 Soft delete
- Delete sets `deleted_at = now()`. The row is never removed.
- Every read filters `deleted_at IS NULL`: the update and delete lookups and the review listing.
- Updating or deleting an already-deleted reply returns 404 (it no longer exists from the API's point of view).
- Because the unique index is partial, a provider can create a new reply after deleting the previous one. The old row stays as an audit record.

### 3.5 Edge cases

| Case | Handling |
|---|---|
| Whitespace-only or padded text | Trim before validation (`@Transform`), so 20 spaces fails the 20-character minimum |
| Text of 19 or 1001 characters | 400 from the DTO; CHECK constraint as a backstop |
| Reply to PENDING / HIDDEN / DELETED review | 422, because those reviews are not publicly visible |
| Review is hidden or deleted after a reply exists | The reply disappears with it, since the public list only returns APPROVED reviews |
| Provider replies to someone else's review | 403, with no information about the reply leaked |
| Two simultaneous POSTs | Unique index; the loser gets 409 |
| Update after window | 410 |
| Update or delete a deleted reply | 404 |
| Re-reply after delete | Allowed (partial unique index) |
| Non-UUID `review_id` | 400 via `ParseUUIDPipe` |
| Extra fields in body | 400 (`forbidNonWhitelisted`) |
| Invalid or unknown `review_id` in the public GET | Unaffected; replies are only attached to reviews already returned |

---

## 4. Integration Points

### 4.1 Replies in the existing GET reviews endpoint
Change in `ReviewsService.getSubjectReviews` (`src/reviews/reviews.service.ts`), provider path only:

1. Add `id` to the `select` list. It is currently omitted, but replies need it to match.
2. After the reviews page is fetched, run **one batched query** for replies:
   `replyRepo.find({ where: { review_id: In(ids), deleted_at: IsNull() } })`
3. Build a `Map<review_id, reply>` and attach `reply: { id, reply_text, created_at, updated_at } | null` to each review.

This is two queries total regardless of page size, so there is no N+1 problem. Pagination, sorting and the rating aggregate are untouched. Traveler reviews (`getTravelerReviews`) are unchanged: they get no `reply` field. Both `GET /providers/:id/reviews` and `GET /provider/:id/reviews` call the same service method, so both get replies.

Note: `GET /providers/:id/reviews` (in `ReviewsController`) currently requires authentication because of the class-level `@UseGuards(AuthGuard)`, while `GET /provider/:id/reviews` is public. This is existing behaviour and is not changed by this work.

### 4.2 Files to add

| File | Purpose |
|---|---|
| `src/database/entities/provider-review-reply.entity.ts` | TypeORM entity |
| `src/database/migrations/<timestamp>-AddProviderReviewReplies.ts` | Creates the table, constraints and indexes; adds `UNIQUE (id, provider_id)` to `provider_reviews`; includes `down` |
| `src/reviews/dto/create-reply.dto.ts` | `reply_text`: `@IsString`, trim transform, `@Length(20, 1000)`; Swagger decorators. The update endpoint reuses the same DTO. |
| `src/reviews/review-replies.service.ts` | Create, update and soft-delete logic |
| `src/reviews/review-replies.controller.ts` | The three routes, with guards, roles and Swagger |
| `src/reviews/review-replies.service.spec.ts` | Unit tests for the service |

### 4.3 Existing files to change

| File | Change |
|---|---|
| `src/database/entities/provider-review.entity.ts` | Add `@Unique(['id', 'provider_id'])` |
| `src/reviews/reviews.module.ts` | Register the new entity in `forFeature`, plus the new service and controller |
| `src/app.module.ts` | Add the new entity to the `entities` array (`synchronize` is `false`, so the migration is the source of truth) |
| `src/reviews/reviews.service.ts` | Inject the reply repository; attach replies in `getSubjectReviews`; add `id` and `reply` to `SubjectReviewsResult` |
| `src/reviews/reviews.service.spec.ts` | Provide the new repository mock; test the `reply` field |
| `README.md` | Add the three endpoints to the API table |

### 4.4 Existing code reused
- `ReviewStatus` enum for the APPROVED check.
- `AuthGuard`, `RolesGuard`, `@Roles`, `@User` for access control.
- `HttpExceptionFilter` and standard Nest exceptions (`ConflictException`, `ForbiddenException`, `GoneException`, `NotFoundException`) for the error format and codes.
- The `23505` duplicate-key catch pattern from `ReviewsService.create`.
- The hand-written SQL migration style with `SET search_path TO "<schema>"`.

### 4.5 Deferred (nice-to-have)
- Admin endpoint to moderate or hide replies.
- E2E tests.

---

## 5. Open Decisions for Reviewer

1. **Re-reply after delete:** the partial unique index allows it. If the preference is "one reply ever per review", change to a plain `UNIQUE (review_id)` and revive the soft-deleted row on re-create.
2. **Non-approved reviews:** replying returns 422. An alternative is 404, which hides their existence.
3. **`timestamptz`** for the new table, deviating from the repo's `timestamp` convention, for timezone-safe window checks.
4. **Composite FK** adds a unique constraint to `provider_reviews`. The cost is one extra constraint; the benefit is database-level provider integrity.
