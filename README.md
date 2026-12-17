# Prime Gate School Portal

School management system for Prime Gate School (Nursery, Primary and Secondary), Nigeria.

This repository currently holds the **UI design phase**: screen designs for all six portals and a first interactive React prototype. No application code, database or server code exists yet.

## What's here

```
design/screens/               147 screen designs (desktop + phone) and canvas.json
prototypes/admin-dashboard/   Interactive React prototype of the School Admin dashboard
prototypes/teacher-dashboard/ Interactive React prototype of the Teacher dashboard
prototypes/student-dashboard/ Interactive React prototype of the Student dashboard
prototypes/accountant-dashboard/ Interactive React prototype of the Accountant dashboard
prototypes/parent-dashboard/ Interactive React prototype of the Parent dashboard
```

### Screen designs (`design/screens/`)

- One `.dc.html` file per screen. `…Mobile.dc.html` / `…More.dc.html` files are phone screens (390 × 844); the rest are desktop (1440 wide).
- `canvas.json` is the board layout (position, size and title of every screen) used by the design canvas.
- The files were made in a design-canvas tool. They load a `support.js` runtime from that tool, so opening one directly in a browser shows the layout but not every canvas feature. Treat them as the visual reference for building the real pages.
- All names, figures and dates in the designs are **sample data**.

Portals covered: Super Administrator, School Administrator, Accountant, Teacher, Student, Parent/Guardian, plus sign-in.

### React prototype (`prototypes/admin-dashboard/`)

Open `index.html` in a browser (it loads React 18.3.1, Framer Motion 11.11.17, htm and Lenis from a CDN). It demonstrates:

- smooth scrolling, a scroll progress bar and section-aware sidebar
- motion: staggered card entrance, hover lift and glow, count-up numbers, animated ring, bars and lists
- live state: Nursery / Primary / Secondary switch, approvals with undo, announcement composer, search, notifications

It uses sample data only. The real build will move these components into the Next.js app.

## Design direction

- Subtle glassmorphism + bento grid, "Misty Sage" look
- Palette (Modern Institutional): sage `#5E8B7E`, primary `#4A7366`, slate `#2F3E46`, mist `#A7C7E7`, rose `#E8AEB7`, amber `#F2D7A6`, error `#8F3A41`
- Fonts: Inter (headings), DM Sans (body); Lucide-style icons
- Light and dark mode; colours must stay in theme tokens, not hard-coded per component

## Approved stack (for the build phase)

| Part | Technology |
|---|---|
| Web app | Next.js, React, TypeScript on Vercel |
| Mobile apps | Flutter / Dart |
| Database and auth | Supabase (PostgreSQL, Supabase Auth, RLS) |
| School file storage | Ubuntu server with a FastAPI file service in Docker, Nginx, Cockpit |
| Source control | GitHub |

School photos and documents are stored on the school's own server, not in Supabase Storage. Supabase keeps only the file records.

## Decisions made during design

- **Database access is Super Admin only.** Data imports and migration, backups, restores and direct database connections belong to the Super Administrator portal. The School Admin has none of these. In the design, one Super Admin runs an import and a second approves it (to be confirmed).
- **School fees** are set and published by the School Admin. Accountants and parents can view fees but not change them; invoices already sent never change.
- **Payments** count only when verified server-side (signed provider message or matched bank statement). Financial records are never deleted; corrections are separate reversal lines.
- **Practice (mock) exams** are taken on a computer only, not on the phone.

## Open items (to settle when the build starts)

- Payment provider (Paystack / Flutterwave) not chosen; some finance screens still show card payments.
- SMS / WhatsApp provider not chosen.
- Placeholder policies to confirm: second-term dates, session time-outs, password rules, leave allowances, hardship-discount rules.
- Background image is a placeholder.
