# CampuShare API Contract (v1)

Source of truth for the frontend and backend teams. If an endpoint or field is not listed here, it does not exist. Change this file first, then change the code.

## 1. Conventions

| Topic | Rule |
|---|---|
| Base URL | `/api/v1` (frontend reads it from `VITE_API_BASE_URL`) |
| Format | JSON, UTF-8. Uploads use `multipart/form-data`. |
| Auth | HTTP-only session cookie (`SameSite=Lax`, `Secure` in production). The frontend sends `credentials: "include"`. |
| CSRF | Call `GET /auth/csrf` once, then send the token in the `X-CSRF-Token` header on every `POST`, `PATCH`, `DELETE`. |
| IDs | Integers. Articles are also addressed by `slug`. |
| Dates | ISO 8601 UTC, for example `2026-12-26T09:30:00Z`. |
| Field naming | camelCase in JSON. |
| CORS | Backend allows only the frontend origin, with credentials. |

### Pagination

Query: `?page=1&limit=12` (default limit 12, max 50).

```json
{ "data": [ ], "meta": { "page": 1, "limit": 12, "total": 87, "totalPages": 8 } }
```

### Error format (every non-2xx response)

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Some fields are invalid.",
    "fields": { "email": "Use your campus email address." }
  }
}
```

| HTTP | `code` | Meaning |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Invalid input; `fields` lists problems |
| 401 | `UNAUTHENTICATED` | Not logged in |
| 403 | `FORBIDDEN` | Logged in, but role or ownership is not enough |
| 403 | `EMAIL_NOT_VERIFIED` | Account exists but email is unverified |
| 404 | `NOT_FOUND` | Missing, or hidden from this user |
| 409 | `CONFLICT` | Duplicate (email, username) or invalid state change |
| 413 | `FILE_TOO_LARGE` | Upload exceeds the limit |
| 415 | `UNSUPPORTED_FILE_TYPE` | Upload is not JPEG, PNG or WebP |
| 429 | `RATE_LIMITED` | Too many requests |
| 500 | `SERVER_ERROR` | Unexpected failure |

## 2. Roles

Three roles: `reader` (default after email verification), `author`, and `admin`.

- `admin` is the combined **Editor/Admin** role: it reviews and approves articles, handles reports, features articles, verifies students and manages roles. There is no separate editor role in v1.
- A verified student can write, so `reader` and `author` have the same write permission. A user becomes `author` automatically when they publish their first article.
- `isTrustedAuthor` is a separate flag, set when an admin approves the author's first article.

## 3. Shared object shapes

### UserPublic
```json
{
  "id": 12, "username": "amina_b", "fullName": "Amina Bekele",
  "department": "Computer Science", "batchYear": 2024,
  "bio": "Third-year CS student.", "telegramHandle": "@amina_b", "githubHandle": "aminab",
  "isVerified": true, "role": "author",
  "followerCount": 42, "followingCount": 10, "isFollowing": false
}
```

### UserMe (adds private fields)
`UserPublic` plus `email`, `isTrustedAuthor`.

### AuthorSummary
`{ "id", "username", "fullName", "department", "batchYear", "isVerified" }`

### Category
`{ "id": 1, "slug": "campus-life", "name": "Campus Life", "description": "..." }`

Seeded slugs: `campus-life`, `academics`, `clubs-events`, `student-voices`, `career-opportunities`, `tech-innovation`.

### ArticleSummary
```json
{
  "id": 7, "slug": "surviving-your-first-month", "title": "Surviving Your First Month",
  "excerpt": "Where to eat, where to study...", "coverImageUrl": "https://.../cover.jpg",
  "category": { "slug": "campus-life", "name": "Campus Life" },
  "author": { "id": 12, "username": "amina_b", "fullName": "Amina Bekele", "department": "Computer Science", "batchYear": 2024, "isVerified": true },
  "tags": ["freshman", "tips"], "readingMinutes": 4,
  "likeCount": 18, "commentCount": 5, "isFeatured": false,
  "publishedAt": "2026-12-20T08:00:00Z",
  "viewer": { "liked": false, "bookmarked": true }
}
```
`viewer` is `null` for logged-out visitors.

### Article
`ArticleSummary` plus `bodyMarkdown`, `status` (`draft | pending | published | removed`), `updatedAt`, `rejectionReason` (nullable, only visible to the author).

### Comment
```json
{
  "id": 31, "articleId": 7, "parentId": null,
  "author": { "id": 15, "username": "dawit_t", "fullName": "Dawit Tesfaye", "department": "Engineering", "batchYear": 2023, "isVerified": true },
  "body": "Great tips!", "createdAt": "2026-12-21T10:00:00Z",
  "replies": [ ]
}
```
Top-level comments carry `replies` (one level only). Replies have `parentId` set and no `replies`.

## 4. Endpoints

Access column: **Public**, **User** (logged in and verified), **Owner** (resource owner), **Admin** (combined Editor/Admin).

### 4.1 Authentication

| Method and path | Access | Body | Success |
|---|---|---|---|
| `GET /auth/csrf` | Public | none | `200 { "csrfToken": "..." }` |
| `POST /auth/register` | Public | `email, password, fullName, username, department, batchYear` | `201 { "message": "Verification email sent." }` |
| `POST /auth/verify-email` | Public | `token` | `200 { "user": UserMe }` and logs the user in |
| `POST /auth/resend-verification` | Public | `email` | `200` (always, to avoid leaking accounts) |
| `POST /auth/login` | Public | `email, password` | `200 { "user": UserMe }` |
| `POST /auth/logout` | User | none | `204` |
| `GET /auth/me` | Public | none | `200 { "user": UserMe }` or `{ "user": null }` |
| `POST /auth/forgot-password` | Public | `email` | `200` (always) |
| `POST /auth/reset-password` | Public | `token, newPassword` | `200` |
| `POST /me/password` | User | `currentPassword, newPassword` | `200` |

Rules: email must end with the approved campus domain (configured on the server). Password minimum 10 characters. Username: 3 to 30 characters, lowercase letters, digits and underscore, unique. Login is limited to 5 failed attempts per 15 minutes per account and IP.

### 4.2 Users and profiles

| Method and path | Access | Notes |
|---|---|---|
| `GET /users/{username}` | Public | `200 { "user": UserPublic }` |
| `GET /users/{username}/articles?page=` | Public | Published articles only, `ArticleSummary` list |
| `PATCH /me` | User | Body: any of `fullName, department, batchYear, bio, telegramHandle, githubHandle`. Returns `UserMe`. |
| `POST /users/{username}/follow` | User | `204`. Idempotent. Cannot follow yourself (`409`). |
| `DELETE /users/{username}/follow` | User | `204` |

### 4.3 Categories

| Method and path | Access | Notes |
|---|---|---|
| `GET /categories` | Public | `{ "data": [Category with "articleCount"] }` |
| `GET /categories/{slug}` | Public | `{ "category": Category }`; articles come from `GET /articles?category=` |

### 4.4 Reading articles

| Method and path | Access | Notes |
|---|---|---|
| `GET /articles` | Public | Query below. Paginated `ArticleSummary` list. Published only. |
| `GET /articles/featured` | Public | Up to 5 featured `ArticleSummary` items |
| `GET /articles/{slug}` | Public | `200 { "article": Article }`. Drafts, pending and removed articles return `404` unless the viewer is the author or an admin. |

`GET /articles` query parameters:

| Param | Values | Default |
|---|---|---|
| `tab` | `latest`, `trending`, `following` (`following` needs login) | `latest` |
| `category` | category slug | none |
| `q` | search text (title, excerpt, body, tags) | none |
| `tag` | single tag | none |
| `page`, `limit` | integers | 1, 12 |

Trending score: `likes + 2 * comments` received in the last 7 days, ties broken by `publishedAt` descending.

### 4.5 Writing and publishing

| Method and path | Access | Body or notes |
|---|---|---|
| `POST /uploads/cover` | User | `multipart/form-data`, field `file`. JPEG, PNG or WebP, max 5 MB. Returns `201 { "url": "..." }`. |
| `POST /articles` | User | `title, excerpt, bodyMarkdown, categoryId, tags[], coverImageUrl?`. Creates a **draft**. Returns `201 { "article": Article }`. |
| `GET /me/articles?status=draft` | User | Own articles, any status. Paginated `Article` list. |
| `GET /me/articles/{id}` | Owner | Full article for editing |
| `PATCH /articles/{id}` | Owner, Admin | Partial update. Editing a published article keeps it published. |
| `POST /articles/{id}/submit` | Owner | Draft to publish. Trusted author: becomes `published`. Otherwise: becomes `pending`. Returns the updated `Article`. |
| `POST /articles/{id}/unpublish` | Owner | Published to draft |
| `DELETE /articles/{id}` | Owner (drafts), Admin | `204` |

Rules: title 5 to 120 characters, excerpt up to 300, body at least 200 characters, 1 to 5 tags (lowercase, hyphen allowed). The server generates `slug` (unique) and `readingMinutes` (about 200 words per minute). `bodyMarkdown` is sanitised before it is stored or rendered.

### 4.6 Engagement

| Method and path | Access | Notes |
|---|---|---|
| `POST /articles/{id}/like` | User | `200 { "likeCount": 19 }`. Idempotent. |
| `DELETE /articles/{id}/like` | User | `200 { "likeCount": 18 }` |
| `POST /articles/{id}/bookmark` | User | `204`. Idempotent. |
| `DELETE /articles/{id}/bookmark` | User | `204` |
| `GET /me/bookmarks?page=` | User | Paginated `ArticleSummary` list |

### 4.7 Comments

| Method and path | Access | Notes |
|---|---|---|
| `GET /articles/{id}/comments` | Public | `{ "data": [Comment with replies] }`, oldest first |
| `POST /articles/{id}/comments` | User | Body: `{ "body": "...", "parentId": null }`. `body` 1 to 2000 characters. `parentId` must be a top-level comment, otherwise `400`. Returns `201 { "comment": Comment }`. |
| `DELETE /comments/{id}` | Comment owner, article author, Admin | `204` (soft delete) |

### 4.8 Reports

| Method and path | Access | Body |
|---|---|---|
| `POST /articles/{id}/report` | User | `{ "reason": "spam | harassment | misinformation | inappropriate | other", "details": "..." }` |
| `POST /comments/{id}/report` | User | same |

Returns `201`. One report per user per item.

### 4.9 Admin and editorial

| Method and path | Access | Notes |
|---|---|---|
| `GET /admin/review-queue?page=` | Admin | Pending articles, oldest first |
| `POST /admin/articles/{id}/approve` | Admin | Publishes the article and sets the author's `isTrustedAuthor` to true |
| `POST /admin/articles/{id}/reject` | Admin | Body `{ "reason": "..." }`. Article returns to `draft` with `rejectionReason`. |
| `POST /admin/articles/{id}/feature` | Admin | Body `{ "featured": true }` |
| `POST /admin/articles/{id}/remove` | Admin | Sets status to `removed` |
| `GET /admin/reports?status=open` | Admin | Open reports with the reported item |
| `POST /admin/reports/{id}/dismiss` | Admin | `204` |
| `POST /admin/reports/{id}/resolve` | Admin | Removes the reported content, `204` |
| `GET /admin/users?verified=false&page=` | Admin | Users awaiting verification |
| `POST /admin/users/{id}/verify` | Admin | Marks the account verified |
| `PATCH /admin/users/{id}/role` | Admin | Body `{ "role": "admin" }` (allowed values: `reader`, `author`, `admin`). An admin cannot demote themselves. |

## 5. Example calls

### Register
```http
POST /api/v1/auth/register
{ "email": "amina@university.edu", "password": "a-long-passphrase", "fullName": "Amina Bekele",
  "username": "amina_b", "department": "Computer Science", "batchYear": 2024 }
```
`201 { "message": "Verification email sent." }`

Wrong domain returns:
```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Some fields are invalid.",
  "fields": { "email": "Use your campus email address." } } }
```

### List trending articles in a category
```http
GET /api/v1/articles?tab=trending&category=academics&page=1&limit=12
```
`200 { "data": [ArticleSummary, ...], "meta": { "page": 1, "limit": 12, "total": 34, "totalPages": 3 } }`

### Create then submit an article
```http
POST /api/v1/articles
{ "title": "How I Prepared for Finals", "excerpt": "A simple weekly plan.",
  "bodyMarkdown": "## Start early\n...", "categoryId": 2, "tags": ["exams", "study-tips"] }
```
`201 { "article": { "id": 41, "status": "draft", ... } }`

```http
POST /api/v1/articles/41/submit
```
`200 { "article": { "id": 41, "status": "pending", ... } }` (first-time author) or `"published"` (trusted author).

## 6. Rate limits

| Action | Limit |
|---|---|
| Login | 5 failed attempts per 15 min per account and IP |
| Register, forgot-password, resend-verification | 5 per hour per IP |
| Create article, upload | 20 per hour per user |
| Comment | 30 per hour per user |
| Like, bookmark, follow | 120 per hour per user |

Exceeding a limit returns `429` with a `Retry-After` header.

## 7. Change log

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-12-26 | First draft from the CampuShare specification v2.0 |
| 1.1 | 2026-12-26 | Combined Editor/Admin role (`reader`, `author`, `admin`); backend fixed to Laravel + MySQL |
