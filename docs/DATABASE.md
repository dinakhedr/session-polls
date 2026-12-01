# Session Polls — Database Reference

This document describes the Supabase database behind **Session Polls** (`dinakhedr/session-polls`, live at `session-polls.vercel.app`). It is the reference for rebuilding the database in a new Supabase project after the current one is deleted.

> **Rebuilding in one sentence:** create a new Supabase project, run `supabase/schema.sql` once in the SQL Editor, create the host user, turn off public sign-ups, and put the new project's URL and publishable key into Vercel. The full checklist is in [section 9](#9-rebuilding-the-database-in-a-new-supabase-project).

---

## Contents

1. [Overview](#1-overview)
2. [Entity relationship diagram](#2-entity-relationship-diagram)
3. [Tables](#3-tables)
4. [Relationships and delete behaviour](#4-relationships-and-delete-behaviour)
5. [Security (Row Level Security and permissions)](#5-security-row-level-security-and-permissions)
6. [Database functions (RPC)](#6-database-functions-rpc)
7. [Triggers and automatic behaviour](#7-triggers-and-automatic-behaviour)
8. [Live updates (Realtime)](#8-live-updates-realtime)
9. [Rebuilding the database in a new Supabase project](#9-rebuilding-the-database-in-a-new-supabase-project)
10. [Before deleting the current project](#10-before-deleting-the-current-project)
11. [Moving existing data to a new project (optional)](#11-moving-existing-data-to-a-new-project-optional)
12. [File history](#12-file-history)

---

## 1. Overview

| Item | Value |
|---|---|
| Database | Supabase (PostgreSQL), schema `public` |
| Sign-in | Supabase Auth, email + password, **sign-ups disabled** (host accounts are created manually) |
| Setup file | `supabase/schema.sql` — creates everything in one run |
| App connection | Two Vercel environment variables: `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` (the older name `NEXT_PUBLIC_SUPABASE_ANON_KEY` also works) |
| Tables | 5 — `partners`, `programs`, `sessions`, `polls`, `votes` |
| Who uses it | **Hosts** (signed-in users) manage everything they own. **Participants** are anonymous: they never touch tables directly, only two controlled functions (`get_live_state`, `cast_vote`) |

### The hierarchy

```
Partner            e.g. ICEALEX
└── Program        e.g. ECH Impact Edition
    └── Session    e.g. Impact Business Canvas (Oct21-5pm) — has a 6-digit join code
        └── Poll   a question: multiple choice, rating scale or word cloud
            └── Vote   one answer per participant device per poll
```

---

## 2. Entity relationship diagram

GitHub draws this diagram automatically.

```mermaid
erDiagram
    AUTH_USERS ||--o{ PARTNERS : owns
    AUTH_USERS ||--o{ PROGRAMS : owns
    AUTH_USERS ||--o{ SESSIONS : owns
    PARTNERS   ||--o{ PROGRAMS : "has"
    PROGRAMS   ||--o{ SESSIONS : "has"
    SESSIONS   ||--o{ POLLS : "has"
    SESSIONS   |o--o| POLLS : "active_poll_id (on screen)"
    POLLS      ||--o{ VOTES : "receives"

    PARTNERS {
        uuid id PK
        uuid owner_id FK
        text name
        timestamptz created_at
    }
    PROGRAMS {
        uuid id PK
        uuid owner_id FK
        uuid partner_id FK
        text name
        timestamptz created_at
    }
    SESSIONS {
        uuid id PK
        uuid owner_id FK
        uuid program_id FK
        text title
        text code "6 digits, unique"
        uuid active_poll_id FK
        boolean show_results
        timestamptz created_at
    }
    POLLS {
        uuid id PK
        uuid session_id FK
        int position
        text question
        text kind "choice | rating | words"
        text_array options
        boolean allow_multiple
        int scale_max "5 or 10"
        text results_mode "live | after_close"
        int duration_seconds "timer, nullable"
        timestamptz closes_at "timer end, nullable"
        boolean is_open
        timestamptz created_at
    }
    VOTES {
        bigint id PK
        uuid poll_id FK
        text voter_id "anonymous device ID"
        int_array choices
        int rating
        text answer
        timestamptz created_at
    }
```

---

## 3. Tables

### 3.1 `partners`

Organisations Dina runs programs with (clients, donors, universities).

| Column | Type | Rules / default | Meaning |
|---|---|---|---|
| `id` | `uuid` | primary key, `gen_random_uuid()` | |
| `owner_id` | `uuid` | → `auth.users.id`, default `auth.uid()`, delete cascade | The host who owns it |
| `name` | `text` | 1–120 characters | e.g. `ICEALEX` |
| `created_at` | `timestamptz` | default `now()` | |

### 3.2 `programs`

A program belongs to one partner.

| Column | Type | Rules / default | Meaning |
|---|---|---|---|
| `id` | `uuid` | primary key | |
| `owner_id` | `uuid` | → `auth.users.id`, default `auth.uid()`, delete cascade | |
| `partner_id` | `uuid` | → `partners.id`, **delete cascade** | Parent partner |
| `name` | `text` | 1–120 characters | e.g. `ECH Impact Edition` |
| `created_at` | `timestamptz` | default `now()` | |

Index: `programs_partner_idx (partner_id)`.

### 3.3 `sessions`

One live event (a class, workshop slot or day). Participants join it with its code.

| Column | Type | Rules / default | Meaning |
|---|---|---|---|
| `id` | `uuid` | primary key | |
| `owner_id` | `uuid` | → `auth.users.id`, default `auth.uid()`, delete cascade | |
| `program_id` | `uuid` | → `programs.id`, **delete cascade**, nullable | `null` = "Sessions without a program" on the dashboard |
| `title` | `text` | 1–120 characters | |
| `code` | `text` | **unique**, 6 digits, generated automatically, never changes | The join code shown with the QR code |
| `active_poll_id` | `uuid` | → `polls.id`, on delete **set null** | The poll currently on screen; `null` = welcome/QR screen |
| `show_results` | `boolean` | default `true` | Session-wide "Show / Hide results" switch on the presenter screen |
| `created_at` | `timestamptz` | default `now()` | |

Indexes: unique on `code`; `sessions_program_idx (program_id)`.

### 3.4 `polls`

The questions inside a session.

| Column | Type | Rules / default | Meaning |
|---|---|---|---|
| `id` | `uuid` | primary key | |
| `session_id` | `uuid` | → `sessions.id`, **delete cascade** | |
| `position` | `int` | default `0` | Order in the session (0, 1, 2…) |
| `question` | `text` | 1–300 characters | |
| `kind` | `text` | `'choice'`, `'rating'` or `'words'` | Multiple choice, rating scale, word cloud |
| `options` | `text[]` | default `{}`; **2–10 options when `kind = 'choice'`** | Answer options (multiple choice only) |
| `allow_multiple` | `boolean` | default `false` | Multiple choice: allow several answers |
| `scale_max` | `int` | `5` or `10`, default `5` | Rating: 1–5 or 1–10 |
| `results_mode` | `text` | `'live'` or `'after_close'`, default `'live'` | Show results while voting, or only once voting has closed |
| `duration_seconds` | `int` | `null` or 5–3600 | Timer length; `null` = no timer |
| `closes_at` | `timestamptz` | nullable, **set automatically** | When a running timer ends (see section 7) |
| `is_open` | `boolean` | default `false` | Voting switched on by the host |
| `created_at` | `timestamptz` | default `now()` | |

Index: `polls_session_position_idx (session_id, position)`.

**A poll accepts votes only when all of these are true:** it is the session's `active_poll_id`, `is_open = true`, and `closes_at` is empty or still in the future (function `poll_open`).

### 3.5 `votes`

One row per answer.

| Column | Type | Rules / default | Meaning |
|---|---|---|---|
| `id` | `bigint` | primary key, generated identity | |
| `poll_id` | `uuid` | → `polls.id`, **delete cascade** | |
| `voter_id` | `text` | 8–64 characters | Anonymous ID stored in the participant's browser (no personal data) |
| `choices` | `int[]` | nullable | Multiple choice: indexes into `polls.options` (0 = first option) |
| `rating` | `int` | nullable | Rating: the number chosen |
| `answer` | `text` | nullable, 1–40 characters | Word cloud: the typed answer (extra spaces removed) |
| `created_at` | `timestamptz` | default `now()` | |

Rules:
- **Unique `(poll_id, voter_id)`** → one vote per device per poll.
- Exactly one of `choices` / `rating` / `answer` is filled, depending on the poll's `kind` (enforced by `cast_vote`).
- Index: `votes_poll_idx (poll_id)`.

---

## 4. Relationships and delete behaviour

| Deleting… | Also deletes automatically |
|---|---|
| a **partner** | its programs → their sessions → their polls → their votes |
| a **program** | its sessions → polls → votes |
| a **session** | its polls → votes |
| a **poll** | its votes; if it was on screen, `sessions.active_poll_id` becomes `null` |
| a **host user** (in Supabase Auth) | everything that user owns |

The app always shows a confirmation dialog first, stating how many programs, sessions, polls and responses will be removed.

Rules enforced by the database:
- A session's `active_poll_id` must be a poll **of that same session**.
- A session can only be assigned to a program **owned by the same host**.
- A program can only be created under a partner **owned by the same host**.
- A session's `code` and `owner_id` cannot be changed after creation.

---

## 5. Security (Row Level Security and permissions)

Row Level Security (RLS) is **on** for all five tables.

### Roles

| Role | Who | Table access |
|---|---|---|
| `anon` | Participants (not signed in) | **None.** All table privileges are revoked. They can only call `get_live_state`, `cast_vote` and `server_now` |
| `authenticated` | Signed-in host | Only rows they own (policies below) |

### Policies

| Table | Policy | Allows |
|---|---|---|
| `partners` | Hosts manage their own partners | All actions where `owner_id = auth.uid()` |
| `programs` | Hosts manage their own programs | All actions on own programs; parent partner must also be theirs |
| `sessions` | Hosts manage their own sessions | All actions where `owner_id = auth.uid()` |
| `polls` | Hosts manage polls in their own sessions | All actions on polls whose session they own |
| `votes` | Hosts read votes in their own sessions | `select` only |
| `votes` | Hosts clear votes in their own sessions | `delete` only ("Clear responses", word-cloud moderation) |

Hosts **cannot insert or edit votes** directly; votes only enter through `cast_vote`.

### Table grants to `authenticated`

- `partners`, `programs`, `sessions`, `polls`: select, insert, update, delete
- `votes`: select, delete

---

## 6. Database functions (RPC)

The app calls these with `supabase.rpc('<name>', {...})`.

### For participants (`anon` and `authenticated`)

| Function | Arguments | Returns | Purpose |
|---|---|---|---|
| `get_live_state` | `p_code text`, `p_voter text` (optional) | `jsonb` or `null` | Everything a phone needs: session title, the active poll (question, type, options, `is_open`, timer `closes_at`), whether this device has voted, results **only if allowed**, and `server_now` for countdown sync. Returns `null` for an unknown code |
| `cast_vote` | `p_poll uuid`, `p_voter text`, `p_choices int[]`, `p_rating int`, `p_answer text` | `text` | Records a vote. Returns `ok`, `already_voted`, `closed` (not active / closed / timer ran out) or `invalid` (wrong answer format) |
| `server_now` | — | `timestamptz` | Server clock, so countdowns match on every device |

**When participants see results** (`get_live_state`): `show_results = true` **and** (`results_mode = 'live'` **or** voting is no longer open).

### For hosts only (`authenticated`)

| Function | Arguments | Returns | Purpose |
|---|---|---|---|
| `host_poll_results` | `p_poll uuid` | `jsonb` | Live results for the presenter screen (checks ownership) |
| `session_stats` | — | rows: `session_id`, `poll_count`, `vote_count` | Numbers on the dashboard grid |
| `duplicate_poll` | `p_poll uuid` | `uuid` (new poll) | Copies a question directly below the original, closed, no votes |
| `duplicate_session` | `p_session uuid` | `uuid` (new session) | Copies a session with all questions: title + " (copy)", same program, new join code, no votes |
| `remove_answer` | `p_poll uuid`, `p_text text` | `int` (rows removed) | Word-cloud moderation: deletes all matching answers (case and spaces ignored) |
| `extend_poll` | `p_poll uuid`, `p_seconds int` | `timestamptz` | "+15 s" button: adds 1–600 seconds to a running timer |

### Internal helpers (not callable by the app)

| Function | Purpose |
|---|---|
| `poll_results(p_poll)` | Builds the results JSON. Choice: `{total, counts[]}`. Rating: `{total, counts[], average}`. Word cloud: `{total, words: [{text, count}]}` (top 80, most frequent first) |
| `poll_open(poll)` | `is_open` and timer not expired |
| `normalize_answer(text)` | Lower-case, trimmed, single spaces — used to group word-cloud answers |
| `sessions_before_write()` | Trigger function (section 7) |
| `polls_before_write()` | Trigger function (section 7) |

### Results JSON format

```json
{ "total": 46, "counts": [17, 11, 6, 4], "average": null }          // multiple choice
{ "total": 31, "counts": [0,0,0,1,0,2,3,7,12,6], "average": 8.4 }   // rating 1–10
{ "total": 78, "counts": [], "average": null,
  "words": [{ "text": "Team spirit", "count": 14 }, { "text": "Innovation", "count": 11 }] }  // word cloud
```

---

## 7. Triggers and automatic behaviour

| Trigger | Table | When | What it does |
|---|---|---|---|
| `sessions_before_write` | `sessions` | before insert / update | On insert: generates a unique random 6-digit `code`. On update: keeps `code` and `owner_id` unchanged. Always: checks `active_poll_id` belongs to the session and `program_id` belongs to the same host |
| `polls_before_write` | `polls` | before insert / update | **Timer:** when `is_open` changes to `true` and `duration_seconds` is set → `closes_at = now() + duration`. When `is_open` becomes `false` → `closes_at = null`. Reopening a timed poll restarts its countdown |

How a timed poll ends:
1. The database refuses votes once `closes_at` has passed (even if nobody closes the poll).
2. The presenter screen also sets `is_open = false` at zero and tells phones to refresh.
3. Phones fetch the new state and show results (if allowed).

---

## 8. Live updates (Realtime)

| Mechanism | Used for |
|---|---|
| **Postgres changes** on table `votes` (table added to the `supabase_realtime` publication) | The presenter screen updates the results as votes arrive |
| **Broadcast channel** `room-<code>` (no database table) | The presenter and session editor tell participants' phones to refresh (next poll, voting closed, results shown) |
| **Polling fallback** | Presenter refreshes results every 4 s; phones every 15 s and when the phone screen is reopened |

---

## 9. Rebuilding the database in a new Supabase project

1. **Create the project** — supabase.com → New project (any name, region *Europe / Central EU (Frankfurt)*). Leave *Enable Data API* ticked. Leave the GitHub option empty.
2. **Create the tables** — SQL Editor → New query → paste the whole of `supabase/schema.sql` → **Run** → expect *"Success. No rows returned."*
   - Use **only `schema.sql`** for a new project. The `update-01/02/03` files are already included in it.
   - Notices such as *"policy … does not exist, skipping"* are normal.
3. **Turn off public sign-ups** — Authentication → Sign In / Providers → *Allow new users to sign up* → off → Save.
4. **Create the host login** — Authentication → Users → Add user → Create new user → email + password, tick **Auto Confirm User**.
5. **Copy the keys** — **Connect** button → Framework → Next.js → `.env.local` tab:
   ```
   NEXT_PUBLIC_SUPABASE_URL=https://<new-project-id>.supabase.co
   NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_...
   ```
   Never use the *secret* / *service_role* key in the app.
6. **Update Vercel** — Project `session-polls` → Settings → Environment Variables → edit both values (type **Config**, environment **Production**) → Save → Deployments → **Redeploy** (untick build cache).
7. **Test** — sign in at `/login`, create a partner, program, session and poll, open the presenter view, vote from a phone.

### Quick check that the setup ran correctly

Run in the SQL Editor; it should list the 5 tables with RLS on:

```sql
select tablename, rowsecurity
from pg_tables
where schemaname = 'public'
order by tablename;
-- expected: partners, polls, programs, sessions, votes — all rowsecurity = true
```

---

## 10. Before deleting the current project

- **Deleting the Supabase project permanently deletes all sessions, polls and responses.** Export any results you need first: on the dashboard, use the **Export CSV** icon for each session.
- The live app (`session-polls.vercel.app`) **stops working** as soon as the project is deleted, until a new project is set up (section 9) and Vercel is updated.
- The code, this document and `schema.sql` stay safe in GitHub; only the data is lost.
- Alternative: on the Supabase free plan, **pausing** a project instead of deleting it frees its slot for another project while keeping the data restorable for a limited period. Check the current rules in the Supabase dashboard before relying on this.

---

## 11. Moving existing data to a new project (optional)

**Easiest: the restore file.** The backup taken on 1 Dec 2026 was converted into `session-polls-restore-data.sql` (kept outside GitHub with the CSV backup, because it contains participants' responses). In the new project: run `schema.sql`, create the host user, open the restore file, put that user's email on the line marked `>>>`, then paste the whole file into the SQL Editor and **Run**. It restores all partners, programs, sessions (with their original join codes), polls and responses, and ends with a count check.

**Manual alternative (CSV import).** The CSV export in the app is for reading results, not for re-importing. To move the raw data:

1. In the **old** project: Table Editor → each table → **Export → CSV**, for `partners`, `programs`, `sessions`, `polls`, `votes`.
2. In the **new** project: run `schema.sql` and create the host user (section 9). Note the new user's ID (Authentication → Users).
3. In each exported file, replace the old `owner_id` with the new user's ID (`partners`, `programs`, `sessions`).
4. In `sessions.csv`, clear the `active_poll_id` column (it points to `polls`, which are not imported yet).
5. Import in this order: **partners → programs → sessions → polls → votes** (Table Editor → Insert → Import data from CSV).

Note: on import the session trigger generates **new join codes**; old QR codes will not work.

---

## 12. File history

| File | Adds | When to use |
|---|---|---|
| `supabase/schema.sql` | Everything below, in one file | **New projects — the only file needed** |
| `supabase/update-01-partners-programs.sql` | Partners, programs, results timing, duplication | Upgrading a database created before Oct 2026 |
| `supabase/update-02-word-cloud.sql` | Word cloud polls, answer moderation | Upgrade only |
| `supabase/update-03-timer.sql` | Timed polls | Upgrade only |

Any future database change should be added both as a new `update-0X-….sql` file and appended to `schema.sql`, and this document updated.
