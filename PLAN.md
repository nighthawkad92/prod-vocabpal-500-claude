# VocabPal — Baseline Vocabulary Assessment Prototype

## Build Plan v2.0

---

## 1. Project Overview

**What:** A lightweight web-based vocabulary assessment tool for primary school students (Class 1-5) in Ahmedabad, India.

**Who:** ~500 students across multiple classes, supervised by teachers.

**How it works:**
- Student opens a URL on a tablet browser, enters first name, last name, class, then takes a 5-stage baseline test
- Each stage has **two parts**: Part A (multiple choice) and Part B (dictation/spelling via custom letter grid)
- Test stops on first wrong part (gentle transition, no negative feedback)
- Student sees stars collected (1 star per correct part, max 10)
- Teacher accesses `/teacher` dashboard to view all student results (0-10 score mapped to reading stage), controls test availability
- All data stored in Supabase (cloud-hosted)

**Key constraints:**
- Tablets with limited processing power: lightweight animations, optimized images
- No passwords for students: name + class is the identifier
- Primary school children (ages 6-11): playful, colorful UI with large touch targets
- Google TTS with Indian female voice: auto-reads for Stages 0-1; students read themselves for Stages 2-4

---

## 2. Confirmed Design Decisions

| Decision | Choice |
|---|---|
| Access method | Web browser on tablets (responsive web app) |
| Hosting/DB | Supabase Cloud (hosted) |
| Teacher access | Separate `/teacher` route, shared passcode, teacher enters full name |
| TTS behavior | Stages 0-1: auto-read questions + options. Stages 2-4: student reads passage silently, app speaks comprehension question only. Speaker icon on all stages for replay. |
| Wrong answer behavior | Stop on any wrong part (Part A or Part B). Gentle transition to results screen. No explicit "wrong" indication. |
| Stars | 10 stars max (1 per correct part). Student sees star count. Teacher sees 0-10 score + reading stage. |
| Spelling input | Custom letter grid: large, colorful letter buttons in a simple alphabetical grid (not QWERTY). Child-friendly for ages 6-8. |
| Visual style | Playful and colorful: bright colors, rounded shapes, star animations, child-friendly |
| Grade range | Primary (Class 1-5), ages ~6-11 |
| Student identity | First name + last name + class (no password). Same name in different classes = different students. |

---

## 3. Baseline Test Content (from PDF)

### Scoring Matrix

| Score | Reading Stage | Teacher Action |
|---|---|---|
| 0-2 | Stage 0 - Pre-reading | Phonics + Sound Work |
| 3-4 | Stage 1 - Word Level | Word Reading Practice |
| 5-6 | Stage 2 - Sentence Level | Sentence Fluency |
| 7-8 | Stage 3 - Paragraph Level | Paragraph + Vocabulary |
| 9-10 | Stage 4 - Inference Level | Inference + Expression |

### Question 1 — Sound Awareness (Stage 0 Entry)

**Part A — Multiple Choice (App Speaks):**
- Prompt: "Which word starts with the same sound as sun?"
- Options: A. sand | B. cat | C. pen
- Correct: **A. sand**
- TTS: App reads the question aloud and all options

**Part B — Dictation (App Speaks):**
- Prompt: "Write the word: cat" (app speaks the word)
- Input: Custom letter grid
- Correct: **cat**

### Question 2 — Word Level (Stage 1) (App Speaks)

**Part A — Multiple Choice:**
- Prompt: "Choose the correct word" (app speaks the word "ship")
- Options: A. ship | B. sheep | C. shop
- Correct: **A. ship**

**Part B — Dictation:**
- Prompt: "Write the word: dog" (app speaks the word)
- Correct: **dog**

### Question 3 — Sentence Level (Stage 2) (Student Reads)

**Part A — Reading Comprehension:**
- Passage: "Rita has a red bag."
- Question: "What color is the bag?" (app speaks the question)
- Options: A. Blue | B. Red | C. Green
- Correct: **B. Red**

**Part B — Spelling:**
- Prompt: "Write the word: green" (app speaks the word)
- Correct: **green**

### Question 4 — Short Paragraph (Stage 3) (Student Reads)

**Part A — Reading Comprehension:**
- Passage: "Tom has a small dog. The dog likes to play in the park."
- Question: "Where does the dog like to play?" (app speaks the question)
- Options: A. School | B. Park | C. House
- Correct: **B. Park**

**Part B — Spelling:**
- Prompt: "Write the word: happy" (app speaks the word)
- Correct: **happy**

### Question 5 — Paragraph + Inference (Stage 4) (Student Reads)

**Part A — Reading Comprehension:**
- Passage: "Meena studied hard for her test. She wanted to make her parents proud. On Monday, she smiled when she saw her marks."
- Question: "Why did Meena smile?" (app speaks the question)
- Options: A. She was tired | B. She did well in her test | C. She lost her book
- Correct: **B. She did well in her test**

**Part B — Spelling:**
- Prompt: "Write the word: proud" (app speaks the word)
- Correct: **proud**

### Test Flow Logic

```
Q1 Part A (MCQ) ---correct---> Q1 Part B (spell) ---correct---> 2 stars
   |                              |
   v wrong                        v wrong
   STOP (score: 0)                STOP (score: 1)

Q2 Part A ---correct---> Q2 Part B ---correct---> 4 stars
   |                        |
   v wrong                  v wrong
   STOP (score: 2)          STOP (score: 3)

Q3 Part A ---correct---> Q3 Part B ---correct---> 6 stars
   |                        |
   v wrong                  v wrong
   STOP (score: 4)          STOP (score: 5)

Q4 Part A ---correct---> Q4 Part B ---correct---> 8 stars
   |                        |
   v wrong                  v wrong
   STOP (score: 6)          STOP (score: 7)

Q5 Part A ---correct---> Q5 Part B ---correct---> 10 stars
   |                        |
   v wrong                  v wrong
   STOP (score: 8)          STOP (score: 9)
```

---

## 4. Tech Stack

| Layer | Technology | Rationale |
|---|---|---|
| **Frontend** | Next.js 14 (App Router) + React 18 | SSR for fast initial load on low-end tablets; file-based routing |
| **Styling** | Tailwind CSS + Framer Motion (lite) | Small bundle; Framer Motion for micro-animations |
| **Database** | Supabase Cloud (PostgreSQL) | Managed Postgres with REST API. Free tier handles 500 users. |
| **Auth** | Custom (students: no password; teachers: shared passcode) | Simple. Students = name+class. Teachers = passcode. |
| **TTS** | Google Cloud TTS (`en-IN-Wavenet-A`) | Indian English female voice. Audio pre-generated as MP3s. |
| **Hosting** | Vercel (free tier) | Next.js deployment, global CDN, fast from India |
| **Testing** | Vitest (unit) + Playwright (E2E) | Fast unit tests + real browser testing |
| **CLI/Dev** | Supabase CLI, Git CLI, Claude (multi-agent) | Local dev, migrations, version control |

### Why This Stack (For a Non-Developer)

- **Next.js + Vercel**: A website framework that is fast on slow internet. Vercel hosts it for free.
- **Supabase**: A ready-made database with an admin panel. You can see data in a spreadsheet-like view.
- **Tailwind CSS**: Keeps the app lightweight — important for tablets.
- **Google TTS**: Natural Indian English voices. We pre-record all audio so the app works fast.

---

## 5. Architecture

```
+-------------------------------------------------------------+
|                        VERCEL (CDN)                          |
|  +-------------------+       +---------------------------+   |
|  |  /student          |       |  /teacher                |   |
|  |  - Login screen    |       |  - Passcode login        |   |
|  |  - Test flow       |       |  - Dashboard (results)   |   |
|  |    (5 stages x     |       |  - Test control panel    |   |
|  |     2 parts each)  |       |  - Student detail view   |   |
|  |  - Star results    |       |                          |   |
|  +--------+-----------+       +----------+---------------+   |
|           |                              |                    |
|           +--------------+---------------+                    |
|                          |                                    |
|                  Next.js API Routes                           |
+----------------------------+----------------------------------+
                             |  HTTPS
                             v
+----------------------------------------------------------------+
|                     SUPABASE CLOUD                              |
|  +--------------+  +---------------+  +------------------------+|
|  | PostgreSQL   |  | Storage       |  | Row Level Security     ||
|  | (all data)   |  | (TTS MP3s)    |  | (teacher-only reads)   ||
|  +--------------+  +---------------+  +------------------------+|
+----------------------------------------------------------------+
```

---

## 6. Database Schema

### `students`
| Column | Type | Notes |
|---|---|---|
| `id` | uuid (PK) | Auto-generated |
| `first_name` | text | Required |
| `last_name` | text | Required |
| `class` | text | e.g., "3A", "5B" |
| `created_at` | timestamptz | Auto |

**Unique constraint:** `(lower(first_name), lower(last_name), class)` — case-insensitive. Same name + different class = different students.

### `tests`
| Column | Type | Notes |
|---|---|---|
| `id` | uuid (PK) | Auto-generated |
| `name` | text | e.g., "Baseline Vocabulary Test" |
| `is_active` | boolean | Teacher toggles on/off |
| `open_for` | text | 'all' or 'selected' |
| `allowed_classes` | text[] | Array of class names |
| `created_at` | timestamptz | Auto |

### `questions`
| Column | Type | Notes |
|---|---|---|
| `id` | text (PK) | e.g., "q1_part_a", "q1_part_b" |
| `stage` | int | 0-4 |
| `part` | text | 'a' or 'b' |
| `question_type` | text | 'mcq' or 'spelling' |
| `prompt_text` | text | The question/instruction |
| `passage_text` | text | Reading passage (null for Stages 0-1) |
| `options` | jsonb | Array of {key, label} for MCQ; null for spelling |
| `correct_answer` | text | Correct option key or spelling |
| `tts_mode` | text | 'auto' or 'question_only' |
| `tts_prompt_url` | text | MP3 URL for prompt |
| `tts_options_urls` | jsonb | Map of option key to MP3 URL |
| `tts_word_url` | text | MP3 URL for dictation word |
| `sort_order` | int | 1-10 |

### `test_sessions`
| Column | Type | Notes |
|---|---|---|
| `id` | uuid (PK) | Auto-generated |
| `student_id` | uuid (FK) | Links to students |
| `test_id` | uuid (FK) | Links to tests |
| `started_at` | timestamptz | When started |
| `ended_at` | timestamptz | When ended |
| `total_score` | int | 0-10 |
| `total_stars` | int | 0-10 (same as score) |
| `stopped_at_question` | text | e.g., "q3_part_b" |
| `reading_stage` | int | 0-4 (from scoring matrix) |
| `reading_stage_label` | text | e.g., "Stage 2 - Sentence Level" |
| `status` | text | 'in_progress', 'completed', 'stopped_on_wrong' |

### `answers`
| Column | Type | Notes |
|---|---|---|
| `id` | uuid (PK) | Auto-generated |
| `session_id` | uuid (FK) | Links to test_sessions |
| `question_id` | text (FK) | e.g., "q1_part_a" |
| `stage` | int | 0-4 |
| `part` | text | 'a' or 'b' |
| `selected_answer` | text | What student chose/typed |
| `is_correct` | boolean | Correctness |
| `time_spent_ms` | int | Milliseconds on this part |
| `answered_at` | timestamptz | Timestamp |

### `teachers`
| Column | Type | Notes |
|---|---|---|
| `id` | uuid (PK) | Auto-generated |
| `full_name` | text | Teacher name |
| `last_login` | timestamptz | Last login |

---

## 7. User Flows

### 7A. Student Flow

1. Open URL on tablet browser
2. **Login Screen**: Enter first name, last name, select class from button grid
3. System checks if active test exists for this class
4. **Welcome Screen**: "Hi [name]! Ready to start?" with big button
5. **Test Flow** (5 stages, 2 parts each):
   - Part A (MCQ): See question + 3 large colorful option buttons. Tap to answer.
   - Part B (Spelling): See prompt + custom letter grid. Tap letters, then submit.
   - Correct answer: star animation, move to next part
   - Wrong answer: gentle fade to results screen
6. **Results Screen**: Animated star count, encouraging message ("Great job!"), no negative indicators

**TTS behavior by stage:**
- Stages 0-1: App auto-reads question, options, and dictation prompts
- Stages 2-4: App speaks comprehension question only. Student reads passage silently.
- All stages: Speaker icon available for replay on all prompts

### 7B. Teacher Flow

1. Open `/teacher` URL
2. Enter full name + passcode
3. **Dashboard** with three sections:
   - **Results Overview**: Sortable/filterable table (Student | Class | Score | Stars | Reading Stage | Time | Status)
   - **Test Control**: Toggle active/inactive, set open for all or selected classes
   - **Student Detail**: Click any row for per-part breakdown (answer, correct/wrong, time spent)

---

## 8. Google TTS Strategy

### Pre-generated Audio (no live API calls)

~18 MP3 files generated once during build:
- Q1-Q5 prompts (questions and spelling instructions)
- Q1-Q2 option words (sand, cat, pen, ship, sheep, shop)
- Q3-Q5 comprehension questions
- UI sounds ("Well done!", "Great job!")

**Voice config:** `en-IN-Wavenet-A`, MP3 format, speaking rate 0.85, pitch +1.0

**Storage:** `public/audio/` served via Vercel CDN. Browser caches after first play.

---

## 9. Custom Letter Grid

For Part B spelling input — large colorful buttons in alphabetical order:

- 5 columns x 6 rows (a-z)
- Each button: ~56px square, rounded, bright color with shadow
- Backspace: wider, orange/yellow
- Submit: widest, green, prominent
- Typed letters shown large above grid
- Bounce animation on tap
- Comparison: case-insensitive, whitespace-trimmed

---

## 10. Multi-Agent Build Strategy

### Agent Roles

| Agent | Responsibility |
|---|---|
| **Backend Agent** | DB schema, API routes, Supabase config, RLS, seed data |
| **UI Agent** | React components, Tailwind styling, animations, letter grid, TTS playback |
| **QA Agent** | Unit tests (Vitest), E2E tests (Playwright), data validation |
| **PM Agent** | Progress tracking, dependency coordination, status reports |

### Build Phases

**Phase 1: Foundation (~15%)** — Backend Agent
- Init Next.js + TypeScript + Tailwind
- Init Supabase CLI + local dev
- Create all DB tables via migrations
- Create RLS policies
- Seed 10 question parts + default test

**Phase 2: API Layer (~20%)** — Backend Agent
- POST /api/student/login (lookup or create)
- GET /api/test/active (active test for class)
- POST /api/test/session (create session)
- POST /api/test/answer (submit + validate + stop-on-wrong)
- GET /api/test/session/[id] (session status)
- POST /api/teacher/auth (verify passcode)
- GET /api/teacher/results (all sessions, filterable)
- GET /api/teacher/results/[id] (student detail)
- PUT /api/teacher/control (toggle test, set classes)

**Phase 3: Student UI (~25%)** — UI Agent
- Login page, welcome screen
- Test flow state machine (stage + part progression)
- MCQ card, spelling card, letter grid
- Star animation, stage transitions
- TTS auto-play + speaker icons
- Timer hook (invisible to student)
- Results screen, "no test" screen

**Phase 4: Teacher UI (~20%)** — UI Agent
- Login page (name + passcode)
- Results table (sort, filter by class)
- Reading stage badge component
- Test control panel
- Student detail view
- CSV export, summary stats

**Phase 5: TTS Audio (~5%)** — Backend + UI
- Generate ~18 MP3s via Google Cloud TTS
- Store in public/audio/
- Wire up playback in test screens

**Phase 6: QA (~10%)** — QA Agent
- Unit tests: scoring, login, answers, spelling
- Integration tests: full flow, stop-on-wrong, teacher data
- E2E tests: student complete, wrong answer, spelling, teacher views
- Data integrity + performance checks

**Phase 7: Deploy (~5%)** — UI + PM
- Performance optimization, tablet viewport testing
- Deploy to Vercel, connect Supabase Cloud
- Smoke test production

**Dependencies:** Phase 1 → 2 → (3, 4, 5 in parallel) → 6 → 7

---

## 11. QA Test Cases

### Data Storage (1-5)
1. Student enters details → new record in students table
2. Student submits answer → record in answers with time_spent_ms
3. All 10 parts correct → total_score=10, status=completed
4. Q3 Part B wrong → total_score=5, stopped_at=q3_part_b
5. Same student retakes → new session, old preserved

### Student Identity (6-9)
6. "Priya Sharma" Class 3A → stored with class 3A
7. "Priya Sharma" Class 5B → separate record
8. Same student logs in again → returns existing, no duplicate
9. "priya sharma" Class 3A → matches existing (case-insensitive)

### Teacher Dashboard (10-16)
10. Correct passcode → access granted
11. Wrong passcode → access denied
12. View results → all sessions visible
13. Filter by Class 3A → only 3A shown
14. Score 6 → "Stage 2 - Sentence Level"
15. Toggle inactive → students see "no test"
16. Open for 3A only → 5B blocked

### Scoring Logic (17-22)
17. All correct → score 10, 10 stars, stage 4
18. Q1 Part A wrong → score 0, stage 0
19. Q2 Part A wrong → score 2, stage 0
20. Q4 Part B wrong → score 7, stage 3
21. Score-to-stage mapping validated for all values
22. Time tracked independently per part

### Spelling (23-26)
23. "cat" → correct
24. "Cat" → correct (case-insensitive)
25. "kat" → wrong, test stops
26. "cat " → correct (trimmed)

### TTS (27-30)
27. Q1 Part A loads → audio auto-plays
28. Speaker icon tap → audio replays
29. Q3 Part A → passage shown as text, question audio plays
30. Stages 2-4 options → no TTS

---

## 12. Security

| Concern | Mitigation |
|---|---|
| Student data privacy | Minimal PII: name + class only |
| Teacher access | Passcode verified server-side, httpOnly session cookie |
| Database access | RLS: students insert own answers only. Server reads all. |
| API abuse | Rate limiting. Max 10 submissions per session. |
| Passcode storage | Environment variable, never in client code |
| XSS | React escaping, CSP headers |

---

## 13. Performance Targets

| Metric | Target |
|---|---|
| First page load | < 3s on 3G |
| Time to interactive | < 4s |
| JS bundle | < 150KB gzipped |
| Images | WebP, max 100KB each |
| TTS audio | MP3, 30-80KB each |
| Animations | 30fps minimum |
| Touch response | < 100ms |
| DB queries | < 200ms |

---

## 14. Folder Structure

```
prod-vocabpal-500-claude/
├── PLAN.md
├── .env.local / .env.example
├── next.config.js / tailwind.config.ts / package.json / tsconfig.json
│
├── supabase/
│   ├── config.toml
│   ├── migrations/ (001_tables, 002_rls, 003_seed_questions)
│   └── seed.sql
│
├── public/
│   ├── audio/ (~18 TTS MP3 files)
│   └── images/
│
├── src/
│   ├── app/
│   │   ├── layout.tsx, page.tsx
│   │   ├── student/ (login, test flow, results)
│   │   ├── teacher/ (login, dashboard, control, student detail)
│   │   └── api/ (student/login, test/active, test/session, test/answer, teacher/auth, teacher/results, teacher/control)
│   │
│   ├── components/
│   │   ├── student/ (LoginForm, MCQCard, SpellingCard, LetterGrid, StarAnimation, TTSButton, etc.)
│   │   ├── teacher/ (ResultsTable, TestControl, StudentDetail, ReadingStageBadge, etc.)
│   │   └── shared/ (LoadingSpinner, PageTransition)
│   │
│   ├── lib/ (supabase client/server, tts, scoring, questions, constants)
│   └── hooks/ (useTestSession, useTTS, useTimer)
│
├── tests/
│   ├── unit/ (scoring, login, answers, spelling)
│   ├── integration/ (student-flow, teacher-dashboard, test-control)
│   ├── e2e/ (student-complete, wrong-answer, spelling, teacher-results, teacher-control)
│   └── REPORT.md
│
└── scripts/ (generate-tts.ts, seed-test-data.ts)
```

---

## 15. Governing Rules

### Students:
1. Name + class = identity (no passwords)
2. One active session at a time
3. Test stops on first wrong part (gentle transition)
4. Only see stars (positive reinforcement)
5. Cannot go back or see correct answers
6. Spelling: case-insensitive, trimmed

### Teachers:
1. Shared passcode access, enter full name
2. See all student data, filter by class
3. Control test availability per class
4. See 0-10 score mapped to reading stage + recommendation

### System:
1. Times in UTC, displayed in IST
2. One active session per student
3. Browser close mid-test = 'in_progress' status
4. Supabase Cloud handles backups
5. All API endpoints validate input

---

## 16. What You Need to Provide Before Building

| # | Item |
|---|---|
| 1 | **Supabase project** — URL + anon key + service role key |
| 2 | **Google Cloud TTS API key** — for voice audio generation |
| 3 | **Vercel account** — for deployment |
| 4 | **Class list** — e.g., 1A, 1B, 2A, 2B, ... 5A, 5B |
| 5 | **Color palette** — optional, or I create a child-friendly one |

---

## 17. Risk Mitigation

| Risk | Mitigation |
|---|---|
| Tablets can't handle animations | CSS transforms only (GPU). Test on low-end early. |
| 500 concurrent users | Supabase free tier handles it. Connection pooling. |
| Mistyping on letter grid | Large 56px+ buttons, visual feedback, backspace, confirm. |
| TTS won't play on some tablets | Pre-generated MP3 + HTML5 audio. Fallback: text shown. |
| Name collision | Unique constraint on (name, class). Welcome back message. |

---

*Plan v2.0 — 2026-02-24*
*Incorporates Baseline Survey PDF + all confirmed design decisions*
*Status: READY FOR REVIEW*
