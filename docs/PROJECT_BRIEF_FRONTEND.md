# CampuShare: Frontend Project Brief

Paste this at the start of every AI session, or keep it in the repo as `docs/PROJECT_BRIEF.md` (or `CLAUDE.md`) so the AI reads it automatically. Then give one small task prompt at a time.

## Role
You are a senior frontend engineer on CampuShare, a multi-user campus blog platform. I am on the frontend team. A separate backend team builds the REST API described in `docs/api-contract.md`.

## Product
Verified university students write and publish articles on campus topics (student life, academics, clubs and events, student voices, careers, tech). Readers like, comment, bookmark and follow authors. Admins (the combined Editor/Admin role) review content and manage users.

Tone: friendly, student-focused, clean and modern. Mobile-first. Light and dark mode.

## Roles and what each sees
| Role | Can do |
|---|---|
| Visitor | Read public pages only. Any action that changes data redirects to `/login`. |
| Reader | Like, comment (2 levels), bookmark, follow, and write articles. |
| Author | A reader who has published. A first article goes to "pending review"; after approval the author is trusted and publishes immediately. |
| Admin | Combined Editor/Admin: review queue, reports, feature articles, verify students, manage roles. |

The UI hides what a role cannot use. The backend enforces permissions; never rely on the UI for security.

## Tech stack
React + TypeScript + Vite, React Router, Tailwind CSS, TanStack Query, React Hook Form + Zod, MSW for the mock API.
No backend code. One typed API client reads `VITE_API_BASE_URL` and sends `credentials: "include"`. Fetch the CSRF token from `GET /auth/csrf` and send it as `X-CSRF-Token` on every POST, PATCH and DELETE.

## Routes
- Public: `/login` `/register` `/forgot-password` `/about` `/guidelines`
- Discovery: `/` `/categories` `/categories/:slug` `/search` `/blog/:slug`
- Writing: `/write` `/write/:id` `/dashboard`
- Account: `/u/:username` `/following` `/reading-list` `/settings/profile` `/settings/account`
- Admin: `/admin` `/404` `/500`

Home (`/`) has a Featured strip and a feed with tabs Latest, Trending, Following, plus category chips.

## Data entities
users, categories (6 fixed), articles (`draft | pending | published | removed`), comments (max 2 levels), article likes, bookmarks, follows. Exact shapes are in the API contract.

## Rules
1. Follow `docs/api-contract.md` exactly. Never invent endpoints or fields. If something is missing, list it under "Questions" instead of guessing.
2. Every screen handles loading (skeletons), empty, error and unauthorized states.
3. Validate forms on the client with Zod, and show server `error.fields` next to the matching inputs.
4. Render Markdown through a sanitiser. Never use `dangerouslySetInnerHTML` with raw user content.
5. Accessible by default: semantic HTML, labels, visible focus, keyboard navigation, sufficient contrast.
6. Responsive at 375px, 768px and 1280px.
7. Until the backend is ready, use MSW handlers that match the contract.
8. Keep components small and typed. Put API calls in `src/api/`, hooks in `src/hooks/`, pages in `src/pages/`.

## Out of scope
Chat and DMs, real-time features, WYSIWYG editor, video or file attachments, user-created categories, native apps.

## Output format
Give file paths, then complete code per file. End with "Assumptions" and "Questions".

## Task prompt template
```
Task: build <screen or feature> (<route>).
Includes: <UI parts>.
Endpoints: <from the contract>.
States: loading, empty, error, unauthorized, <others>.
Roles: <who sees what>.
Done when: works against the mock API; responsive at 375px and 1280px; no console errors.
```
