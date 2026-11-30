# Aleris Product Design Guide — Panscan

A feature and pattern guide for panscan: the pan-Scandinavian health platform serving patients, clinical staff, and administrators through a 3-app monorepo. Less about visual design (see crossborder-ablation guidelines for the shared Aleris design system), more about architecture decisions, data patterns, and product thinking.

---

## 1. What Panscan Is

A digital health platform where patients browse health test packages, book appointments, view biomarker results, and chat with an AI advisor (Emma) — while clinical staff manage patient records, review results, and write SOAP notes — and administrators configure products, staff, schedules, and clinics across Scandinavia.

**Users:**
- **Patients** — Health-conscious individuals buying preventive health tests (blood panels, DEXA scans, executive checkups)
- **Clinical staff** — Doctors, nurses, dietitians, physiotherapists, psychologists, lab technicians
- **Administrators** — Product managers, clinic directors, staff managers

**Geography:** Sweden, Norway, Denmark — multi-currency (SEK, NOK, DKK), 4 languages (sv, en, no, da), 5+ clinics.

**Key insight:** Health tests are the seed use case because they demonstrate all three delivery modes (physical visits, video consultations, AI support). The architecture is specialty-agnostic — works equally for ophthalmology, psychology, plastic surgery.

---

## 2. Why Three Apps

The monorepo contains three separate Next.js apps, not one app with role-based views. This is a deliberate data isolation decision:

| App | Port | Sees | Never sees |
|-----|------|------|------------|
| Patient | 3000 | Own records, packages, bookings | Other patients, staff data, business config |
| Clinical | 3001 | All patient clinical data, schedules | Business pricing, admin config, raw PII |
| Admin | 3002 | Products, staff, clinics, pricing | Patient health data, clinical notes |

**Why not role-based routing in one app?**
- A clinical app that *could* render admin pages is a security surface. Separate apps mean the admin bundle never ships to clinical users.
- Deployment independence — push a clinical fix without touching patient or admin.
- Cognitive clarity — each app has a clear audience and vocabulary.

**Shared packages** (in `packages/`):
- `ui` — Aleris component library (Button, Card, Input, Badge, Logo)
- `db` — Supabase clients and TypeScript types
- `auth` — Session management and permission guards
- `i18n` — Translation files and next-intl setup
- `ai` — Emma integration (planned)

---

## 3. The Split-Identity PII Model

The most important architectural decision in panscan. Two separate data zones with a tightly controlled bridge:

```
Identity Vault (PII)              Clinical CDR (Safe)
┌─────────────────────┐           ┌─────────────────────┐
│ patient_identities   │           │ clinical_subjects    │
│  • firstName         │           │  • birth_year        │
│  • lastName          │           │  • gender            │
│  • personalNumber    │           │  • country           │
│  • email (encrypted) │           │  (no name, no ID)    │
│  • phone (encrypted) │           │                      │
│  • address           │           │ obs_blood_panel      │
│                      │           │ obs_dexa             │
│  identity_id ◄───────┼── link ──┼─► clinical_id        │
└─────────────────────┘           │ eval_clinical_notes  │
                                  │ ai_insights          │
                                  └─────────────────────┘
```

**Rules:**
- **Emma (AI) only accesses the Clinical CDR.** She sees age, gender, and lab values — never names, personal numbers, or contact details.
- **PII is encrypted at rest** (AES-256-GCM). Lookup uses a blind index (HMAC-SHA256 hash of personal number).
- **The link table (`identity_clinical_link`) is the crown jewel.** Heavily protected by RLS. Only the identity service role can read it.
- **Consents table is append-only.** GDPR audit trail — who consented to what, when.

**Why this matters:**
- If the clinical database leaks, attackers get anonymous lab values — useless without the identity link.
- AI can analyze health data safely — no PII in prompts, no PII in logs.
- GDPR compliance is structural, not just policy.

---

## 4. Patient App — Features & Patterns

### 4.1 Package Browsing
- 7 health test packages (blood panels, DEXA, hormones, executive checkup)
- Filterable by category
- Each package shows: description, included tests, preparation instructions, price (per-country)
- "Popular" badge for best-sellers

### 4.2 Booking Flow
Three-step progressive flow:
1. **Select clinic** — 4–5 clinics, each with address and available services
2. **Select date** — Next 14 days, weekends disabled
3. **Select time** — Available slots (08:00–11:00, 14:00–16:00 range)
4. **Confirmation** — Success screen with all details, auto-redirect to dashboard

**Pattern:** Each step reveals only after the previous is complete. No calendar widget with 6 months of dates — just the next two weeks.

### 4.3 Results & Biomarkers
- List view: test type, date, status (Ready/Pending), summary
- Detail view (planned): individual markers with reference ranges, flags (normal/low/high/critical), trend charts
- Icons distinguish test types (blood vs. DEXA vs. hormones)

**Data model for results:**
```
obs_blood_panel: test_code, value, unit, reference_low, reference_high, flag
obs_dexa: body_fat_%, lean_mass_kg, bone_density, t_score, z_score
obs_vitals: blood_pressure, heart_rate, temperature
```

### 4.4 Emma AI Advisor
- Context-aware chat (knows patient's test results, phase in care)
- Suggestion chips: "Explain results", "Lifestyle advice", "Next steps"
- Never sees PII — works from deidentified clinical data only
- Clinical staff reviews AI insights before they reach the patient (approval workflow)

### 4.5 Dashboard
- Greeting with name
- Upcoming appointments (with time, clinic, type)
- Recent results (clickable to detail)
- Quick actions: Chat Emma, Browse packages, My profile

---

## 5. Clinical App — Features & Patterns

### 5.1 Dashboard
- Today's schedule (appointments with status: Waiting/Scheduled/In Progress)
- Pending results review queue (prioritized)
- AI insights queue (Emma's analyses awaiting doctor approval)
- Quick actions: Patient list, Results review, Appointments

### 5.2 Patient Management
- Searchable patient table (name, age, last visit, status)
- Patient detail with tabs: overview, appointments, results, clinical notes
- Contact info masked by default (email: `a***@***.se`) — explicit decrypt logged

### 5.3 Clinical Notes (SOAP)
Structured note format:
- **S**ubjective — Patient's complaint in their words
- **O**bjective — Measurements, observations, test results
- **A**ssessment — Clinical interpretation
- **P**lan — Next steps, follow-ups, prescriptions

### 5.4 AI Insight Approval
Emma generates health insights from patient data. Clinical workflow:
1. Emma analyzes → creates draft insight with severity level
2. Doctor reviews → approves, modifies, or rejects
3. Approved insights surface to patient

**Why approval?** AI in healthcare needs a human in the loop. Emma assists — she doesn't decide.

---

## 6. Admin App — Features & Patterns

### 6.1 Product Management
- Table of all health packages: name, category, price, duration, order count, status
- Category filters (Blood Panels, DEXA, Hormone, etc.)
- KPI summary: total products, published count, total orders
- Edit/create/archive products
- Multi-country pricing (SEK, NOK, DKK per service)

### 6.2 People Management
- Staff roster with roles, skills, and certifications
- Skill expiration tracking (e.g., phlebotomy cert expires 2026-08-15)
- Availability management (day/time blocks)

### 6.3 Clinic Management
- 5 Scandinavian locations (Stockholm, Gothenburg, Malmö, Oslo, Copenhagen)
- Services available per clinic
- Operating hours, contact details

### 6.4 Schedule Management
- Staff availability by clinic and day
- Time slot generation and management

---

## 7. Permission Model

Role-based access with granular guards:

| Permission | Roles |
|------------|-------|
| View patients | All clinical staff |
| Write clinical notes | Doctor, Nurse, Psychologist |
| Review results | All clinical staff |
| Approve AI insights | Doctor only |
| Configure lab tests | Doctor, Lab technician |
| Manage products | Business dev, Clinic director |
| Manage staff | Staff manager, Clinic director |

**Key principle:** Permissions are role-based, not nationality-based. A Danish doctor and a Swedish doctor have identical access. (Same principle as crossborder-ablation.)

---

## 8. Patterns Worth Reusing

### 8.1 Monorepo with Data Isolation
When different user types should never see each other's data, separate apps > role-based views. Share UI and utilities through packages, not through runtime access control.

### 8.2 Split-Identity for AI Safety
If AI processes health data, deidentify it structurally (separate tables, separate database roles) — not just by policy. The AI client literally cannot query PII tables.

### 8.3 Approval Workflow for AI Outputs
AI generates → human reviews → patient sees. Never ship AI health insights directly to patients without clinical approval.

### 8.4 Progressive Booking
Break booking into discrete steps (clinic → date → time → confirm). Each step reveals only after the previous is complete. Prevents choice paralysis.

### 8.5 Skill-Based Assignment
Staff have skills with expiration dates. Services require skill subsets. The system enforces: only qualified staff appear for bookable services.

### 8.6 Biomarker Flagging
Store reference ranges with every observation. Compute flags (normal/low/high/critical) at storage time, not display time. Display uses traffic-light colors.

### 8.7 SOAP Notes as Structured Data
Don't store clinical notes as free text blobs. SOAP format (Subjective, Objective, Assessment, Plan) enables search, audit, and AI analysis.

### 8.8 Demo Mode That Actually Works
Hardcoded demo data with realistic patients (Anna Andersson, Erik Svensson, Ole Hansen, Mette Nielsen) lets the app run without any backend. Mock auth accepts any 10-digit number. This is invaluable for stakeholder demos.

---

## 9. Data Architecture Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| 3 apps, not 1 | Turborepo monorepo | Data isolation by deployment boundary |
| PII separation | Identity vault + Clinical CDR | AI safety, GDPR by architecture |
| PII encryption | AES-256-GCM + blind index | Breach-resistant, still searchable |
| Clinical data | OpenEHR-inspired compositions | Standards-based, extensible |
| Multi-country pricing | Per-service per-country | SEK/NOK/DKK without currency conversion |
| Staff skills | Skill table + expiration dates | Certification compliance |
| AI access | Clinical-only DB role | Structural deidentification |
| Audit | Append-only consents table | GDPR right to be informed |

---

## 10. What's Specialty-Agnostic

The architecture handles any medical specialty, not just health tests:

- **Services table** supports any offering (blood panel, botox, CBT session, eye exam)
- **Skills table** maps to any competency (phlebotomy, CBT therapy, refractive surgery)
- **Observation tables** can extend to any measurement type (add `obs_vision`, `obs_psych_score`)
- **Booking flow** works for physical visits, video consultations, or hybrid
- **Emma** adapts to specialty context (different system prompts per specialty)

**Adding a new specialty** requires:
1. New service entries (admin)
2. New skill definitions (admin)
3. New observation table if needed (migration)
4. New Emma context (system prompt)
5. No app code changes

---

*Document based on panscan architecture (Feb 2026). Focuses on features, data patterns, and product decisions. For visual design guidelines, see the crossborder-ablation design guide.*
