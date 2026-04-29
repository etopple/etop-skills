---
name: service-manager
description: >
  Daily / weekly / monthly / quarterly operating cadence for running an MSP service
  desk as a non-technical operator. Each block has a time budget and a specific
  outcome. Trigger when the user wants to set up service-manager rhythm, audit a
  service desk's health, or hand a CFO/Integrator-style operator a runnable playbook
  for managing tickets, schedule, time, and SLA without needing technical depth.
---

# Service Manager Playbook

> **Your operating cadence.** This is a service-manager rhythm for a non-technical operator (often a CFO, Integrator, or operations lead). Following it means nothing falls through the cracks — and you don't need a senior tech in the routine. Each block has a time budget (most items are 10–30 min) and a specific outcome.

Adapted from the Pax8 service-management coaching curriculum.

---

## Daily (≈ 60 min total, typically AM block)

### 7:00 — Review yesterday's time entries (15 min)
**Goal:** Spot-check that every tech hit their 8-hour floor and that time landed in the right buckets.

**Look at:**
- Hours by Member by Work Type (yesterday) — is everyone at 8+ hours?
- Time Detail for yesterday — notes make sense? Agreement fields correct? Any obvious errors?

**Red flags:**
- Tech under 8 hours without PTO/vacation explanation
- High Payroll Wrap (> 1 hr) = untracked time
- Time against wrong agreement = invoice problem downstream

**If something's off:** route to the tech (Tier 2 escalation).

---

### 7:15 — SLA scan (10 min)
**Goal:** Anything currently breaching or about to.

**Look at:** SLA by Priority report, past 7 days.

**Red flags:**
- Any P1 open or recent P1 misses
- Triage board > 0 right now
- P2 scheduled-plan breach

**If something's off:** P1 miss → owner (Tier 4). Triage > 0 → dispatcher (Tier 2).

---

### 7:30 — Dashboard / "Manage to Zero" check (10 min)
**Goal:** Visual check of the operational health gauges.

**Gauges that should be ZERO:**
- Time Entry / Documentation Needed
- Tickets in "In Progress" > 1 hr with no entry
- Unassigned support tickets
- Tickets not acknowledged (for today)
- Needs Attention view
- Payroll Wrap > 1 hr (per tech yesterday)

**Gauges that are INFORMATIONAL (not zero):**
- Total time entered yesterday (should be 8 × # engineers)
- Tickets In Progress (should be 1 per tech, no more)
- Utilization (trend over month)
- Net CSAT score (trend)

**Red flags:** work the non-zero gauges down.

---

### 7:45 — Schedule review (15 min)
**Goal:** Confirm today's schedule makes sense before the day gets going.

**Look at:**
- Dispatch portal — today and tomorrow
- Are there 2–3 hour gaps that shouldn't be there? (Helpdesk can have light AM to absorb incoming; other boards shouldn't.)
- Is the morning buffer (~90 min) still there?
- Any carry-overs from yesterday moved to the morning?
- Any project-board work scheduled?

**Red flags:**
- Unscheduled tech with no onsites planned
- Too-full calendar (no buffer for P1 if it comes in)
- Orphan tickets (no resource assigned)

**If something's off:** route to dispatcher (Tier 2).

---

### 8:30 — Morning Huddle (10 min max)
**Agenda (tight — 10 min, not 30):**
1. **Tickets:** open count by board; opened/closed yesterday; open P1s and plan
2. **Hours:** hours entered by tech yesterday — any outliers?
3. **Today:** onsites, projects open or recently closed
4. **Best practice nugget (1 min):** something process-related — small reminder, not a lecture

---

### 4:30 — End-of-day close-out (10 min)
**Goal:** Make sure tomorrow starts clean.

**Look at:**
- Tech calendars vs. time entries — roughly aligned?
- Next day's schedule — makes sense? Vacation accounted for?
- Any Time Entry / Documentation Needed for the day being resolved before EOD?
- Anything in Needs Attention view that needs to clear before dispatcher leaves

**Red flags:**
- Tomorrow's tickets not yet acknowledged by assigned techs
- Any tickets in "In Progress" going into the evening without a clear reason

**If something's off:** fix it with the dispatcher or tech now — don't let it roll overnight.

---

## Weekly (≈ 2 hrs, typically Friday)

### Timesheet approval (45 min)
- Review each tech's weekly time
- Accept/reject entries that are wrong (billable vs. no-charge, wrong agreement, wrong work type)
- Approve at the tech level
- Handle any Time Entry / Documentation Needed holdouts

---

### Tickets over budget review (15 min)
- Pull the weekly over-budget list
- Categorize: (a) wrong budget for this type, (b) tech needs coaching, (c) scope changed
- For (a): update your service-types-and-budget-hours reference
- For (b): coaching note for that tech
- For (c): process gap — dispatch should have caught it; reinforce

---

### Weekly Huddle (20 min max)
**Agenda:**
1. **Recap last week:** tickets opened/closed, hours entered, SLA performance
2. **This week:** open P1s and resolution plan, major client issues, onsites, projects
3. **Best practice (1 min)**

---

### Monthly recurring proactive check (15 min)
- Monthly proactive tickets (patches, cleanups, reviews) — all scheduled? Moving forward? Any in limbo?

---

## Biweekly (≈ 30 min)

### Most-common ticket types review
- Pull Type / SubType / Item frequency report
- Identify top 3 → are these candidates for automation, client training, or process improvement?
- Flag one for automation if it's high-volume and low-skill

---

### Re-opened tickets review
- Pull re-opened tickets (actual rework, not courtesy replies)
- Pattern: by tech? by Type/Subtype? by client?
- Individual pattern → senior tech for technical coaching (Tier 3)
- Systemic pattern → owner (Tier 4)

---

## Monthly (≈ 2 hrs)

### Client Satisfaction (CSAT) trend
- Pull monthly CSAT
- Trending up / flat / down?
- Any Neutral or Negative — root cause?
- Trend down → owner conversation

---

### Agreement profitability review
- Efficiency by Agreement report (MSPCFO or equivalent)
- Low-margin clients: identify, flag for AM review
- Seasonal patterns: low months, high months

---

### Tickets per endpoint ratio
- Formula: total tickets / managed endpoints
- Target: < 0.25/month
- Trending up → client environment aging (vCIO conversation) OR RMM tuning needed

---

### Monthly Huddle / Ops review
- Share KPI dashboard with team
- One improvement for next month
- One thing we did well

---

## Quarterly (≈ 4 hrs)

- **Employee one-on-ones** — all techs. Career growth, certifications, feedback both ways.
- **Employee goal setting** — quarterly objectives.
- **Agreement true-up** — account reviews.
- **Financial metrics review** — with the owner.
- **Process documentation review** — is your runbook still accurate?

---

## The Service Manager's core question

At every interval above, the test is:
> *"Am I making decisions based on patterns, or reacting to individual noise?"*

Daily checks catch individual noise. Weekly catches coaching opportunities. Monthly catches process issues. Quarterly catches strategy issues.

If you find yourself reacting to individual tickets multiple times a day, that's a sign the dispatcher or a tech needs coaching on self-correcting — not a sign you need to work harder.

---

## Role anchor

The Service Manager's primary responsibilities:

- Manage service-delivery team daily activities and dispatch
- Drive problem investigations and resolution
- Active role in daily management of all service calls
- Ensure SLA quality and profitability
- Review and approve timesheets weekly
- Monthly ticket trend analysis

This skill operationalizes that role for a non-technical operator. The cadence is the job.
