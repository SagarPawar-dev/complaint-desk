# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- **Primary — College Students:** Enrolled students reporting campus infrastructure, IT/laboratory equipment, electrical, facilities, or plumbing issues, tracking ticket status through resolution, and receiving notifications when administration updates their complaints.
- **Secondary — Campus Administrators:** Institutional staff triaging incoming grievances, prioritizing tickets, assigning maintenance actions, recording formal remarks on a chronological audit timeline, managing user accounts, and closing verified tickets.

## Product Purpose

Complaint Desk is a centralized college grievance redressal system that replaces lost paperwork, scattered emails, and unrecorded verbal complaints with a structured, auditable ticket lifecycle. Success means every reported campus issue carries a unique sequential reference ID, moves transparently through defined states, and preserves a permanent record of administrative actions and resolutions.

## Positioning

A role-secured, transaction-consistent campus grievance register built on Jakarta EE (Java Servlets / Apache Tomcat 10.1) and PostgreSQL (Supabase), with monotonic non-reusable complaint IDs (`CMP-00001`), server-enforced student/admin isolation, and an immutable chronological activity timeline on every ticket.

## Operating Context

- **Public entry (`index.html`):** Explains the resolution workflow, capabilities, and audit guarantees before sign-in.
- **Authentication (`login.html`):** Role-based portal sign-in using college email and password via `POST api/login` with server-managed `HttpSession` cookies.
- **Student workspace (`student/`):** Dashboard overview, report-complaint form, complaint list, ticket detail and activity timeline, notification stream, and profile settings.
- **Admin workspace (`admin/`):** Global dashboard metrics, master complaints table with search and filters, ticket detail and administrative control panel, user management, alert center, and system settings.
- **Live reference deployment:** `https://college-complaint-desk.onrender.com/index.html` (demo accounts: `student@test.com` / `student123`, `admin@test.com` / `admin123`).

## Capabilities and Constraints

- **Stack (existing codebase):** HTML5, vanilla CSS3 with custom properties, ES6 JavaScript, Java Servlets / JSP / JDBC on Apache Tomcat 10.1 (Jakarta EE), PostgreSQL on Supabase.
- **Database ticket states (exact enum):** `PENDING`, `SUBMITTED`, `IN PROGRESS`, `RESOLVED`, `CLOSED`.
- **Database priority levels (exact enum):** `Low`, `Medium`, `High`, `Urgent`.
- **User roles:** `STUDENT`, `ADMIN` (account statuses: `ACTIVE`, `INACTIVE`).
- **Complaint categories:** Campus IT & Laboratory Equipment, Electrical & Power Systems, Campus Premises & Plumbing, and related facilities categories.
- **Security constraints:** Authentication and role authorization are enforced server-side via Java security filters and `HttpSession`; students cannot call `/admin/*` endpoints or spoof identities. Ticket IDs are generated from `complaint_id_seq` and are never reused after deletion.
- **Existing CSS compatibility:** Other stylesheets (`auth.css`, `dashboard.css`, `landing.css`) and HTML pages consume legacy `--color-*`, `--badge-*`, `--font-sans`, `--radius-*`, and `--shadow-*` custom properties until individual pages are migrated.

## Brand Commitments

- **Product name:** Complaint Desk (College Grievance Management System).
- **Voice & tone:** Official, calm, transparent, institutional — plain, clear language suited to a university registrar or ombudsman office, free of hype or exaggerated marketing claims.
- **Visual shell preference (confirmed):** Single light theme paired with a dark authoritative navigation sidebar.

## Evidence on Hand

- Real database schema: `CollegeComplaintSystemJava/database/schema.sql`.
- Real application pages across `index.html`, `login.html`, `student/*`, and `admin/*`.
- Real demo seed records in `schema.sql`: student `Om Sharma` (`student@test.com`), administrator `System Administrator` (`admin@test.com`).
- **Absences not to fabricate:** No verified live resolution-time SLAs, complaint-count benchmarks, university seal/logo artwork, or student testimonials exist in the repository; do not invent commercial stats, quotes, or institutional endorsements.

## Product Principles

1. **Clarity over ornament:** Ticket IDs, lifecycle state, priority, location, and latest audit remark must be scannable in seconds on both desktop tables and mobile screens.
2. **Semantic honesty:** Status and priority signals must stay distinct and truthful across every page (for example, `PENDING` vs `SUBMITTED`, and `RESOLVED` vs `CLOSED` never conflate visually).
3. **Permanent accountability:** Every administrative action reads like an official ledger entry with actor identity, role, timestamp, and remark.
4. **Role clarity without clutter:** Student and administrator workspaces share one coherent system while keeping each role's actions focused and unmistakable.
5. **Accessible by default:** Every campus user — including users with low vision or keyboard-only navigation — must be able to read, file, and track grievances comfortably.

## Accessibility & Inclusion

- **Target standard (confirmed):** WCAG 2.1 AA minimum (4.5:1 text contrast, 3:1 large text and UI control boundaries, visible keyboard focus indicators, 44x44px minimum touch targets on interactive controls, and full `prefers-reduced-motion` support).
- **Non-color cues:** Status and priority indicators pair clear text labels (and optional leading icons/dots) with color so meaning never relies on hue alone.
