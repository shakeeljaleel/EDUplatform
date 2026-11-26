# HELIX (EDUPLATFORM) — Complete Project Handover Guide

> **Handover Date:** 2026-11-27  
> **Repository:** `https://github.com/shakeeljaleel/EDUplatform.git`  
> **Branches:** `develop` (preview/staging), `main` (production)  
> **Project Name in `package.json`:** `eduplatform` (branded in UI as **HELIX | Bio-Digital Learning**)

This document gives an incoming developer or AI coding agent everything needed to understand, run, debug, deploy, and continue building **HELIX (EDUPLATFORM)** without needing prior chat history.

---

## 1. What the App Is For & User Roles

**HELIX** is a full-stack academic management, e-learning, and assessment platform built for multi-branch tuition/coaching institutes (heavily demonstrated with Cambridge A Level Biology, though designed for arbitrary batches, branches, and subjects).

### User Roles & Capabilities

| Role (`User.role`) | Portal Base Path | Capabilities |
| :--- | :--- | :--- |
| **`SUPER_ADMIN`** | `/dashboard/super-admin` and `/dashboard/admin` | Full institute governance: overview KPIs & audit logs; approve/reject/edit users (including teacher applications, payment status, account suspension, and batch assignment); manage physical/online **Branches**; manage **Batches** (intakes) and link them to branches; assign **Subjects** and **Teachers** per branch; bulk import students (CSV/PDF); approve/reject **Student Enrolment** requests (Step 1 of 2-step approval, with bulk approve); process teacher **Student Change Requests** (remove/switch batch); monitor **Security Alerts**, login audit logs, active sessions (revoke/disable), and recording watch progress resets. |
| **`TEACHER`** | `/dashboard/teacher` | Must be approved by Super Admin (`approvalStatus === 'APPROVED'`) to log in. Manages assigned subject-branch classes: confirm admin-approved student enrolments (Step 2); view/manage **My Students** and submit batch-change/removal requests; assign **Teacher Assistants** with granular permissions; schedule **Class Sessions** (one-off/recurring, physical/online/hybrid) and attach pre-watch resources; upload/manage **Syllabus Objectives** (manual or AI-parsed from PDF) and track syllabus coverage; generate **AI Lesson Plans**; build, edit, publish, and grade **Quizzes** (MCQ auto-grade, Gemini AI short-answer/essay grading, manual teacher override); run **AI Paper Grading** on uploaded PDFs; host live **Speed Buzzer** trivia rooms; mark **Attendance** (manual or AI PDF roll-call parsing); manage **Exam Sessions & Mark Analytics**; upload **Recordings** (external video URLs with DRM protection); moderate **Discussion Forums**; send **Announcements** and **Direct Messages**. |
| **`ASSISTANT`** | `/dashboard/assistant` | Assigned by a teacher to a specific `SubjectBranchTeacher` slot with a JSON list of granted permissions (`Mark attendance`, `Grade assignments`, `Post resources`, `Manage forum`, `View student performance`, `Send announcements`, `Create quizzes`, `View student contact details`). **Important:** Only the landing overview page exists today — all linked sub-pages currently 404 (see Section 12). |
| **`STUDENT`** | `/dashboard/student` | Self-registers or is imported by admin; requests enrolment in batches/subjects (2-step approval: Admin -> Teacher). Accesses enrolled subject hubs: view class calendar & pre-watch resources; track **Syllabus Roadmap**; take timed **Quizzes & Exams** with countdown timer and view detailed results/answers review; join live **Speed Buzzer** games by join code; submit past papers for **AI Marking & Feedback** (gated by `paymentStatus === 'Paid'`); generate **AI Adaptive Study Paths** and **AI Flashcards**; stream DRM-protected **Class Recordings** (gated by `Paid` status + terms acceptance + forward-only monotonic playback + focus logging); participate in **Discussion Forums** (profanity-filtered); view **HELIX Score, Stars, Medals & Leaderboard**; exchange **Direct Messages** with teachers. |
| **`PARENT`** | `/dashboard/parent` | Links to one or more children (`StudentProfile.parentId`) at registration or via admin. Switches between linked children to view attendance, quiz/exam performance, HELIX score/medals, class calendars, and subject lesson plans. |

---

## 2. Tech Stack & Versions

| Layer | Technology | Version (`package.json`) | Notes |
| :--- | :--- | :--- | :--- |
| **Framework** | Next.js (App Router) | `16.2.4` | Uses Next.js 16 `src/proxy.ts` convention (replaces legacy `middleware.ts`). |
| **UI Library** | React / React DOM | `19.2.4` | Server Components + Client Components. |
| **Language** | TypeScript | `^5` | Strict mode enabled (`npm run type-check`). |
| **Runtime** | Node.js | `>=22.0.0` | Pinned to `22` in `.nvmrc` and `package.json#engines`. |
| **Styling** | Tailwind CSS + Custom CSS | `^4` (`@tailwindcss/postcss`) | Primary design system lives in `src/app/globals.css` + inline comic-book styles. |
| **Icons** | `lucide-react` | `^1.41.0` | Wrapped via `src/components/Icons.tsx` plus custom SVGs in `HandDrawnIcons.tsx` & `DnaHelixLogo.tsx`. |
| **Database** | PostgreSQL | Hosted on Neon / Vercel Postgres | Previously SQLite in early dev (leftover `dev.db` files are gitignored). |
| **ORM** | Prisma (`prisma` & `@prisma/client`) | `^6.19.3` | Schema at `prisma/schema.prisma`. |
| **Authentication** | Custom JWT (`jose`) + `bcryptjs` | `jose ^6.2.2`, `bcryptjs ^3.0.3` | HttpOnly `session` cookie (HS256, 30 days) + DB `ActiveSession` single-login enforcement. |
| **AI APIs** | Google Gemini (`@google/generative-ai`) | `^0.24.1` | Used for quiz grading, PDF paper grading, lesson plans, adaptive paths, flashcards, syllabus PDF extraction, attendance/exam PDF parsing. Currently targets `gemini-1.5-flash`. |
| **Document Parsing** | `pdf-parse`, `csv-parse`, `multer` | `pdf-parse ^2.4.5`, `csv-parse ^6.2.1`, `multer ^2.1.1` | `pdf-parse` v2 (`new pdf.PDFParse({ data: buffer })`). Requires `DOMMatrix` polyfill on serverless Node. |
| **Email** | `nodemailer` | `^10.0.0` | Optional SMTP; safely logs to console in dev or when `SMTP_HOST` is missing. |
| **Markdown** | `react-markdown` | `^10.1.0` | Renders AI lesson plans / feedback. |
| **Testing & Linting** | Playwright, ESLint | `@playwright/test ^1.63.0`, `eslint ^9` | E2E smoke suite in `tests/auth.spec.ts` + custom `scripts/ui-check.js`. |
| **Hosting** | Vercel (Hobby Plan) | `vercel.json` (`framework: "nextjs"`) | Auto-deploys `develop` (Preview) and `main` (Production). |

---

## 3. Folder Structure

```text
EDUPLATFORM/
├── AGENTS.md                       # Next.js 16 note + Strict Vercel Hobby Plan Deployment Rule
├── CLAUDE.md                       # Points to @AGENTS.md
├── COMPONENT-STANDARDS.md          # Mandatory UI/UX comic-book design & IA rules
├── HANDOVER.md                     # This handover document
├── .antigravity-rules.md           # Pre-commit gates & UI/IA rules
├── .agents/rules/deployment.md     # Duplicate of Strict Vercel Hobby Plan Deployment Rule
├── .nvmrc                          # Pins Node.js 22
├── .env.example                    # Complete template of all env variable names (safe to commit)
├── next.config.ts                  # Auto-aliases Postgres env vars, image config, student-import redirect
├── vercel.json                     # Vercel Next.js framework config
├── playwright.config.ts            # Playwright E2E test configuration
├── deploy-setup.md                 # LEGACY Linode + CentminMod + PM2 guide (superseded by Vercel)
├── prisma/
│   ├── schema.prisma               # Full PostgreSQL Prisma schema (48 models)
│   └── enroll_students.ts          # Legacy one-off student enrollment script (hardcoded UUIDs)
├── public/
│   ├── logo.png / logo.jpg         # Brand assets
│   └── uploads/                    # Sample static PDFs referenced by seed data
├── scripts/
│   ├── ui-check.js                 # Automated UI gate (runs first in `npm run build`)
│   ├── prepare-env.js              # Build pre-hook that writes DB env vars to `.env` for Prisma CLI
│   ├── seed.ts                     # Minimal Super Admin seed (`admin@eduplatform.com`)
│   ├── seed-test-data.ts           # Full multi-portal seed (`@helix.test` accounts + full Biology data)
│   ├── recall-all-logins.ts        # Purges all `ActiveSession` rows to force re-login everywhere
│   └── clean_duplicate_sessions.js # Deduplicates `ClassSession` rows
├── src/
│   ├── proxy.ts                    # Next.js 16 request proxy: JWT auth & role-based route protection
│   ├── app/
│   │   ├── globals.css             # Core HELIX theme, CSS variables, comic borders/shadows, animations
│   │   ├── layout.tsx              # Root layout (Inter font, DNABackground, NavigationProgressBar)
│   │   ├── page.tsx                # Root redirect page
│   │   ├── login/page.tsx          # Comic-styled login page (OTP currently bypassed)
│   │   ├── register/page.tsx       # Self-registration for Student, Teacher (pending), Parent
│   │   ├── dashboard/
│   │   │   ├── layout.tsx          # Authenticated dashboard shell layout
│   │   │   ├── super-admin/        # Super Admin portal pages
│   │   │   ├── admin/              # Additional admin pages (enrollments, student-requests, users)
│   │   │   ├── teacher/            # Teacher portal & subject/batch sub-pages
│   │   │   ├── student/            # Student portal, quizzes, buzzer, subjects, forum, messages
│   │   │   ├── parent/             # Parent portal & per-child views
│   │   │   └── assistant/          # Assistant overview page only (sub-pages not built yet)
│   │   └── api/                    # 89 REST API route handlers grouped by domain
│   ├── components/                 # 22 reusable UI components (Sidebar, DashboardShell, SecureVideoPlayer,
│   │                               #   StudentLeaderboard, NotificationBell, StatusBadge, etc.)
│   ├── lib/                        # Core server/client utilities:
│   │   ├── prisma.ts               # Singleton PrismaClient with pooled URL priority & `.enrollment` alias
│   │   ├── auth.ts                 # `encrypt`, `decrypt`, `getSession`, `createSession`, `deleteSession`
│   │   ├── env.ts                  # Env validation & multiline private key sanitization
│   │   ├── gamification.ts         # Quiz scoring, HELIX points, stars, batch medals & leaderboard sync
│   │   ├── hmac.ts                 # HMAC-SHA256 signed recording stream tokens
│   │   ├── buzzer-socket.ts        # Client BuzzerConnection (WS attempt + 1s HTTP polling fallback)
│   │   ├── email.ts                # Nodemailer OTP, security alert, and warning emails
│   │   ├── firebase-admin.ts       # Firebase Admin credential parser (optional, not actively used)
│   │   ├── notifications.ts        # Notification fan-out helpers (`notifySubjectMembers`, etc.)
│   │   ├── audit.ts                # AuditLog writer helper
│   │   ├── profanity.ts            # Content moderation profanity filter for forums
│   │   ├── studentImportParser.ts  # CSV/PDF student list parser for bulk import
│   │   ├── subjectColors.ts        # Curated subject colour palette helper
│   │   ├── date.ts                 # Date/timezone formatting helpers
│   │   └── cache.ts                # Lightweight caching helpers
│   └── scripts/
│       └── seed-biology.js         # Legacy hardcoded Biology syllabus/session seed
└── tests/
    └── auth.spec.ts                # Playwright regression tests for login & greeting UI rules
```

---

## 4. Database Schema Summary (`prisma/schema.prisma`)

Provider: **PostgreSQL** (`url = env("POSTGRES_URL")`). All primary keys are `String @id @default(uuid())`.

### Core Identity & Organization
1. **`User`** — `name`, `email` (unique), `passwordHash`, `role` (`SUPER_ADMIN` | `TEACHER` | `ASSISTANT` | `STUDENT` | `PARENT`), `approvalStatus` (`APPROVED`/`PENDING`/`REJECTED`), `subjectArea`, `bio`, `qualifications`, `recordingAccessRevoked`, `accountDisabled`. Central hub linked to profiles, enrolments, teachings, quiz attempts, recordings, messages, notifications, and audit/security logs.
2. **`StudentProfile`** — 1:1 with `User` (`userId` unique). Stores `address`, `phone`, `parentId` (FK -> `ParentProfile`), `paymentStatus` (`Pending`/`Paid`), gamification aggregates (`stars`, `totalStars`, `medals`, `goldMedals`, `silverMedals`, `bronzeMedals`, `helixScore`, `quizCount`, `perfectScores`), `scholarshipFlag` / `scholarshipFlagged`.
3. **`ParentProfile`** — 1:1 with `User` (`userId` unique). Has `phone` and 1:N `children` (`StudentProfile[]`).
4. **`Branch`** — Physical or Online campus (`name`, `address`, `type`, `colour`). Linked to `BatchBranch`, `SubjectBranchTeacher`, `StudentEnrollment`.
5. **`Batch`** — Academic intake/cohort (`name`, `academicLevel`, `description`, `status`: `active`/`archived`). Has `BatchBranch[]`, `Subject[]`, `StudentEnrollment[]`, `ForumPost[]`.
6. **`BatchBranch`** — M:N junction between `Batch` and `Branch` (`@@unique([batchId, branchId])`, `status`).
7. **`Subject`** — Belongs to `Batch` (`batchId`, `name`, `colour`, `description`). Parent to `SubjectBranchTeacher`, `StudentEnrollment`, `Announcement`, `StudyMaterial`, `ClassSession`, `RecurringSchedule`, `Quiz`, `Recording`, `BuzzerSession`, `PaperGrading`, `LessonPlan`, `SyllabusObjective`, `ExamRecord`, `ExamSession`.
8. **`SubjectBranchTeacher`** — Assigns a `teacherId` (`User`) to a `(subjectId, branchId)` (`@@unique([subjectId, branchId, teacherId])`).
9. **`SubjectBranchTeacherAssistant`** — Assigns an `assistantId` (`User`) to a `SubjectBranchTeacher` with `permissions` (JSON array string) and `assignedByTeacherId` (`@@unique([subjectBranchTeacherId, assistantId])`).
10. **`StudentEnrollment`** — Links `studentId`, `subjectId`, `branchId`, `batchId` with 2-step approval workflow: `status` (`pending` -> `admin_approved` -> `active` | `rejected`), `requestedAt`, `adminApprovedAt`, `teacherConfirmedAt`, `rejectionReason`, `confirmedByTeacherId`.
11. **`StudentChangeRequest`** — Teacher-initiated request to `REMOVE` or `SWITCH` a student's `batchId` -> `newBatchId` (`status`: `PENDING`/`APPROVED`/`REJECTED`).

### Classes, Curriculum & Resources
12. **`ClassSession`** — Scheduled class for a `Subject` (`title`, `description`, `scheduledDate`, `durationMins`, `status`: `SCHEDULED`/`TAUGHT`/`CANCELLED`, `cancelReason`, `taughtAt`, `lessonPlanId`, `classType`: `PHYSICAL`/`ONLINE`/`HYBRID`, `meetingLink`, `recordingAvailable`, `isRecurring`, `recurrenceRule`, `syllabusCodes`, `resourcesList`). Links to `AttendanceRecord[]`, `ClassResource[]`, `SyllabusObjective[]` (implicit M:N), `Notification[]`, `Quiz[]`.
13. **`RecurringSchedule`** — Weekly template (`subjectId`, `dayOfWeek` 0–6, `startTime` `"HH:mm"`, `duration`).
14. **`AttendanceRecord`** — Per-session student attendance (`classSessionId`, `userId`, `status`: `PRESENT`/`ABSENT`/`LATE`, `@@unique([classSessionId, userId])`).
15. **`SyllabusObjective`** — Curriculum objective (`code` unique, `description`, `curriculum`, `subjectId`). Linked to `LessonPlan[]` and `ClassSession[]`.
16. **`LessonPlan`** — Teacher/AI-generated lesson plan (`subjectId`, `teacherId`, `syllabusObjectiveId?`, `title`, `objectives`, `content`, `keywords`, `quizDraft`, `isPublished`).
17. **`ClassResource`** — Pre-watch or class resource attached to `ClassSession` (`title`, `url`, `type`, `isPreWatch`).
18. **`StudyMaterial`** — Subject-level study material (`subjectId`, `authorId`, `title`, `url`, `type`).
19. **`Announcement`** — Subject broadcast (`subjectId`, `authorId`, `title`, `content`, `pinned`).

### Quizzes, AI Grading & Exams
20. **`Quiz`** — Assessment linked to `batchId`, `subjectId`, `branchId`, `teacherId`, `linkedSessionId?`. Fields: `title`, `description`, `chapter`, `topic`, `subtopic`, `status` (`DRAFT`/`PUBLISHED`/`CLOSED`), `dueDate`, `scheduledDate`, `timeLimitMins` / `timeLimitMinutes`, `allowOneAttempt`, `showAnswersAfterSubmission`, `instructions`, `markingMode` (`AUTO_AI` | `MANUAL_ONLY`).
21. **`Question`** — Belongs to `Quiz`. `type` (`MCQ`/`SHORT_ANSWER`/`ESSAY`), `text`, `options` (JSON), `correctOption` (index), `markScheme`, `markingCriteria`, `maxMarks`, `wordLimit`, `orderIndex`, `points`.
22. **`QuizAttempt`** — 1 per `(quizId, userId)` (`@@unique([quizId, userId])`). Tracks `startedAt`, `submittedAt`, `score`, `maxPossibleScore`, `status` (`SUBMITTED`/`GRADED`), `markingStatus` (`auto_graded`, `ai_grading`, `ai_graded`, `pending_review`, `teacher_grading`, `fully_graded`), `helixPointsAwarded`, `bonusPoints`, `starsAwarded`, `medalAwarded` (`gold`/`silver`/`bronze`/`none`), `percentageScore`, `rankInBatch`.
23. **`Answer`** — 1 per `(attemptId, questionId)` (`@@unique([attemptId, questionId])`). Stores `selectedOption`/`selectedOptionId`, `answerText`/`shortAnswerText`, `isCorrect`, `marksAwarded`, `pointsAwarded`, `aiFeedback`, `keyPointsCovered` (JSON), `keyPointsMissed` (JSON), `gradingMethod` (`auto`/`ai`/`teacher`), `overrideByTeacher`, `teacherFeedback`.
24. **`AIGradingLog`** — Audit log of prompts sent to Gemini and responses received (`questionId`, `studentId`, `promptSent`, `responseReceived`, `marksAwarded`).
25. **`PaperGrading`** — Standalone PDF past-paper AI grading record (`subjectId`, `studentId`, `submittedById`, `title`, `markingSchemeText`, `answerScriptText`, `markingSchemeFile`, `answerScriptFile`, `status`, `totalMarks`, `maxMarks`, `feedback`, `aiSummary`, `addedToGraph`).
26. **`ExamRecord`** — Recorded exam marks per student & subject (`subjectId`, `userId`, `title`, `marks`, `maxMarks`, `grade`, `date`).
27. **`ExamSession`** — Qualitative exam review notes per `(subjectId, title)` (`@@unique([subjectId, title])`): `highlights`, `lows`, `suggestions`.

### Live Buzzer Game
28. **`BuzzerSession`** — Live trivia session (`subjectId`, `hostId`, `title`, `status`: `SETUP`/`ACTIVE`/`ENDED`, `joinCode` unique).
29. **`BuzzerTeam`** — Team in a `BuzzerSession` (`name`, `color`, `score`).
30. **`BuzzerMember`** — Maps `userId` to `teamId` (`@@unique([teamId, userId])`).
31. **`BuzzerRound`** — Question round (`sessionId`, `question`, `points`, `status`: `PENDING`/`OPEN`/`CLOSED`, `winnerId?`, `correct?`, `order`).
32. **`BuzzerBuzz`** — Timestamped student buzz (`roundId`, `userId`, `buzzedAt`, `@@unique([roundId, userId])`).

### Communication
33. **`Notification`** — In-app bell notification (`userId`, `type`, `title`, `message`, `read`, `link`, `classSessionId?`).
34. **`DirectMessage`** — 1-to-1 messaging (`senderId`, `recipientId`, `content`, `read`).
35. **`ForumPost`** — Batch discussion thread (`batchId`, `authorId`, `title`, `content`, `pinned`, `flagged`).
36. **`ForumReply`** — Thread reply (`postId`, `authorId`, `content`, `flagged`).

### Recordings, DRM & Security Auditing
*(Models 37–48 — 48 models total across the schema)*
37. **`Recording`** — Recorded class entry (`subjectId`, `uploadedById`, `title`, `classDate`, `videoUrl`, `duration`).
38. **`RecordingAccess`** — Watch access tracking (`recordingId`, `userId`, `watchedAt`, `completed`, `deviceId`, `ipAddress`, `lat`, `lng`, `@@unique([recordingId, userId])`).
39. **`RecordingProgress`** — Monotonic forward-only progress tracking (`userId`, `recordingId`, `maxReachedSeconds`, `lastSessionPositionSeconds`, `isCompleted`, `@@unique([recordingId, userId])`).
40. **`RecordingStreamLog`** — Logs every signed stream token request (`recordingId`, `userId`, `sessionToken`, `ipAddress`, `userAgent`) to detect multi-IP sharing.
41. **`RecordingFocusLog`** — Logs tab-switch / blur away durations during video playback (`recordingId`, `userId`, `durationAway`).
42. **`RecordingTermsAcceptance`** — Records anti-piracy terms acceptance per `(recordingId, userId)`.
43. **`AdminProgressResetLog`** — Logs admin resets of student recording progress (`adminId`, `userId`, `recordingId`, `reason`).
44. **`ActiveSession`** — Enforces single active login per user (`userId` unique, `token` unique, `deviceId`, `ipAddress`).
45. **`SecurityAlert`** — Security/sharing/reset alerts (`userId`, `type`, `message`, `resolved`).
46. **`AuditLog`** — General admin/system action log (`actorId`, `actorRole`, `action`, `targetType`, `targetId`, `details` JSON).
47. **`LoginOtp`** — Temporary OTP codes (`email` unique, `code`, `expiresAt`) — currently unused while 2FA is bypassed.
48. **`LoginAuditLog`** — Historical record of logins (`userId`, `email`, `ipAddress`, `userAgent`, `deviceType`).

---

## 5. Pages & API Routes Reference

### A. Pages (`src/app/**/page.tsx`)

#### Public & Auth
- `/` — Root entry (redirects based on session role via `src/proxy.ts` or renders landing redirect).
- `/login` — Email/password login page with comic-book styling & forgot-password request modal.
- `/register` — Role-selectable registration (Student, Teacher application, Parent with optional student link).

#### Super Admin & Admin (`/dashboard/super-admin/*` & `/dashboard/admin/*`)
- `/dashboard/super-admin` — Super Admin Overview (KPI stat cards, recent audit logs, quick links).
- `/dashboard/super-admin/users` — Full user roster, role/status management, teacher approvals, batch assignment modal, payment status tooltips.
- `/dashboard/super-admin/batches` — Full-width Batches table + Create/Edit Batch modal (requires Branch dropdown).
- `/dashboard/super-admin/batches/[id]` — Batch detail: linked branches, subjects, teachers, enrolled students.
- `/dashboard/super-admin/branches` — Physical & Online Branches roster + creation/edit.
- `/dashboard/super-admin/branches/[id]` — Branch detail: batches & subjects running at that campus.
- `/dashboard/super-admin/students` — Bulk student import (CSV/PDF drag-and-drop) & student management.
- `/dashboard/super-admin/student-import` — Alternate/redirect target for bulk student import (`/dashboard/super-admin/students/import` permanently redirects here in `next.config.ts`).
- `/dashboard/super-admin/enrollments` — Enrolment management view under Super Admin namespace.
- `/dashboard/super-admin/security` — Security Alerts, login audit logs, active sessions control, recording access revocation, progress resets.
- `/dashboard/admin/enrollments` — Primary sidebar-linked Enrolments approval queue (single + bulk approve/reject, optimistic UI).
- `/dashboard/admin/student-requests` — Teacher-submitted student removal/batch-switch request queue.
- `/dashboard/admin/users` — Alternate admin user management view.

#### Teacher (`/dashboard/teacher/*`)
- `/dashboard/teacher` — Teacher Overview ("My Classes" cards, pending student enrolment confirmations, quick stats).
- `/dashboard/teacher/students` — Cross-subject "My Students" directory with branch/batch filters & change-request modal.
- `/dashboard/teacher/grading` — Subject picker & AI Marking hub (shows `GEMINI_API_KEY` status banner).
- `/dashboard/teacher/buzzer` — Cross-subject Live Speed Buzzer launcher.
- `/dashboard/teacher/forum` — Cross-subject Discussion Forums directory.
- `/dashboard/teacher/performance` — Cross-subject Mark Analytics & Exam Sessions overview.
- `/dashboard/teacher/attendance` — Cross-subject Attendance Roll Call hub.
- `/dashboard/teacher/messages` — Direct Messages inbox with students.
- `/dashboard/teacher/quizzes/[quizId]/edit` — Edit draft quizzes & questions.
- `/dashboard/teacher/batches/[id]` — Batch overview from teacher perspective.
- `/dashboard/teacher/batches/[id]/students` — Batch student roster & actions.
- `/dashboard/teacher/batches/[id]/performance` — Batch performance & leaderboard view.
- `/dashboard/teacher/batches/[id]/quizzes/[quizId]` — Quiz submissions, grading table & 3-method marking review.
- `/dashboard/teacher/subjects/[id]` — Subject Command Hub (tabs/links to every subject tool).
- `/dashboard/teacher/subjects/[id]/calendar` — Class session scheduler (one-off/recurring, physical/online/hybrid) & resource attachment.
- `/dashboard/teacher/subjects/[id]/sessions/[sessionId]/attendance` — Per-session roll call & AI PDF attendance import.
- `/dashboard/teacher/subjects/[id]/syllabus` — Syllabus objectives manager, PDF AI extractor & coverage roadmap.
- `/dashboard/teacher/subjects/[id]/lesson-planner` — AI Lesson Plan generator & publisher.
- `/dashboard/teacher/subjects/[id]/quizzes` — Subject quiz dashboard (Draft/Published/Closed, analytics).
- `/dashboard/teacher/subjects/[id]/quizzes/builder` — Multi-type quiz builder (MCQ, Short Answer, Essay, mark schemes, timer, due date, marking mode).
- `/dashboard/teacher/subjects/[id]/grading` — Subject AI PDF Paper Grading tool.
- `/dashboard/teacher/subjects/[id]/performance` — Subject exam sessions, marks entry, AI PDF exam parser, student performance table.
- `/dashboard/teacher/subjects/[id]/buzzer` — Subject Speed Buzzer host console (teams, rounds, live buzz queue, import from lesson plan).
- `/dashboard/teacher/subjects/[id]/recordings` — Upload/manage class recording links & view watch analytics.
- `/dashboard/teacher/subjects/[id]/resources` — Subject study materials manager.
- `/dashboard/teacher/subjects/[id]/broadcast` — Subject announcements broadcaster.
- `/dashboard/teacher/subjects/[id]/forum` — Subject/batch forum moderation.
- `/dashboard/teacher/subjects/[id]/settings` — Subject settings & Teacher Assistant permission management.

#### Student (`/dashboard/student/*`)
- `/dashboard/student` — Student Dashboard (enrolled subject cards, HELIX score/stars/medals, leaderboard, upcoming classes, enrolment request modal).
- `/dashboard/student/quizzes` — Student Quizzes & Exams list (pending, completed, scores).
- `/dashboard/student/quizzes/[quizId]` — Active quiz taker (countdown timer, auto-submit/fallback confirm, MCQ + text inputs).
- `/dashboard/student/quizzes/[quizId]/results` — Graded quiz review (score, stars, medals, AI/teacher feedback, answer breakdown).
- `/dashboard/student/quiz/[id]` & `/dashboard/student/quiz/[id]/results` — Legacy/duplicate quiz taker & results routes (keep in sync or consolidate).
- `/dashboard/student/buzzer` — Live Speed Buzzer student join & buzz screen.
- `/dashboard/student/grading` — Student AI Paper Marking hub (requires `Paid` status).
- `/dashboard/student/forum` — Cross-subject Discussion Forums.
- `/dashboard/student/messages` — Direct Messages inbox with teachers.
- `/dashboard/student/batches/[id]` — Batch view for student.
- `/dashboard/student/subjects/[id]` — Subject Hub (announcements, quick links, stats).
- `/dashboard/student/subjects/[id]/calendar` — Upcoming/past classes & meeting links.
- `/dashboard/student/subjects/[id]/syllabus` — Student Syllabus Roadmap & completion progress.
- `/dashboard/student/subjects/[id]/resources` — Subject study materials & downloads.
- `/dashboard/student/subjects/[id]/recordings` — Secure DRM recording player (terms gate, monotonic progress, focus tracking).
- `/dashboard/student/subjects/[id]/grading` — Upload past paper + marking scheme for AI grading (`Paid` only).
- `/dashboard/student/subjects/[id]/adaptive-path` — AI Adaptive Study Path & AI Flashcards generator.
- `/dashboard/student/subjects/[id]/forum` — Batch discussion forum with profanity filter.

#### Parent (`/dashboard/parent/*`)
- `/dashboard/parent` — Children Overview (child switcher, KPI summary, subject cards).
- `/dashboard/parent/children/[id]` — Detailed child academic dashboard (attendance, marks, HELIX score, subjects).
- `/dashboard/parent/children/[id]/calendar` — Child's combined class calendar.
- `/dashboard/parent/children/[id]/subjects/[subjectId]/calendar` — Per-subject class calendar for child.
- `/dashboard/parent/children/[id]/subjects/[subjectId]/lesson-plan` — Published lesson plans for child's subject.
- `/dashboard/parent/children/[id]/subjects/lesson-plan` — Fallback lesson plan route.

#### Assistant (`/dashboard/assistant/*`)
- `/dashboard/assistant` — Assistant overview listing assigned `SubjectBranchTeacher` classes and granted permission badges. *(Linked sub-pages under `/dashboard/assistant/...` do not yet exist.)*

---

### B. API Routes (`src/app/api/**/route.ts`)

| Domain | Endpoint | Methods | Purpose |
| :--- | :--- | :--- | :--- |
| **Auth** | `/api/auth/login` | `POST` | Case-insensitive login, bcryptjs verification, sets HttpOnly JWT cookie, upserts `ActiveSession`, logs `LoginAuditLog`. |
| | `/api/auth/logout` | `POST` | Clears session cookie and removes `ActiveSession`. |
| | `/api/auth/register` | `POST` | Creates Student (auto-login), Parent (optional child link, auto-login), or Teacher (`PENDING` + notifies admins). |
| | `/api/auth/verify-otp` | `POST` | Legacy OTP verify route — **currently bypasses OTP check** for testing phase. |
| | `/api/auth/forgot-password` | `POST` | Logs a `PASSWORD_RESET_REQUESTED` `SecurityAlert`; does not send an email reset link yet. |
| **Health & Seed** | `/api/health` | `GET` | Checks env validation, PostgreSQL connectivity, and JWT sign/verify (`200` healthy / `503` degraded). |
| | `/api/health/grading` | `GET` | Checks DB connectivity and `GEMINI_API_KEY` presence. |
| | `/api/seed` | `GET` | **Unauthenticated** demo data seeder (Main/City/Online branches, Grade 11 Biology, sample users). |
| **Users** | `/api/users` | `GET` | Lists users (filterable by role/status). |
| | `/api/users/add` | `POST` | Admin creates user directly. |
| | `/api/users/import` | `POST` | Bulk CSV/PDF student import into branch/batch. |
| | `/api/users/[id]` | `PATCH` | Updates user role, approval status, payment status, accountDisabled, etc. |
| | `/api/users/[id]/performance` | `GET` | Aggregated student performance metrics. |
| | `/api/admin/users/assign-batch` | `POST` | Assigns a student to a batch/branch/subjects directly from User Management. |
| **Branches & Batches** | `/api/branches` | `GET`, `POST` | List/create branches. |
| | `/api/branches/[id]` | `GET`, `PATCH`, `DELETE` | Read/update/delete branch. |
| | `/api/branches/[id]/batches` | `GET`, `POST` | List/link batches in a branch. |
| | `/api/batches` | `GET`, `POST` | List/create batches (with branch assignment). |
| | `/api/batches/[id]` | `GET`, `PATCH`, `DELETE` | Read/update/delete batch. |
| | `/api/batches/[id]/branches` | `POST`, `DELETE` | Link/unlink branch on batch. |
| | `/api/batches/[id]/subjects` | `GET`, `POST` | List/create subjects in a batch. |
| | `/api/batches/[id]/students` | `GET`, `POST`, `DELETE` | List/add/remove students in a batch. |
| | `/api/batches/[id]/leaderboard` | `GET` | Batch HELIX leaderboard. |
| | `/api/batches/[id]/performance` | `GET` | Batch performance analytics. |
| | `/api/batches/[id]/performance-snapshot` | `GET` | Quick batch performance summary. |
| **Subjects & Staffing** | `/api/subjects` | `GET`, `POST` | List/create subjects. |
| | `/api/subjects/[id]` | `GET`, `PATCH`, `DELETE` | Read/update/delete subject. |
| | `/api/subjects/[id]/teachers` | `GET`, `POST`, `DELETE` | Manage teachers on a subject. |
| | `/api/subject-branch-teachers` | `POST`, `DELETE` | Assign/unassign teacher to `(subject, branch)`. |
| | `/api/subject-branch-teachers/assistant` | `POST`, `DELETE` | Assign/remove assistant + permissions JSON. |
| | `/api/subjects/[id]/students` | `GET` | Active enrolled students for a subject. |
| | `/api/subjects/[id]/enrollments` | `GET`, `POST`, `PATCH` | Subject-level enrollment management. |
| **Enrolments & Requests** | `/api/student-enrollments` | `GET`, `POST`, `PATCH` | Student enrolment requests & status transitions (`pending` -> `admin_approved` -> `active`/`rejected`). |
| | `/api/student-enrollments/bulk-approve` | `POST`, `PATCH` | Bulk approve enrolments. |
| | `/api/students/enroll-batch` | `GET`, `POST` | Student batch enrolment discovery & request submission. |
| | `/api/admin/enrollments` | `GET`, `PATCH` | Admin enrolment approval queue. |
| | `/api/admin/enrollments/bulk-approve` | `POST`, `PATCH` | Admin bulk enrolment approval. |
| | `/api/teacher/students` | `GET` | All students across a teacher's assigned subject-branches. |
| | `/api/teacher/student-requests` | `GET`, `POST` | Teacher creates/lists student removal or batch-switch requests. |
| | `/api/admin/student-requests` | `GET`, `PATCH` | Admin approves/rejects teacher student change requests. |
| **Sessions, Attendance & Syllabus** | `/api/subjects/[id]/sessions` | `GET`, `POST` | List/create class sessions (supports recurring generation). |
| | `/api/subjects/[id]/schedule` | `GET`, `POST`, `DELETE` | Recurring weekly schedule templates. |
| | `/api/sessions/[id]` | `PATCH` | Update session status (`TAUGHT`/`CANCELLED`), date, meeting link, syllabus codes. |
| | `/api/sessions/[id]/attendance` | `GET`, `POST` | Fetch/save student attendance records for a class session. |
| | `/api/sessions/[id]/resources` | `GET`, `POST`, `DELETE` | Attach/remove pre-watch resources on a class session. |
| | `/api/sessions/[id]/ping` | `POST` | Send class-starting notification ping to enrolled students. |
| | `/api/attendance/parse-pdf` | `POST` | Gemini AI extracts attendance roll call from uploaded PDF. |
| | `/api/subjects/[id]/syllabus` | `GET`, `POST`, `DELETE` | List/add/AI-parse PDF/delete syllabus objectives (includes `DOMMatrix` polyfill & Biology fallback seed). |
| | `/api/subjects/[id]/syllabus-tracking` | `GET` | Computes syllabus objective coverage % across taught/scheduled sessions. |
| | `/api/subjects/[id]/lesson-plan` | `GET`, `POST` | List or generate AI lesson plans via Gemini. |
| | `/api/subjects/[id]/resources` | `GET`, `POST` | Subject-level study materials + member notifications. |
| | `/api/subjects/[id]/announcements` | `GET`, `POST` | Subject announcements + member notifications. |
| **Quizzes & Gamification** | `/api/quizzes` | `GET`, `POST` | List quizzes (filtered by role/enrollment/subject) or create quiz with questions. |
| | `/api/quizzes/[id]` | `GET`, `PATCH`, `PUT` | Fetch quiz details, update draft quiz/questions, publish/close status. |
| | `/api/quizzes/[id]/questions` | `POST` | Add questions to a quiz. |
| | `/api/quizzes/[id]/submit` | `POST` | Submit student quiz attempt, auto-grade MCQs, optionally invoke AI grading, recalculate HELIX points/stars/medals. |
| | `/api/quizzes/[id]/students` | `GET` | List students & attempt statuses for a quiz. |
| | `/api/quizzes/[id]/analytics` | `GET` | Per-question accuracy and score distribution analytics. |
| | `/api/quizzes/attempts/[attemptId]/grade` | `POST` | Teacher manual grading / AI mark override + recalculates attempt & leaderboard. |
| | `/api/ai/grade-quiz` | `POST` | Calls Gemini REST (`gemini-1.5-flash`) to grade short/essay answers with keyword-heuristic fallback; logs to `AIGradingLog`. |
| | `/api/leaderboard` | `GET` | Global / batch HELIX leaderboard. |
| | `/api/students/me/ranking` | `GET` | Current student's rank, HELIX score, stars, medals. |
| | `/api/student/profile` | `GET` | Current student's `StudentProfile`. |
| **AI Paper Grading, Exams & Study AI** | `/api/subjects/[id]/grading` | `GET`, `POST` | Upload marking scheme PDF + student script PDF -> Gemini grades & auto-creates `ExamRecord` (`Paid` check for students). |
| | `/api/subjects/[id]/exams` | `GET`, `POST` | List/create `ExamRecord` marks. |
| | `/api/subjects/[id]/exam-sessions` | `GET`, `POST`, `DELETE` | List/upsert/delete `ExamSession` qualitative reviews. |
| | `/api/ai/parse-exam-results` | `POST` | Gemini extracts student names & marks from uploaded exam PDF. |
| | `/api/subjects/[id]/performance` | `GET` | Subject exam & quiz performance analytics. |
| | `/api/subjects/[id]/student-performance-table` | `GET` | Tabular per-student performance matrix for a subject. |
| | `/api/student/performance/[subjectId]/adaptive-path` | `GET` | Gemini generates personalized weak-topic adaptive study path. |
| | `/api/student/performance/[subjectId]/flashcards` | `GET` | Gemini generates revision flashcards for weak areas. |
| **Live Speed Buzzer** | `/api/subjects/[id]/buzzer` | `GET`, `POST` | List/create buzzer sessions with join codes, teams, rounds. |
| | `/api/subjects/[id]/buzzer/import-lesson` | `POST` | Import quiz questions from a `LessonPlan` into a buzzer session. |
| | `/api/buzzer/[sessionId]` | `GET`, `POST`, `PATCH`, `DELETE` | Poll session state (`GET`), submit student buzz (`POST`), host open/close/award round (`PATCH`), delete session (`DELETE`). |
| | `/api/buzzer/[sessionId]/ws` | `GET` | HTTP JSON readiness endpoint (Next.js/Vercel does not upgrade to raw WebSockets; client falls back to 1s HTTP polling). |
| **Recordings & DRM** | `/api/subjects/[id]/recordings` | `GET`, `POST` | List/add class recording metadata (`videoUrl` external link). |
| | `/api/recordings/[id]/stream` | `GET` | Verifies active enrolment + `Paid` status + non-revoked access; issues 1-hour HMAC-signed stream token; logs `RecordingStreamLog` and raises `SHARE_ATTEMPT` alert on multi-IP use within 60 mins. |
| | `/api/recordings/[id]/video` | `GET` | Validates HMAC token and redirects (`307`) to stored `recording.videoUrl`. |
| | `/api/recordings/[id]/progress` | `GET`, `POST` | Enforces monotonic forward-only playback progress (`RecordingProgress`). |
| | `/api/recordings/[id]/focus-log` | `POST` | Logs tab-blur / window-away duration (`RecordingFocusLog`). |
| | `/api/recordings/[id]/terms-accept` | `POST` | Records anti-piracy terms acceptance (`RecordingTermsAcceptance`). |
| | `/api/recordings/[id]/watch` | `POST` | Updates `RecordingAccess` watch metadata (IP, device, geolocation). |
| | `/api/admin/recordings` | `GET` | Admin overview of recording stream/focus logs and student progress. |
| | `/api/admin/recordings/reset-progress` | `POST` | Admin resets a student's monotonic playback lock & logs `AdminProgressResetLog`. |
| **Comms & Admin Audit** | `/api/subjects/[id]/forum` | `GET`, `POST` | Batch discussion posts & replies (runs `src/lib/profanity.ts` filter). |
| | `/api/messages` | `GET`, `POST` | Direct messages between users. |
| | `/api/notifications` | `GET`, `POST`, `PATCH`, `PUT`, `DELETE` | Fetch/manage user notifications. |
| | `/api/notifications/mark-read` | `POST`, `PATCH` | Mark individual or all notifications as read. |
| | `/api/audit-logs` & `/api/admin/audit-logs` | `GET` | Fetch `AuditLog` entries. |
| | `/api/admin/security-alerts` | `GET`, `PATCH` | List and resolve `SecurityAlert` entries. |
| | `/api/admin/session-audit` | `GET`, `POST` | Inspect `LoginAuditLog`/`ActiveSession` and revoke sessions/recording access or send warning emails. |

---

## 6. External Services Connected

1. **PostgreSQL Database (Neon / Vercel Postgres)** — Primary relational data store connected via Prisma (`POSTGRES_PRISMA_URL` pooled connection prioritized over `POSTGRES_URL` / `DATABASE_URL`).
2. **Vercel (Hobby Plan)** — Hosts the Next.js application with Preview (`develop`) and Production (`main`) deployments.
3. **GitHub (`shakeeljaleel/EDUplatform`)** — Source repository triggering Vercel builds on push.
4. **Google Gemini API (Google AI Studio)** — Powers AI quiz short-answer/essay grading, AI PDF past-paper grading, AI lesson planning, syllabus PDF parsing, attendance/exam PDF extraction, adaptive study paths, and flashcards.
   - **Action Note:** Verify the API key in Google AI Studio after cancelling Google AI Pro (AI Studio billing is typically separate from AI Pro, and `gemini-1.5-flash` should be verified/upgraded to a current model such as `gemini-2.5-flash`).
5. **SMTP Email Server (Optional, via Nodemailer)** — Used only when `NODE_ENV === 'production'` AND `SMTP_HOST` is set; otherwise emails are logged to server stdout.
6. **Firebase Admin SDK (Optional / Dormant)** — Credential parser exists in `src/lib/firebase-admin.ts` and `/api/health` checks its config, but Firebase SDK is not installed in `package.json` nor actively used for storage/database.
7. **External Video Hosts (Zoom / YouTube / Cloud URLs)** — Recordings store external URLs (`Recording.videoUrl`) and `/api/recordings/[id]/video` redirects to them after validating the HMAC token.

---

## 7. Environment Variables Reference

> **Security Rule:** Real values are NEVER stored in Git or in handover zips. Keep your production secrets in Vercel Environment Variables and a password manager. See `.env.example` for the blank template.

| Variable Name | Required? | Purpose |
| :--- | :--- | :--- |
| `POSTGRES_URL` | **Required** | Primary PostgreSQL URL read directly by `prisma/schema.prisma`. |
| `POSTGRES_PRISMA_URL` | **Recommended (Vercel/Neon)** | Pooled PostgreSQL URL prioritized first by `src/lib/prisma.ts` at runtime. |
| `POSTGRES_URL_NON_POOLING` | Optional | Direct (unpooled) Postgres fallback for migrations/CLI. |
| `DATABASE_URL` | Optional (alias) | Standard Prisma fallback URL (auto-populated by `next.config.ts` and `scripts/prepare-env.js`). |
| `DATABASE_UNPOOLED` | Optional | Neon unpooled connection fallback checked by `src/lib/prisma.ts` & `src/lib/env.ts`. |
| `VERCEL_POSTGRES_URL` | Optional | Legacy Vercel Postgres fallback alias. |
| `NEXTAUTH_SECRET` | **Required (Prod)** | Primary secret for signing/verifying HS256 JWT `session` cookies (32+ chars). |
| `JWT_SECRET` | Fallback for `NEXTAUTH_SECRET` | Secondary JWT secret name if `NEXTAUTH_SECRET` is not set. |
| `NEXTAUTH_URL` | Recommended (Prod) | Canonical base URL of the app (falls back to `VERCEL_URL` or request origin). |
| `NEXT_PUBLIC_APP_URL` | Optional | Browser-accessible application URL. |
| `HMAC_SECRET` | Recommended (Prod) | Secret key for signing 1-hour recording stream tokens (`src/lib/hmac.ts`); falls back to `JWT_SECRET`. |
| `GEMINI_API_KEY` | **Required for AI** | Google AI Studio API key used across all Gemini endpoints. Without it, `/api/ai/grade-quiz` falls back to keyword heuristics and other AI endpoints error out. |
| `NODE_ENV` | Standard | `development` or `production` (controls secure cookies, SMTP sending, Prisma caching). |
| `SMTP_HOST` | Optional | SMTP server hostname for Nodemailer. If unset, emails log to console. |
| `SMTP_PORT` | Optional | SMTP port (defaults to `587`). |
| `SMTP_SECURE` | Optional | `"true"` for TLS/465, `"false"` otherwise. |
| `SMTP_USER` | Optional | SMTP username. |
| `SMTP_PASS` | Optional | SMTP password. |
| `FIREBASE_ADMIN_PROJECT_ID` / `FIREBASE_PROJECT_ID` / `NEXT_PUBLIC_FIREBASE_PROJECT_ID` | Optional (unused) | Optional Firebase project ID checked by `src/lib/firebase-admin.ts`. |
| `FIREBASE_ADMIN_CLIENT_EMAIL` / `FIREBASE_CLIENT_EMAIL` | Optional (unused) | Optional Firebase service account email. |
| `FIREBASE_ADMIN_PRIVATE_KEY` / `FIREBASE_PRIVATE_KEY` | Optional (unused) | Optional Firebase RSA private key (auto-sanitizes escaped `\n` or JSON wrappers). |
| `VERCEL_URL` | Auto-set by Vercel | Used as fallback origin in `src/lib/env.ts`. |

---

## 8. How to Run Locally (Step by Step)

### Prerequisites
- **Node.js 22+** (matches `.nvmrc` and `package.json#engines`)
- **PostgreSQL** (local Postgres 15+ or a Neon/Supabase dev database URL)

### Setup Steps
1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Configure environment variables:**
   ```bash
   cp .env.example .env.local
   ```
   Fill in at minimum:
   - `POSTGRES_URL` and `POSTGRES_PRISMA_URL` (pointing to your local or dev PostgreSQL database)
   - `NEXTAUTH_SECRET` (e.g., output of `openssl rand -hex 32`)
   - `GEMINI_API_KEY` (from Google AI Studio, for AI features)
   - *(Note: Prisma CLI reads `.env` by default, so either also copy the DB URL into `.env` or export `POSTGRES_URL` before running Prisma commands. Running `npm run build` automatically runs `scripts/prepare-env.js` which writes DB URLs to `.env` — be careful not to overwrite extra vars in `.env`, keep secrets in `.env.local`.)*
3. **Push schema & generate Prisma client:**
   ```bash
   npx prisma db push
   npx prisma generate
   ```
4. **Seed test data (choose one):**
   ```bash
   # Recommended: Full multi-portal seed (creates @helix.test accounts + Cambridge A Level Biology 2026)
   npx tsx scripts/seed-test-data.ts

   # OR minimal Super Admin only (admin@eduplatform.com):
   npx tsx scripts/seed.ts
   ```
5. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` (auto-redirects to `/login`).
6. **Verify health endpoints:**
   - `GET http://localhost:3000/api/health` — checks env, DB, and JWT signing.
   - `GET http://localhost:3000/api/health/grading` — checks DB and `GEMINI_API_KEY`.

### Quality Gate Commands
```bash
npm run ui-check      # Enforces COMPONENT-STANDARDS.md (no ALL CAPS buttons, no button gradients, no inner greetings)
npm run type-check    # tsc --noEmit
npm run lint          # eslint
npm run build         # Runs ui-check -> prepare-env -> prisma db push -> prisma generate -> next build
npm run test:e2e      # Playwright E2E tests (expects server running & admin@eduplatform.com seeded)
```

---

## 9. Deployment Workflow & Mandatory Rules

### Active Hosting: Vercel Hobby Plan
Connected to `https://github.com/shakeeljaleel/EDUplatform.git`:
- **`develop` branch** -> Vercel **Preview** deployment
- **`main` branch** -> Vercel **Production** deployment

### Strict Vercel Hobby Plan Deployment Rule (`AGENTS.md` & `.agents/rules/deployment.md`)
Because the project runs on the Vercel Hobby plan (strict build/rate limits), **every change MUST follow this exact sequential workflow**:
1. Make all code changes in **ONE single commit** on `develop`.
2. Run `npm run build` locally to verify clean compilation (which also runs `ui-check`, `prepare-env`, Prisma generate, and Next.js build).
3. Push **ONCE** to `develop`.
4. **Wait** for the Vercel Preview deployment on `develop` to reach **`Ready`** status.
5. Merge `develop` into `main` and push **ONCE** to `main`.
6. **NEVER** push multiple commits in quick succession. **NEVER** push to `develop` and `main` within seconds of each other. Always one push at a time, waiting for `Ready` before proceeding.

### Build Pipeline Caveat (`package.json`)
`npm run build` runs:
```bash
node scripts/ui-check.js && node scripts/prepare-env.js && (npx prisma db push --accept-data-loss || true) && prisma generate && next build
```
- **Warning:** `npx prisma db push --accept-data-loss || true` runs automatically on every build! It silently swallows errors (`|| true`) and will drop columns/tables if you rename fields in `schema.prisma` without a proper migration. For production stability, migrate to versioned `prisma migrate deploy` when ready.
- **Note on `deploy-setup.md`:** `deploy-setup.md` describes an older Linode + CentminMod + PM2 plan and is **not** the active deployment target (Vercel is active).

---

## 10. Seed, Utility & Test Scripts

| Script / Endpoint | How to Run | What It Does / Creates |
| :--- | :--- | :--- |
| **`scripts/seed-test-data.ts`** | `npx tsx scripts/seed-test-data.ts` | **Primary full-portal seed.** Reads `.env.production` then `.env`. Cleans and recreates 7 `@helix.test` users (Super Admin `admin@helix.test`, Teacher `teacher@helix.test`, Assistant `assistant@helix.test`, Parent `parent@helix.test`, Students `student@helix.test`, `emma@helix.test`, `ryan@helix.test` — bcryptjs 12 rounds; check script source for test passwords), Branch `Helix Test Campus`, Batch `Cambridge A Level Biology 2026`, Subject `Biology`, 15 syllabus objectives (`BIO-1.1`–`BIO-5.2`), 8 class sessions (5 taught, 3 upcoming), attendance records, quizzes with MCQ + short answer + graded attempts, exams, forum posts, messages, and notifications. |
| **`scripts/seed.ts`** | `npx tsx scripts/seed.ts` | Creates a single Super Admin (`admin@eduplatform.com`). Used by Playwright `tests/auth.spec.ts`. |
| **`GET /api/seed`** | `curl http://localhost:3000/api/seed` | HTTP endpoint that upserts demo branches (Main/City/Online), `Grade 11 Biology Batch`, `teacher@test.com`, `admin@eduplatform.com`, 5 test students, `parent@test.com`, syllabus objectives, and 1 upcoming class. **(Security risk: unauthenticated!)** |
| **`scripts/recall-all-logins.ts`** | `npx tsx scripts/recall-all-logins.ts` | Deletes all rows in `ActiveSession`, forcing every logged-in user to re-authenticate. |
| **`scripts/clean_duplicate_sessions.js`** | `node scripts/clean_duplicate_sessions.js` | Finds and deletes duplicate `ClassSession` rows with identical `(subjectId, title, scheduledDate)`. |
| **`scripts/ui-check.js`** | `npm run ui-check` | Scans `src/**/*.{ts,tsx}` and fails build on ALL CAPS button text, `linear-gradient` inline button styles, or `"Welcome back,"` greetings on inner non-overview pages. |
| **`scripts/prepare-env.js`** | `node scripts/prepare-env.js` | Runs during `npm run build` to write `POSTGRES_URL`, `POSTGRES_PRISMA_URL`, and `DATABASE_URL` into `.env` so Prisma CLI finds them on Vercel. |
| **`prisma/enroll_students.ts`** | `npx tsx prisma/enroll_students.ts` | Legacy one-off script with hardcoded batch/subject UUIDs. |
| **`src/scripts/seed-biology.js`** | `node src/scripts/seed-biology.js` | Legacy one-off script with hardcoded Biology UUID. |
| **`tests/auth.spec.ts`** | `npm run test:e2e` | Playwright suite verifying admin login (`admin@eduplatform.com`), absence of server config error on `/login`, single `"Welcome back"` greeting on Super Admin Overview, and zero greetings on `/dashboard/super-admin/batches`. |

---

## 11. Design System & UI Standards (`COMPONENT-STANDARDS.md` & `globals.css`)

HELIX uses a distinctive **bold comic-book / neo-brutalist bio-digital** visual language:

### Colour Palette
- **Ink / Border / Shadow:** `#1a1a2e` (deep midnight ink used for all 3px borders and hard offset shadows)
- **Primary Green (CTA / Success):** `#00c853` (hover `#00e676`)
- **Electric Blue (Secondary / DNA):** `#2979ff`
- **Vibrant Purple (DNA):** `#aa00ff`
- **Warning Orange:** `#ff6d00`
- **Hot Pink / Danger:** `#f50057` / `#ff1744`
- **Text:** Primary `#0f172a`, Secondary `#475569`, Muted `#94a3b8`
- **Sidebar:** Solid dark `#1a1a2e` with white active pills and green `#00c853` active icon highlight
- **Page Background:** Soft bio-tint (`#f0f9ff` -> `#f0fdf4` -> `#fdf4ff`) with floating `DNABackground` & translucent `.bio-particle` orbs

### Typography
- **Body / UI Font:** `Inter` (`next/font/google` in `layout.tsx` + CSS `--font-ui`)
- **Display / Headings:** `Outfit` (`--font-display`, weight `800–900`, tight tracking `-0.03em`)

### Mandatory Component Rules (Enforced by `scripts/ui-check.js`)
1. **Solid Fills Only — No Gradients:** Cards, stat cards, and buttons MUST use solid flat colours (`#00c853`, `#2979ff`, `#aa00ff`, `#ff6d00`, `#f50057`, `#ffffff`), never `linear-gradient` (except page background and the sidebar `HELIX` wordmark text).
2. **Comic Borders & Hard Offset Shadows:**
   - Buttons: `border: 3px solid #1a1a2e`, `border-radius: 50px`, `box-shadow: 4px 4px 0px #1a1a2e`, hover bob animation.
   - Cards: `border: 3px solid #1a1a2e`, `border-radius: 16px`, `box-shadow: 5px 5px 0px #1a1a2e`.
   - Back buttons (`.btn-back`): white pill, `2px solid #1a1a2e`, `3px 3px 0px #1a1a2e`.
   - Hamburger toggle (`.hamburger-btn`): plain `☰` glyph, no border/circle/shadow.
   - Notification bell (`.notification-bell-btn`): 44×44 circular comic button with pulsing red unread badge.
3. **Sentence Case Only:** Button labels and UI pills must use sentence case (e.g., `"Create batch"`, `"Save changes"`). **Never ALL CAPS**.
4. **Greeting Headers:** `"Welcome back"` greeting banners are allowed **ONLY** on main role Overview pages — never on inner sub-pages.
5. **Information Architecture:**
   - **Branches** and **Batches** stay strictly separated on their own pages.
   - Every Batch creation/edit form must include a **Branch dropdown** (all branches + `"Global (No specific branch)"`).

---

## 12. Feature Status (Honest Assessment)

| Feature | Status | Details / Notes |
| :--- | :--- | :--- |
| **Auth (Email/Password + Single Active Session + Role Routing)** | **Working** | Case-insensitive login, bcryptjs validation, HttpOnly HS256 JWT cookie, `ActiveSession` enforcement, `LoginAuditLog`. |
| **2FA Email OTP on Login** | **Partly built (Bypassed)** | `LoginOtp` model, `sendOtpEmail`, and `/api/auth/verify-otp` exist, but OTP verification was deliberately bypassed during testing (`efabda8`, `205fb4c`). |
| **Forgot Password / Self-Service Reset** | **Partly built** | `/api/auth/forgot-password` only logs a `SecurityAlert` for admin awareness; no tokenized email reset flow exists yet. |
| **Super Admin: Branches, Batches, Subjects, Teachers** | **Working** | Full CRUD, M:N `BatchBranch`, multi-subject/multi-teacher per branch (`SubjectBranchTeacher`). |
| **Super Admin: User Management & Batch Assignment** | **Working** | Teacher approval, account disable, payment status toggle + pending tooltip, direct batch assignment modal. |
| **Super Admin: Bulk Student Import (CSV / PDF)** | **Working** | Drag-and-drop upload parses CSV/PDF and imports students into selected branch/batch. |
| **2-Step Student Enrolment Approval** | **Working** | Student requests (`pending`) -> Admin approves/bulk-approves (`admin_approved`) -> Teacher confirms (`active`) with notifications & optimistic UI. |
| **Teacher Portal: Class Calendar, Recurring Sessions & Attendance** | **Working** | Physical/Online/Hybrid scheduling, pre-watch resources, manual attendance roll call, AI PDF attendance parsing. |
| **Syllabus Roadmap & AI PDF Syllabus Extraction** | **Working** | Objectives CRUD, coverage %, `DOMMatrix` polyfill added for server-side `pdf-parse`; dynamic fallback Biology seeding. |
| **Quiz Builder, Draft Editing, Timer, 3-Method Marking & Gamification** | **Working** | MCQ auto-grade, Gemini AI grading (with heuristic fallback), teacher manual override, due-date timezone fix, countdown timer, answers review page, HELIX points/stars/medals/leaderboard. |
| **AI Paper Grading (Past Papers PDF)** | **Working (Key-dependent)** | Extracts text from marking scheme + script PDFs via `pdf-parse`, grades via Gemini, auto-logs `ExamRecord`. Paywalled to `Paid` students. Depends on valid `GEMINI_API_KEY` & working Gemini model. |
| **AI Lesson Planner, Adaptive Path & Flashcards** | **Working (Key-dependent)** | Uses `@google/generative-ai` (`gemini-1.5-flash`). Fails if `GEMINI_API_KEY` is missing or if `gemini-1.5-flash` is deprecated on the key. |
| **Live Speed Buzzer** | **Partly built (Polling fallback)** | Functional via 1-second HTTP polling (`GET`/`POST`/`PATCH /api/buzzer/[sessionId]`), team scoring, batch filtering, and lesson-plan import. However, true WebSockets do NOT work on Vercel serverless — `/api/buzzer/[sessionId]/ws` is a plain HTTP GET route, causing the browser's `new WebSocket()` attempt to error before polling takes over. |
| **Recordings & Anti-Sharing DRM** | **Partly built** | HMAC-signed 1-hour URLs, monotonic forward-only playback, terms acceptance, focus/tab-away logging, multi-IP `SHARE_ATTEMPT` alerts, and admin reset all work. However, `/api/recordings/[id]/video` redirects to the raw external `videoUrl` (so a determined user could inspect the redirect destination), and `rotateHmacSecret()` is in-memory only (not persisted across Vercel serverless instances). |
| **Discussion Forums & Profanity Filter** | **Working** | Batch-scoped posts/replies with profanity filtering and teacher/admin moderation. |
| **Direct Messages & In-App Notifications** | **Working** | 1-to-1 messaging; notification bell with auto-mark-read and mark-all-read API. |
| **Parent Portal** | **Working** | Multi-child switcher, child overview, class calendar, subject calendars, published lesson plans, flat HELIX styling. |
| **Teacher Assistant Portal** | **Partly built (Broken links)** | Overview page (`/dashboard/assistant`) displays assigned classes and permission pills, and teachers can grant permissions. **None of the linked sub-pages exist** (`/dashboard/assistant/forum`, `/dashboard/assistant/subjects/[id]/grading|forum|quizzes|analytics|attendance|resources` all 404). |
| **Payment Gateway / Online Billing** | **Not started** | `StudentProfile.paymentStatus` (`Paid`/`Pending`) is manually toggled by Super Admin; no Stripe/PayHere integration. |
| **Standalone AI Student Tutor Chatbot** | **Not started** | There is no general conversational AI chatbot route/UI yet (AI features are task-specific: grading, lesson plans, adaptive path, flashcards, PDF parsing). |
| **Cloud File Storage (S3 / Vercel Blob / R2)** | **Not started** | Static sample PDFs live in `public/uploads/`. Uploaded PDFs for grading/parsing are parsed in memory (`arrayBuffer()`) and not persisted to object storage; study materials and recordings rely on external URLs. |

---

## 13. Known Bugs, Risks & Issues (With What's Been Tried)

1. **Assistant Portal Sub-Pages 404 (`src/app/dashboard/assistant/page.tsx` & `src/components/Sidebar.tsx`)**
   - *Issue:* The Assistant dashboard and sidebar link to 7 sub-routes under `/dashboard/assistant/...`, none of which have `page.tsx` files yet.
   - *Tried:* Only the permission model (`SubjectBranchTeacherAssistant`) and overview page were built.
2. **Gemini Model `gemini-1.5-flash` Deprecation Risk**
   - *Issue:* `gemini-1.5-flash` is hardcoded in 8 API files (`/api/ai/grade-quiz`, `/api/ai/parse-exam-results`, `/api/attendance/parse-pdf`, `/api/subjects/[id]/grading`, `/api/subjects/[id]/lesson-plan`, `/api/subjects/[id]/syllabus`, `/api/student/performance/[subjectId]/adaptive-path`, `/api/student/performance/[subjectId]/flashcards`). Google has deprecated/retired 1.5 models on newer AI Studio keys, which can cause 404 errors (making `/api/ai/grade-quiz` silently fall back to keyword heuristics and other routes return 500).
   - *Fix needed:* Extract model name into a central constant/env var (e.g., `GEMINI_MODEL=gemini-2.5-flash`).
3. **Unauthenticated `/api/seed` & `/api/ai/grade-quiz` Endpoints**
   - *Issue:* `GET /api/seed` has no auth check and can be triggered by anyone in production, inserting demo accounts with known passwords. `POST /api/ai/grade-quiz` also does not call `getSession()`.
   - *Fix needed:* Guard `/api/seed` behind `SUPER_ADMIN` auth + disable in production, and require session auth on `/api/ai/grade-quiz`.
4. **`/dashboard/admin/*` Missing Role Check in `src/proxy.ts`**
   - *Issue:* `src/proxy.ts` enforces role guards on `/dashboard/super-admin`, `/dashboard/teacher`, `/dashboard/student`, `/dashboard/parent`, and `/dashboard/assistant`, but does **not** have an explicit guard for `/dashboard/admin/*` (used by `/dashboard/admin/enrollments`, `/dashboard/admin/student-requests`, `/dashboard/admin/users`). Non-admin logged-in users could load the page shell before API calls reject them with 401/403.
5. **Buzzer WebSocket Console Errors**
   - *Issue:* `src/lib/buzzer-socket.ts` always tries `new WebSocket(.../api/buzzer/[id]/ws)` on mount. Because Vercel serverless cannot upgrade WebSockets, every client logs a WS connection failure and runs 5 reconnect timers while HTTP polling handles actual sync.
   - *Tried:* Added `studentId` to buzz payload, state resync on reconnect, and 1-second HTTP polling fallback (`d7d3f62`, `a95f26f`).
6. **Duplicate / Overlapping Routes**
   - Student quiz routes exist under both `/dashboard/student/quizzes/[quizId]` and `/dashboard/student/quiz/[id]`.
   - Admin pages are split across `/dashboard/super-admin/*` and `/dashboard/admin/*` (including duplicate `users` and `enrollments` pages), and `/dashboard/super-admin/students` vs `/dashboard/super-admin/student-import`.
7. **`npm run build` Overwrites `.env` & Runs `prisma db push --accept-data-loss`**
   - *Issue:* `scripts/prepare-env.js` overwrites `.env` with only the 3 Postgres variables during every build, which can wipe other vars if a developer stores `GEMINI_API_KEY` in `.env` instead of `.env.local`. And `--accept-data-loss` is risky in production.
8. **In-Memory HMAC Secret Rotation (`src/lib/hmac.ts`)**
   - *Issue:* `rotateHmacSecret()` mutates a module-level variable, which only affects one Vercel serverless lambda instance and resets on cold start.
9. **Leftover Local SQLite Files & Stale `deploy-setup.md`**
   - *Issue:* Untracked `dev.db` / `prisma/dev.db` exist locally (gitignored) from early SQLite prototyping before PostgreSQL migration; `deploy-setup.md` documents an unused Linode setup.
10. **Inconsistent bcrypt Salt Rounds & Missing `ActiveSession` on Self-Registration**
    - `scripts/seed-test-data.ts` uses 12 salt rounds, while `/api/auth/register` and `scripts/seed.ts` use 10 rounds (bcryptjs handles both transparently during `compare`, so login works, but standardizing on 12 is cleaner). Also `/api/auth/register` calls `createSession()` without creating an `ActiveSession` row.

---

## 14. Important Past Decisions & Rationale

1. **Vercel Hobby Plan Sequential Deploy Workflow (`AGENTS.md`):** Rapid pushes to `develop` and `main` hit Vercel Hobby build limits/concurrency errors, so all changes are batched into one commit, built locally first, pushed to `develop`, verified `Ready`, then merged and pushed to `main`.
2. **PostgreSQL + `POSTGRES_PRISMA_URL` Priority (`src/lib/prisma.ts`, `next.config.ts`):** Migrated away from SQLite for Vercel serverless persistence. Vercel/Neon provides multiple env var names (`POSTGRES_PRISMA_URL`, `POSTGRES_URL`, `DATABASE_URL`); `src/lib/prisma.ts` explicitly prioritizes `POSTGRES_PRISMA_URL` for connection pooling and aliases `prisma.enrollment` -> `prisma.studentEnrollment` for backward compatibility.
3. **Node.js 22 Pin (`.nvmrc` & `package.json`):** Upgraded from Node 20 to Node 22 (`2f1e506`) to avoid Vercel Node 20 EOL deprecation warnings.
4. **Next.js 16 `src/proxy.ts`:** Adopted Next.js 16's `proxy` export instead of deprecated `middleware.ts`.
5. **Comic-Book Solid Flat UI Overhaul (`3a2712b`, `fc26f94`, `COMPONENT-STANDARDS.md`):** Replaced earlier glassmorphism/gradient cards and buttons with solid flat comic-book fills, `3px solid #1a1a2e` borders, hard offset shadows, and sentence-case buttons; enforced automatically via `scripts/ui-check.js` in every build.
6. **2-Step Student Enrolment Approval (`74d50f3`, `408cd7f`, `f47b2bf`):** Enrolments require Admin approval (`admin_approved`) followed by Teacher confirmation (`active`) so admins control billing/capacity while teachers control class rosters.
7. **3-Method Quiz Marking System (`bef6c6c`, `4843f89`):** Supports MCQ auto-grading, Gemini AI short-answer/essay grading (with heuristic fallback + `AIGradingLog`), and teacher manual grading/override — unified through `src/lib/gamification.ts#recalculateQuizAttempt`.
8. **Bypassing 2FA OTP During Testing (`efabda8`, `205fb4c`):** Email OTP was disabled on login so QA/demo testing across 5 portals could proceed without configuring production SMTP; the underlying DB table and Nodemailer templates remain ready to re-enable.
9. **`DOMMatrix` Polyfill for `pdf-parse` (`8d57096`):** `pdf-parse` v2 internally loads `pdfjs-dist`, which crashed on Vercel Node serverless with `ReferenceError: DOMMatrix is not defined`; polyfilled in `/api/subjects/[id]/syllabus` (apply the same pattern if other PDF routes hit it on Vercel).

---

## 15. Recommended Next Steps (In Priority Order)

1. **Security Hardening (High Priority / Quick Wins)**
   - Lock down or remove `GET /api/seed` in production.
   - Add `getSession()` auth check to `POST /api/ai/grade-quiz`.
   - Add `/dashboard/admin` -> `role !== 'SUPER_ADMIN'` guard in `src/proxy.ts`.
   - Re-enable 2FA Email OTP (with a feature flag like `ENABLE_LOGIN_OTP=true`) and implement real tokenized email reset for `/api/auth/forgot-password` once production SMTP is configured.
2. **Upgrade Gemini Model & Centralize AI Client**
   - Create a shared `src/lib/gemini.ts` helper reading `process.env.GEMINI_MODEL || 'gemini-2.5-flash'` and replace all 8 hardcoded `gemini-1.5-flash` calls.
   - Verify the Google AI Studio API key is active and test `/api/health/grading` plus one live AI grading call.
3. **Complete the Teacher Assistant Portal**
   - Build the missing sub-pages under `src/app/dashboard/assistant/` (or allow assistants to reuse teacher subject views gated by their `SubjectBranchTeacherAssistant.permissions` JSON on both UI and API).
4. **Clean Up Duplicate Routes & Technical Debt**
   - Consolidate `/dashboard/student/quiz/[id]` into `/dashboard/student/quizzes/[quizId]` (add redirects).
   - Consolidate `/dashboard/admin/*` and `/dashboard/super-admin/*` duplicates.
   - Replace `scripts/prepare-env.js` overwriting `.env` and move from `prisma db push --accept-data-loss` during builds to versioned Prisma migrations (`prisma migrate deploy`).
5. **Real-Time Buzzer & Cloud Media Storage**
   - Either remove the failing `new WebSocket()` attempt in `src/lib/buzzer-socket.ts` (clean HTTP polling/SSE) or integrate a managed realtime service (Pusher, Ably, or Supabase Realtime) for true sub-second buzz latency on Vercel.
   - Integrate cloud object storage (Vercel Blob, Cloudflare R2, or S3) for uploaded PDFs, study materials, and signed video delivery instead of redirecting to raw external URLs.
6. **Payment Integration & Expanded Test Coverage**
   - Connect a payment provider (Stripe / PayHere) to automate `StudentProfile.paymentStatus`.
   - Expand Playwright E2E tests in `tests/` to cover Teacher, Student, Parent, and Quiz submission flows.
