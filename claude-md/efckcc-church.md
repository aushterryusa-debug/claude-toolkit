# EFCKCC 基督教中國佈道會九龍迦南堂 — 崇拜投影管理系統

## Project Overview
Worship PPT collaboration platform for 基督教中國佈道會九龍迦南堂 (EFCC Kowloon Ka Nam Church).
Solves the "WhatsApp PPT chaos" problem — multiple contributors submit slides via a web portal with deadlines, review workflow, auto-merge, typo detection, and communication threads.

**LIVE**: https://efckcc-worship.web.app
**Firebase**: project ID `efckcc-worship`
**Admin**: aushterryusa@gmail.com

## Tech Stack
- Next.js 14 (App Router, static export)
- TypeScript strict mode
- Tailwind CSS (custom EFCKCC colors: navy #293951, cyan #04aeee)
- Firebase (Auth, Firestore asia-east1, Storage, Hosting)
- PptxGenJS (PPTX generation)
- All UI in Traditional Chinese (繁體中文)

## Key Concepts
- **崇拜安排 (Worship Schedule)**: A Sunday service with assigned roles and deadlines
- **投影片提交 (Submission)**: Slides submitted by a role holder
- **合併 (Merge)**: Auto-combine all approved submissions into final PPT
- **詩歌庫 (Song Library)**: Reusable song lyrics database
- **討論區 (Threads)**: Communication forum for worship preparation

## Roles
- Admin 統籌 — manages everything
- Song Leader 詩歌 — submits song/lyrics slides
- Testimony 見證 — submits testimony slides
- Speaker 講員 — submits sermon slides
- Announcements 報告 — submits announcement slides
- Projectionist 投影 — downloads & projects final PPT

## 6 Tabs
1. **崇拜總覽** `/dashboard` — Overview of upcoming Sundays, progress, alerts
2. **我的提交** `/submit` — Role holders submit slides (upload/song library/text)
3. **審核合併** `/review` — Admin reviews, typo check, approve, merge PPT
4. **詩歌庫** `/songs` — Searchable song database with lyrics slides
5. **討論區** `/threads` — Communication threads for worship planning
6. **管理設定** `/settings` — Deadlines, notifications, members

## Commands
- `npm run dev` — development server
- `npm run build` — production build (static export to `out/`)
- `firebase deploy --only hosting --project efckcc-worship` — deploy

## File Structure
```
src/
  app/
    layout.tsx            # Root layout with AuthProvider
    page.tsx              # Landing → redirect to dashboard or login
    login/page.tsx        # Google sign-in
    dashboard/page.tsx    # 崇拜總覽
    submit/page.tsx       # 我的提交
    review/page.tsx       # 審核合併
    songs/page.tsx        # 詩歌庫
    threads/page.tsx      # 討論區
    settings/page.tsx     # 管理設定
    globals.css           # Tailwind + custom styles
  components/
    layout/
      Header.tsx          # Navy gradient header
      TabNav.tsx          # 6-tab navigation
      AppShell.tsx        # Header + TabNav + content wrapper
    worship/
      ScheduleCard.tsx    # Worship schedule card
      AssignmentItem.tsx  # Role assignment row
      StatusBadge.tsx     # Status indicator
      ProgressBar.tsx     # Submission progress
    threads/
      ThreadCard.tsx      # Thread list item
      ThreadDetail.tsx    # Thread with replies
      CategoryBadge.tsx   # Thread category tag
  hooks/
    useAuth.ts            # Firebase auth hook
  lib/
    firebase.ts           # Firebase config & exports
    auth-context.tsx      # Auth context provider
  types/
    worship.ts            # Worship domain types
    threads.ts            # Thread/reply types
    operations.ts         # Church ops types (future)
```

## Review Loop (Mandatory)
After every code change:
1. `npm run build` — must compile clean (static export)
2. Visual check — open localhost:3000 or deployed site
3. Auth flow — verify login/logout works
4. All 6 tabs — verify navigation and rendering
5. Code review agent — run after significant changes

## Critical Rules
- ALL UI text in Traditional Chinese (繁體中文)
- Immutable patterns only — never mutate state
- Components <200 lines, files <800 lines
- No hardcoded secrets (Firebase config is public by design)
- Mobile-first responsive design
- Gentle UX — encouraging language, no harsh warnings
