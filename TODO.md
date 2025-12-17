## Mitigation Lead Tracker CRM – Dev – Actionable TODO

### Context

- **Project**: Mitigation Lead Tracker CRM (field-focused PWA CRM for mitigation/restoration leads)
- **Timeline**: 14 weeks to production-ready MVP
- **Tech Stack**: React/Next.js 14+ + TypeScript + Supabase + Vercel + Twilio
- **Architecture**: PWA (offline-capable) with mobile-first UX
- **Team Size**: <10 internal users, no role-based permissions (audit trail only)

---

### Phase 1 – Core Foundation (Weeks 1–2)

#### 1.1 Project Setup & Infrastructure

- [ ] Initialize Next.js 14+ project with TypeScript
- [ ] Set up Vercel project and connect GitHub repo
- [ ] Configure Supabase project
- [ ] Set up environment variables (`.env.local`)
- [ ] Install core dependencies (Tailwind, shadcn/ui, React Query)
- [ ] Configure ESLint + Prettier
- [ ] Set up Git workflow (`main`/`dev` branches)

#### 1.2 Database Schema Design (Supabase)

- [ ] Create `users` table
- [ ] Create `leads` table
- [ ] Create `lead_sources` table
- [ ] Create `lead_activities` table
- [ ] Create `tasks` table
- [ ] Create `change_history` table
- [ ] Create `saved_filters` table
- [ ] Set up database indexes for performance-critical queries
- [ ] Configure Row Level Security (RLS) policies for all tables

#### 1.3 Authentication System

- [ ] Set up Supabase Auth with email/password
- [ ] Create login page
- [ ] Create signup page (admin invite-only)
- [ ] Implement password reset flow
- [ ] Create auth context/provider
- [ ] Set up protected route middleware
- [ ] Add session persistence suitable for PWA (e.g., refresh tokens, local storage strategy)

#### 1.4 UI Framework & Layout

- [ ] Install and configure shadcn/ui components
- [ ] Create base layout component (header, sidebar, main content)
- [ ] Design navigation structure (desktop + mobile)
- [ ] Create mobile navigation (bottom nav bar)
- [ ] Set up color scheme and CSS variables (light/dark-ready)
- [ ] Create loading states/skeletons for core views
- [ ] Create error boundary components
- [ ] Define responsive breakpoints (mobile-first)

---

### Phase 2 – Lead Management Core (Weeks 3–4)

#### 2.1 Lead Table View

- [ ] Create leads table component
- [ ] Implement quick status dropdown on each row
- [ ] Add row click handler (opens lead detail view)
- [ ] Create empty state (no leads yet)
- [ ] Add bulk selection checkboxes
- [ ] Implement loading states for table
- [ ] Add responsive mobile card view (fallback for small screens)

#### 2.2 Lead Detail View

- [ ] Create slide-over/modal component for lead detail
- [ ] Design contact information section
- [ ] Design job details section
- [ ] Create status & assignment section
- [ ] Build activity timeline component (embedded)
- [ ] Add quick action buttons (e.g., call, SMS, new task)
- [ ] Implement debounced auto-save for changes
- [ ] Add change history viewer (audit trail) backed by `change_history`

#### 2.3 Quick Lead Entry

- [ ] Create "New Lead" button (floating action button on mobile)
- [ ] Build standard entry form for new leads
- [ ] Create "smart paste" feature for quick lead entry from clipboard text
- [ ] Add form validation (required fields, phone/email validation, etc.)
- [ ] Implement success/error notifications
- [ ] Clear form after successful submission

#### 2.4 Lead Status Management

- [ ] Define status enum in database (e.g., New, Contacted, Inspection, Estimate, Won, Lost, Archived)
- [ ] Create status badge component (color-coded)
- [ ] Implement status change logic with proper events/audit logging
- [ ] Add optional "reason" field for Won/Lost transitions
- [ ] Create status change confirmation UX for Won/Lost

---

### Phase 3 – Communication & Activity Tracking (Weeks 5–6)

#### 3.1 Activity Logging System

- [ ] Create activity entry modal component
- [ ] Build activity type selector (call, SMS, email, note, etc.)
- [ ] Design type-specific input fields per activity type
- [ ] Add timestamp editor (default to "now", editable)
- [ ] Implement tag support (e.g., `#roof`, `#water` in content)
- [ ] Create activity save/cancel actions
- [ ] Build activity edit/delete functionality (24-hour edit window)
- [ ] Add user attribution (auto-filled, non-editable)

#### 3.2 SMS Integration (Twilio)

- [ ] Set up Twilio account and obtain credentials
- [ ] Store Twilio credentials securely in Supabase secrets or environment variables
- [ ] Create API route for sending SMS (`/api/sms/send`)
- [ ] Build SMS modal component (from lead detail + quick actions)
- [ ] Create SMS templates (e.g., intro, follow-up, appointment confirmation)
- [ ] Implement SMS send functionality via Twilio API
- [ ] Add SMS send history entries to activity timeline
- [ ] Implement rate limiting / safeguards to prevent spam and cost overrun
- [ ] Create SMS template management UI (settings page)

> Future enhancement from Notion "Future Implementations" page:
> - [ ] Support two-way SMS conversations (client replies appear in CRM and activity feed)

#### 3.3 Communication Timeline

- [ ] Build unified activity feed component (calls, SMS, tasks, notes, status changes)
- [ ] Add activity type filter dropdown
- [ ] Implement expandable entries (collapsed by default; expand to see full content)
- [ ] Add content search within timeline
- [ ] Create export timeline feature (CSV/PDF)
- [ ] Add infinite scroll / "load more" for long timelines
- [ ] Show "edited" indicator for edited activities

---

### Phase 4 – Task & Follow-up Management (Week 7)

#### 4.1 Task System

- [ ] Create task creation modal (from lead detail + global)
- [ ] Build task list component (per-lead and global views)
- [ ] Implement task views (e.g., My Tasks, Overdue, Today, Upcoming)
- [ ] Create task detail modal
- [ ] Add task quick actions (Complete, Snooze, Reassign)

#### 4.2 Dashboard Overdue Section

- [ ] Create "Overdue Follow-ups" card on dashboard
- [ ] Display overdue tasks with red highlighting
- [ ] Sort by: days overdue (desc), then priority, then estimated value
- [ ] Show task count badge
- [ ] Add quick actions: Complete, Snooze, Open Lead
- [ ] Make each overdue task clickable to open lead detail view
- [ ] Add "View All Overdue" link to task page

#### 4.3 Task Notifications

- [ ] Implement in-app notification system (dropdown + toasts)
- [ ] Create notification types (task due, task overdue, new assignment, etc.)
- [ ] Build SMS reminder feature for tasks (optional per-task)
- [ ] Create daily digest SMS summary for upcoming/overdue tasks
- [ ] Set up cron job (or scheduled function) for notification processing

---

### Phase 5 – Search, Filter & Saved Views (Week 8)

#### 5.1 Advanced Search

- [ ] Create search bar component above leads table
- [ ] Implement text search on leads (name, address, notes, etc.)
- [ ] Add activity content search (search activities tied to leads)
- [ ] Show search results counter ("Showing X of Y leads")
- [ ] Add clear search button

#### 5.2 Filter System

- [ ] Build filter panel (collapsible sidebar or modal)
- [ ] Create status filter
- [ ] Create damage type filter
- [ ] Create urgency level filter
- [ ] Create job size filter
- [ ] Create lead source filter
- [ ] Create "assigned to" filter
- [ ] Create date range filters
- [ ] Add toggle filters for flags (e.g., Has Tasks, Hot Lead, Unread SMS)
- [ ] Implement filter logic on leads query (server-side where possible)
- [ ] Create "Clear All Filters" button
- [ ] Show active filter count badge

#### 5.3 Saved Filter Views

- [ ] Create preset views (hardcoded) for common cases (e.g., Hot Leads, New Today)
- [ ] Build saved view selector (tabs or dropdown)
- [ ] Implement custom view creation backed by `saved_filters`
- [ ] Create view management UI (rename, delete, set default)
- [ ] Load default view on page mount
- [ ] Add view identifier to URL (e.g., `/leads?view=hot-leads`)

#### 5.4 Quick Filter Buttons

- [ ] Create quick filter bar above table
- [ ] Add status pill buttons for single-click filters
- [ ] Add quick action buttons (e.g., "My Leads", "Unassigned")
- [ ] Make quick filters compatible with advanced filters (combine conditions)
- [ ] Add global "Clear All" quick filters button

---

### Phase 6 – Dashboard & Analytics (Weeks 9–10)

#### 6.1 Dashboard Layout

- [ ] Design dashboard grid layout (responsive)
- [ ] Create "Leads Needing Follow-up" card
- [ ] Create "Unassigned Leads" card
- [ ] Create "Active Jobs" card
- [ ] Create "Today's Tasks" card
- [ ] Build status overview section (per-status counts)
- [ ] Create quick stats row (high-level KPIs)
- [ ] Add refresh button (reload dashboard data)
- [ ] Implement real-time updates for key metrics (Supabase Realtime)

#### 6.2 Analytics Page – Structure

- [ ] Create analytics page route (`/analytics`)
- [ ] Design analytics layout (hero metrics + detailed charts)
- [ ] Add date range selector component
- [ ] Implement presets: This Week, This Month, Last Month, This Quarter, This Year, Custom Range
- [ ] Support custom date range (from/to pickers)
- [ ] Add "Compare to Previous Period" toggle
- [ ] Add "Apply" button for filters
- [ ] Add "Export Dashboard to PDF" button
- [ ] Add "Export Data to CSV" button

#### 6.2 Analytics – Time Tracking Metrics

- [ ] Create "Lead Entry → First Contact" metric card
- [ ] Show average time (hours/minutes)
- [ ] Add trend indicator vs previous period
- [ ] Implement line graph over time (daily/weekly/monthly based on range)
- [ ] Show breakdown by lead source (table under graph)
- [ ] Add goal indicator line (e.g., <2 hrs green, >4 hrs red)
- [ ] Add hover tooltips on graph points
- [ ] Create "Average Time in Each Status" chart
- [ ] Use horizontal bar chart with status names and average days
- [ ] Color code bars (fast = green, slow = red)
- [ ] Add comparison bars (current vs previous period)
- [ ] Make bars clickable to show leads in that status
- [ ] Add bottleneck alert (flag statuses with >2× average time)
- [ ] Create "Lead Entry → Assignment" metric card
- [ ] Show average time in hours
- [ ] Add trend line graph over time
- [ ] Alert if average increases week-over-week
- [ ] Show breakdown by lead source

#### 6.2 Analytics – Conversion Metrics

- [ ] Create "Win/Loss Ratio" card
- [ ] Show large percentage gauge (Won / (Won + Lost))
- [ ] Display total Won and total Lost counts
- [ ] Add monthly trend line graph
- [ ] Show comparison to previous period (% change)
- [ ] Create "Lead Source Effectiveness" table  
  - [ ] Columns: Source | Total Leads | Win Rate % | Avg Est. Value | Avg Time to Close (days)  
  - [ ] Make table sortable by any column  
  - [ ] Highlight best source in green  
  - [ ] Add visual ranking (e.g., star icons or bar charts in cells)  
  - [ ] Support date range filters  
  - [ ] Add "Export to CSV" button  
- [ ] Create "Conversion Rates by Status" funnel  
  - [ ] Funnel visualization (wide → narrow) with each stage's count and %  
  - [ ] Show drop-off rates; highlight >50% drop in red  
  - [ ] Make each stage clickable to show leads in that status  
  - [ ] Add comparison mode overlay for previous period  

#### 6.2 Analytics – Additional Analytics

- [ ] Create "Leads by Damage Type" pie chart (interactive, hover + filter-on-click)
- [ ] Create "Leads by Priority Level" stacked bar chart over time
- [ ] Create "Response Time Distribution" histogram with time buckets
- [ ] Show median response time line on histogram
- [ ] Create "Win/Loss Reasons" chart (if reasons tracked)
- [ ] Create "Monthly Lead Volume" line graph (Total, Won, Lost)

#### 6.2 Analytics – Implementation

- [ ] Create analytics API routes:
  - [ ] `/api/analytics/time-to-contact`
  - [ ] `/api/analytics/time-in-status`
  - [ ] `/api/analytics/conversion-rates`
  - [ ] `/api/analytics/lead-source-effectiveness`
  - [ ] `/api/analytics/funnel`
- [ ] Use database-level aggregations (SQL) instead of JS-only aggregation
- [ ] Add caching layer for analytics responses (e.g., 15-minute cache)
- [ ] Add loading skeletons for all charts
- [ ] Handle empty states (no data for selected period)

---

### Phase 7 – Calendar Integration (Week 11)

#### 7.1 Google Calendar Integration

- [ ] Set up Google Cloud project
- [ ] Enable Google Calendar API
- [ ] Create OAuth 2.0 credentials (Client ID + Secret)
- [ ] Configure authorized redirect URIs
- [ ] Store credentials in environment variables
- [ ] Create API route for OAuth flow (`/api/calendar/google/auth`)
- [ ] Build Google Calendar connection UI in Settings

> Note: Additional Outlook integration and deeper PWA/offline polish can be tracked in Notion and added here later as needed.

---

### Working Notes

- **Source of truth**: This file mirrors the Notion page `# Mitigation Lead Tracker CRM - Dev` and the `Future Implementations` page at a high level for local development.
- **Usage**: Work top-down by phase; keep this file updated as tasks are completed or re-scoped, and cross-check with Notion for any new requirements.

