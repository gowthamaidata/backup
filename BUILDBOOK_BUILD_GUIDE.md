# BuildBook — Complete Build Guide & Specification

> **What this document is:** a single, self-contained blueprint for building **BuildBook**, a web app that lets a small civil-engineering contractor manage the *money* across several parallel construction projects — budgets, expenses, materials, money received, and pending dues.
>
> **Who this is for:** an AI coding assistant (Claude) on the builder's machine. Read this top to bottom, then build in the order given in **§12 Build Steps**. Everything you need — features, data model, database schema, screen specs, formulas, and setup commands — is in here. You do not need any external conversation or context.

---

## 1. Product Overview

**Problem.** A civil-engineering contractor runs 4–5 projects at the same time. He is losing track of money: how much he budgeted per project, how much he has spent, what he bought, how much the owner has paid him, and how much he still owes suppliers and labour. His records are messy.

**Goal.** Give him one clean web app that answers, at a glance, for every project:
1. **How much budget is left?**
2. **How much cash is in hand?** (received − paid out)
3. **What's my expected profit?**
4. **Who do I owe, and how much is the owner still to pay me?**

**Design pillars (do not violate these):**
- **Clarity first.** The home screen shows the answers above for all projects in one glance. No hunting through menus.
- **Speed always.** Adding an expense must take **under 15 seconds**: big inputs, sensible defaults (date = today), autofill of recent vendors/categories, optional bill photo. If entry is slow, the app dies.
- **Trust / role separation.** The Owner sees all money and profit. Supervisors only see the projects assigned to them and **never** see budget, profit, or money-received figures.

**Explicitly OUT of scope for v1** (do not build these; they add clutter): OCR bill scanning, GST/TDS accounting, labour attendance / GPS, drawings / RFIs / snags, multi-organisation tenancy. These may come later.

---

## 2. Users & Roles

The app has exactly two roles.

| Role | Who | Can see | Can do |
|---|---|---|---|
| **Owner** | The contractor (one person) | Everything, all projects | Create/edit projects & budgets, invite supervisors, assign them to projects, add/edit/delete expenses, materials, receipts, RA bills; view all dashboards & reports |
| **Supervisor** | Site staff (few people) | Only projects assigned to them; **only** expenses & materials — **no budget, no profit, no money-received** | Add expenses & materials to their assigned projects; view the lists they created |

- Login is **email + password**. Supervisors are invited by the Owner via email.
- There is one Owner account (the contractor). Keep it simple: the first registered user is the Owner; everyone else defaults to Supervisor.

---

## 3. Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Frontend | **React + Vite + Tailwind CSS** | Fast to build, responsive (works on a supervisor's phone browser and the owner's laptop) |
| Routing | **react-router-dom** | Standard SPA routing |
| Charts | **Recharts** | Simple bar/line/donut charts for dashboards |
| Backend + DB + Auth + Storage | **Supabase** (hosted Postgres) | Gives auth, database, row-level security, and file storage (bill photos) with almost no backend code |
| PDF export | **jsPDF + jspdf-autotable** | Branded PDF reports |
| Excel export | **xlsx (SheetJS)** | Excel export of transactions |
| Hosting | **Vercel** (frontend) + **Supabase** (backend) | Both have free tiers; deploy in minutes |

Keep dependencies minimal. Do not add a state-management library — React context + hooks is enough.

---

## 4. Currency, Formatting & Conventions

- Currency is **Indian Rupee (₹)**. Format all money with Indian digit grouping, e.g. `₹1,25,000`. Use `Intl.NumberFormat('en-IN', { style: 'currency', currency: 'INR', maximumFractionDigits: 0 })`.
- Dates display as `DD MMM YYYY` (e.g. `31 Jul 2026`). Store as ISO `date` in the DB.
- Default every new-entry date field to **today**.
- Language: **English** only.
- All amounts are stored as `numeric` in the database. Never use floating-point money math in JS beyond display; compute totals with integers-of-paise where precision matters, or rely on DB `sum()`.

---

## 5. Feature List by Phase

Build Phase 1 fully and get it working before Phase 2. The **database schema in §8 already covers all phases**, so there is no migration pain later.

### Phase 1 — Core money (the whole value)
- Email/password auth; Owner vs Supervisor roles.
- **Projects**: create/edit with name, client, location, start date, status, **cost budget**, **payment type (full or running)**, contract value, retention %.
- **Expenses**: fast add (category, amount, paid-to, payment mode, date, note, optional bill photo); list; edit/delete (Owner).
- **Money received (Receipts)**: add receipts against a project; for *running* projects, optionally link to an RA bill.
- **RA bills** (for *running* projects): raise a bill with work value, retention, deduction → net claimed.
- **Per-project dashboard**: Budget, Spent, Budget left, Received, Pending from owner, Pending to vendors, Cash in hand, Expected profit, Retention held.
- **Portfolio cockpit** (Owner home): all projects as color-coded cards + totals.

### Phase 2 — Materials & dues
- **Materials purchase log**: name, qty, unit, rate, amount, supplier, payment mode, date, optional bill photo.
- **Vendor / labour dues ledger**: for entries marked unpaid (payment mode = *Credit*), show who is owed how much; **"Mark as paid"** action.
- **Spend-by-category** and **spend-over-time** charts.
- **Supervisor assignment** UI (Owner assigns supervisors to projects).

### Phase 3 — Reports & polish
- **Branded PDF report** per project (Owner's name/business as header) + date range filter.
- **Excel export** of transactions.
- Vendor **autofill** (recent vendors/suppliers) and **rate history** per material.

### Phase 4 — Depth (later)
- BOQ / work-head budgeting (split budget into Foundation, RCC, Brickwork… and track per head).
- Profit trend over time; multi-project comparison reports.

---

## 6. Screen-by-Screen Specification

Routes and screens. `[Owner]` = owner only; `[Both]` = owner + supervisor.

### 6.1 `/login` & `/signup` `[Both]`
- Email + password. Link to sign up. First user becomes Owner (see §7). On success → redirect to home.

### 6.2 `/` — Home / Portfolio cockpit
- **[Owner]** Grid of **project cards**, one per project. Each card shows: project name, client, a **budget-burn progress bar** (green < 75%, amber 75–100%, red > 100% of budget spent), and key numbers: **Budget left**, **Cash in hand**, **Pending from owner**, **Pending to vendors**. Tap → project detail.
- Top of page: **portfolio totals** across all projects — Total budget, Total spent, Total received, Total pending from owners, Total pending to vendors, Total expected profit.
- **[Supervisor]** Same grid but only assigned projects, and cards show **only**: project name, client, and their own recent expense/material activity — **no budget, profit, received, or pending-from-owner numbers**.
- Button: **+ New Project** `[Owner]`.

### 6.3 `/projects/new` and `/projects/:id/edit` `[Owner]`
Form fields:
- Name (text, required)
- Client / owner name (text)
- Location (text)
- Start date (date, default today)
- Status (active / on_hold / completed)
- **Cost budget** (₹, required) — how much he plans to *spend*
- **Payment type** (radio): **Full / Fixed amount** or **Stage-wise / Running bills**
- **Contract value** (₹) — total the project owner will pay him (shown for both types; for running projects it's the total contract sum)
- **Retention %** (number, default 0, shown only when payment type = running) — % the owner holds back per bill

### 6.4 `/projects/:id` — Project detail
Header: project name, client, status badge, **payment-type badge**. `[Owner]` Edit button.

**Summary panel `[Owner]`** — the numbers (see §9 for formulas):
- Budget · Spent · **Budget left** (with color)
- Received · **Pending from owner** · Retention held (running only)
- **Cash in hand** · **Pending to vendors** · **Expected profit** (highlighted — the headline number)
- A **spend-by-category** donut and a **spend-over-time** line/bar chart (Phase 2).

**Tabs:**
1. **Expenses** `[Both]` — list (date, category, paid-to, amount, mode, paid/unpaid, photo icon). `+ Add expense`. Owner can edit/delete; supervisor can add and see the list.
2. **Materials** `[Both]` — list (date, material, qty × unit @ rate, amount, supplier). `+ Add material`.
3. **Money received** `[Owner]` — receipts list; for running projects, an **RA bills** sub-section (raise bill, see status, log receipt against it).
4. **Dues** `[Owner]` — vendor/labour ledger of unpaid entries grouped by vendor, with **Mark paid**.
5. **Members** `[Owner]` — assigned supervisors; add/remove.
6. **Reports** `[Owner]` — date-range filter → view totals → **Download PDF / Excel**.

### 6.5 Add Expense (modal or `/projects/:id/expenses/new`) `[Both]`
The **15-second form**. Fields in this order, large touch targets:
1. Amount (₹) — big numeric input, autofocus
2. Category (chips/dropdown from defaults, §10)
3. Paid to (text, autofill recent — Phase 3)
4. Payment mode (Cash / UPI / Bank Transfer / Cheque / **Credit (unpaid)**)
5. Date (default today)
6. Note (optional)
7. Bill photo (optional — file/camera input, uploads to Supabase storage)
- If mode = **Credit (unpaid)**, set `is_paid = false` → this feeds the **Dues** ledger.
- Save & Add Another button (keeps project + date, clears amount) for rapid entry.

### 6.6 Add Material `[Both]`
Fields: Material name, Quantity, Unit (dropdown, §10), Rate (₹), **Amount auto-calculated = qty × rate** (editable), Supplier, Payment mode, Date (default today), Note, Bill photo. Same Credit→dues behaviour.

### 6.7 Add Receipt `[Owner]`
Fields: Amount (₹), Received from (default = project client name), Date, Mode, (running projects) link to RA bill (optional), Note.

### 6.8 Raise RA Bill `[Owner]` (running projects only)
Fields: Bill no. (text), Description / stage, **Work value** (₹), Retention % (default = project retention %), Retention amount (auto = work value × retention %, editable), Other deduction (₹, optional), **Net claimed** (auto = work value − retention − other deduction), Bill date. Status auto-managed: `raised` → `part_received` → `received` based on linked receipts.

---

## 7. Auth & First-User-Is-Owner Logic

- On sign-up, create the auth user (Supabase Auth), then insert a `profiles` row.
- **Role assignment:** if there are **zero** existing profiles, the new user's role = `owner`; otherwise `supervisor`. Implement this with a Postgres trigger on `auth.users` (see schema §8) so it's atomic and can't be spoofed from the client.
- Supervisors are created when the Owner invites them by email (Supabase `inviteUserByEmail` from a secure context, or simply have them sign up and the Owner assigns them to projects). For v1, simplest path: supervisor self-signs-up (gets `supervisor` role automatically because Owner already exists), then Owner assigns them to projects on the Members tab.

---

## 8. Database Schema (Supabase / Postgres)

Run this SQL in the Supabase SQL editor. It creates tables, a storage bucket, helper functions, and Row-Level Security (RLS) policies. **RLS is what enforces the role rules — do not skip it.**

```sql
-- ============ EXTENSIONS ============
create extension if not exists "pgcrypto";

-- ============ PROFILES ============
create table public.profiles (
  id          uuid primary key references auth.users(id) on delete cascade,
  full_name   text,
  email       text,
  role        text not null default 'supervisor' check (role in ('owner','supervisor')),
  phone       text,
  created_at  timestamptz not null default now()
);

-- First registered user becomes owner, everyone else supervisor.
create or replace function public.handle_new_user()
returns trigger language plpgsql security definer set search_path = public as $$
declare
  existing_count int;
begin
  select count(*) into existing_count from public.profiles;
  insert into public.profiles (id, email, full_name, role)
  values (
    new.id,
    new.email,
    coalesce(new.raw_user_meta_data->>'full_name', new.email),
    case when existing_count = 0 then 'owner' else 'supervisor' end
  );
  return new;
end; $$;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_user();

-- Helper: is the current user the owner?
create or replace function public.is_owner()
returns boolean language sql stable security definer set search_path = public as $$
  select exists (select 1 from public.profiles where id = auth.uid() and role = 'owner');
$$;

-- Helper: is the current user a member of (assigned to) a project?
create or replace function public.is_member(p_project uuid)
returns boolean language sql stable security definer set search_path = public as $$
  select public.is_owner()
      or exists (select 1 from public.project_members
                 where project_id = p_project and user_id = auth.uid());
$$;

-- ============ PROJECTS ============
create table public.projects (
  id                uuid primary key default gen_random_uuid(),
  name              text not null,
  client_name       text,
  location          text,
  start_date        date default current_date,
  status            text not null default 'active' check (status in ('active','on_hold','completed')),
  budget_total      numeric not null default 0,     -- cost budget (what he plans to spend)
  payment_type      text not null default 'full' check (payment_type in ('full','running')),
  contract_value    numeric default 0,              -- what the owner will pay him
  retention_percent numeric default 0,
  created_by        uuid references public.profiles(id),
  created_at        timestamptz not null default now()
);

-- ============ PROJECT MEMBERS (supervisor assignment) ============
create table public.project_members (
  id          uuid primary key default gen_random_uuid(),
  project_id  uuid not null references public.projects(id) on delete cascade,
  user_id     uuid not null references public.profiles(id) on delete cascade,
  created_at  timestamptz not null default now(),
  unique (project_id, user_id)
);

-- ============ EXPENSES ============
create table public.expenses (
  id            uuid primary key default gen_random_uuid(),
  project_id    uuid not null references public.projects(id) on delete cascade,
  expense_date  date not null default current_date,
  category      text not null,
  amount        numeric not null,
  paid_to       text,
  payment_mode  text not null default 'Cash',
  is_paid       boolean not null default true,   -- false when payment_mode = 'Credit' → a due
  note          text,
  bill_photo_url text,
  created_by    uuid references public.profiles(id),
  created_at    timestamptz not null default now()
);

-- ============ MATERIALS ============
create table public.materials (
  id            uuid primary key default gen_random_uuid(),
  project_id    uuid not null references public.projects(id) on delete cascade,
  purchase_date date not null default current_date,
  material_name text not null,
  quantity      numeric not null default 0,
  unit          text,
  rate          numeric not null default 0,
  amount        numeric not null default 0,      -- qty * rate (editable)
  supplier      text,
  payment_mode  text not null default 'Cash',
  is_paid       boolean not null default true,
  note          text,
  bill_photo_url text,
  created_by    uuid references public.profiles(id),
  created_at    timestamptz not null default now()
);

-- ============ RA BILLS (running-bill projects) ============
create table public.ra_bills (
  id                uuid primary key default gen_random_uuid(),
  project_id        uuid not null references public.projects(id) on delete cascade,
  bill_no           text,
  description       text,
  work_value        numeric not null default 0,
  retention_percent numeric default 0,
  retention_amount  numeric default 0,
  other_deduction   numeric default 0,
  net_claimed       numeric not null default 0,   -- work_value - retention_amount - other_deduction
  bill_date         date default current_date,
  status            text not null default 'raised' check (status in ('raised','part_received','received')),
  created_by        uuid references public.profiles(id),
  created_at        timestamptz not null default now()
);

-- ============ RECEIPTS (money received from owner) ============
create table public.receipts (
  id            uuid primary key default gen_random_uuid(),
  project_id    uuid not null references public.projects(id) on delete cascade,
  receipt_date  date not null default current_date,
  amount        numeric not null,
  received_from text,
  mode          text not null default 'Bank Transfer',
  ra_bill_id    uuid references public.ra_bills(id) on delete set null,
  note          text,
  created_by    uuid references public.profiles(id),
  created_at    timestamptz not null default now()
);

-- ============ ROW-LEVEL SECURITY ============
alter table public.profiles        enable row level security;
alter table public.projects        enable row level security;
alter table public.project_members enable row level security;
alter table public.expenses        enable row level security;
alter table public.materials       enable row level security;
alter table public.ra_bills        enable row level security;
alter table public.receipts        enable row level security;

-- profiles: a user sees their own row; owner sees all.
create policy profiles_select on public.profiles for select
  using (id = auth.uid() or public.is_owner());
create policy profiles_update_self on public.profiles for update
  using (id = auth.uid());

-- projects: owner full control; supervisor may read assigned projects.
create policy projects_select on public.projects for select
  using (public.is_member(id));
create policy projects_owner_write on public.projects for all
  using (public.is_owner()) with check (public.is_owner());

-- project_members: owner manages; supervisor can read own memberships.
create policy pm_select on public.project_members for select
  using (public.is_owner() or user_id = auth.uid());
create policy pm_owner_write on public.project_members for all
  using (public.is_owner()) with check (public.is_owner());

-- expenses: owner full; supervisor can read + insert on assigned projects.
create policy expenses_select on public.expenses for select
  using (public.is_member(project_id));
create policy expenses_insert on public.expenses for insert
  with check (public.is_member(project_id));
create policy expenses_owner_modify on public.expenses for update
  using (public.is_owner()) with check (public.is_owner());
create policy expenses_owner_delete on public.expenses for delete
  using (public.is_owner());

-- materials: same pattern as expenses.
create policy materials_select on public.materials for select
  using (public.is_member(project_id));
create policy materials_insert on public.materials for insert
  with check (public.is_member(project_id));
create policy materials_owner_modify on public.materials for update
  using (public.is_owner()) with check (public.is_owner());
create policy materials_owner_delete on public.materials for delete
  using (public.is_owner());

-- ra_bills & receipts: OWNER ONLY (supervisors must never see money-in).
create policy ra_owner_all on public.ra_bills for all
  using (public.is_owner()) with check (public.is_owner());
create policy receipts_owner_all on public.receipts for all
  using (public.is_owner()) with check (public.is_owner());

-- ============ STORAGE BUCKET FOR BILL PHOTOS ============
insert into storage.buckets (id, name, public)
values ('bills', 'bills', false)
on conflict (id) do nothing;

-- Any authenticated user may upload; reads restricted to authenticated users.
create policy "bills_insert" on storage.objects for insert to authenticated
  with check (bucket_id = 'bills');
create policy "bills_select" on storage.objects for select to authenticated
  using (bucket_id = 'bills');
```

> **Note on the money-in RLS:** because `ra_bills` and `receipts` are owner-only at the database level, even if a supervisor's UI were tampered with, they physically cannot read money-received data. This enforces the trust pillar in the database, not just the UI.

---

## 9. Business Logic — the numbers (define once, use everywhere)

Compute these per project. Prefer database aggregation (Supabase views or `sum()` queries) over client math.

| Metric | Formula | Notes |
|---|---|---|
| **Spent** | `sum(expenses.amount) + sum(materials.amount)` | all spend, paid or on credit |
| **Paid out** | sum of expenses+materials where `is_paid = true` | cash actually gone |
| **Budget left** | `budget_total − Spent` | color: green if >25% left, amber 0–25%, red if negative |
| **Received** | `sum(receipts.amount)` | money in from owner |
| **Total billed** (running) | `sum(ra_bills.net_claimed)` | what he has claimed |
| **Retention held** (running) | `sum(ra_bills.retention_amount)` | owner is holding this; recoverable later |
| **Pending from owner** | *full:* `contract_value − Received`  •  *running:* `Total billed − Received` | money owner still owes him |
| **Pending to vendors (dues)** | sum of expenses+materials where `is_paid = false` | what he owes suppliers/labour |
| **Cash in hand** | `Received − Paid out` | can be negative (he funded from own pocket) |
| **Expected profit** | `contract_value − budget_total` | the headline number; what he makes if he stays on budget |
| **Actual margin so far** | `Received − Paid out` vs `Spent` | optional secondary insight |

**Portfolio totals** = sum of each metric across all active projects.

Recommended: create a Postgres **view** `project_summary` that returns one row per project with all the above, so the frontend reads a single table. (Wrap it so RLS still applies — a view over the base tables inherits their policies when created with `security_invoker = true`.)

```sql
create view public.project_summary with (security_invoker = true) as
select
  p.id,
  p.name, p.client_name, p.status, p.payment_type,
  p.budget_total, p.contract_value, p.retention_percent,
  coalesce(e.spent,0) + coalesce(m.spent,0)                        as spent,
  coalesce(e.paid,0)  + coalesce(m.paid,0)                         as paid_out,
  p.budget_total - (coalesce(e.spent,0) + coalesce(m.spent,0))     as budget_left,
  coalesce(r.received,0)                                           as received,
  coalesce(rb.total_billed,0)                                      as total_billed,
  coalesce(rb.retention_held,0)                                    as retention_held,
  case when p.payment_type = 'running'
       then coalesce(rb.total_billed,0) - coalesce(r.received,0)
       else p.contract_value - coalesce(r.received,0) end          as pending_from_owner,
  coalesce(e.unpaid,0) + coalesce(m.unpaid,0)                      as pending_to_vendors,
  coalesce(r.received,0) - (coalesce(e.paid,0) + coalesce(m.paid,0)) as cash_in_hand,
  p.contract_value - p.budget_total                               as expected_profit
from public.projects p
left join (select project_id,
             sum(amount) spent,
             sum(amount) filter (where is_paid) paid,
             sum(amount) filter (where not is_paid) unpaid
           from public.expenses group by project_id) e on e.project_id = p.id
left join (select project_id,
             sum(amount) spent,
             sum(amount) filter (where is_paid) paid,
             sum(amount) filter (where not is_paid) unpaid
           from public.materials group by project_id) m on m.project_id = p.id
left join (select project_id, sum(amount) received
           from public.receipts group by project_id) r on r.project_id = p.id
left join (select project_id,
             sum(net_claimed) total_billed,
             sum(retention_amount) retention_held
           from public.ra_bills group by project_id) rb on rb.project_id = p.id;
```

> Supervisors will not see `pending_from_owner`, `expected_profit`, `received`, etc. — hide these columns in the supervisor UI, and note their access to `receipts`/`ra_bills` is already blocked by RLS.

---

## 10. Defaults (seed these in the UI)

**Expense categories:** Materials · Labour/Wages · Equipment rental · Transport · Fuel · Subcontractor · Permits & Fees · Food/Site expenses · Miscellaneous

**Material units:** Bags · Tonne · Kg · Cft · Brass · Nos · Sqft · Rft · Litre · Load

**Payment modes:** Cash · UPI · Bank Transfer · Cheque · **Credit (unpaid)**

**Project status:** active · on_hold · completed

Keep these as editable constants in a single `src/constants.js` so the contractor can extend them later.

---

## 11. Suggested Project Structure

```
buildbook/
  .env.local                 # Supabase keys (never commit)
  index.html
  package.json
  vite.config.js
  tailwind.config.js
  postcss.config.js
  supabase/
    schema.sql               # the SQL from §8 + §9
  src/
    main.jsx
    App.jsx                  # routes + auth guard
    supabaseClient.js
    constants.js             # categories, units, modes
    money.js                 # formatINR(), formulas helpers
    context/AuthContext.jsx  # session + role
    components/
      Layout.jsx, ProtectedRoute.jsx, ProjectCard.jsx,
      StatTile.jsx, MoneyInput.jsx, BillUpload.jsx, Charts.jsx
    pages/
      Login.jsx, Signup.jsx,
      Home.jsx,                 # portfolio cockpit
      ProjectForm.jsx,          # new/edit project
      ProjectDetail.jsx,        # tabs
      AddExpense.jsx, AddMaterial.jsx, AddReceipt.jsx, RaBillForm.jsx,
      Dues.jsx, Members.jsx, Reports.jsx
```

---

## 12. Build Steps (do them in this order)

**Phase 1**
1. **Set up the environment** (see §13). Create the Vite React app, install deps, init Tailwind.
2. **Create the Supabase project** (see §13). Run `supabase/schema.sql` (§8 + the view in §9) in the SQL editor. Confirm tables, trigger, RLS, view, and `bills` bucket exist.
3. **`supabaseClient.js`** — init client from env vars.
4. **AuthContext + Login/Signup + ProtectedRoute** — session handling; load the user's `profiles` row to get `role`. First sign-up becomes owner (verify the trigger works).
5. **Projects**: `ProjectForm` (create/edit) + list. Wire the payment-type toggle and show retention only for running.
6. **Home / portfolio cockpit** reading from `project_summary` view; owner sees full cards, supervisor sees restricted cards.
7. **ProjectDetail** shell with tabs and the **summary panel** (owner) using the formulas/view in §9.
8. **AddExpense** (the 15-second form) + expenses list. Implement Credit→`is_paid=false`. Add bill-photo upload to the `bills` bucket.
9. **Receipts + RA bills**: AddReceipt, RaBillForm, money-received tab (owner only). Auto-calc retention and net claimed.
10. **Verify roles**: log in as a supervisor and confirm no budget/profit/received data is visible or fetchable.

**Phase 2**
11. **Materials** log (AddMaterial + list), amount auto-calc.
12. **Dues** tab: group unpaid expenses+materials by vendor; **Mark paid** flips `is_paid=true`.
13. **Charts**: spend-by-category donut, spend-over-time bar (Recharts).
14. **Members** tab: owner assigns/removes supervisors (writes `project_members`).

**Phase 3**
15. **Reports**: date-range filter, on-screen totals, **PDF** (jsPDF, branded with the contractor's business name) and **Excel** (xlsx) export.
16. **Autofill** recent vendors/suppliers; material **rate history**.

Ship and get the contractor using Phase 1 before building Phase 2+. Real usage drives priorities.

---

## 13. Environment Setup, Run & Deploy

### 13.1 Prerequisites (the build machine)
1. **Install Node.js LTS** (v20+) from <https://nodejs.org>. Verify in a new terminal:
   ```powershell
   node -v
   npm -v
   ```
2. (Optional) **Install Git** from <https://git-scm.com> if you want version control / GitHub deploys.

### 13.2 Create the app
```powershell
npm create vite@latest buildbook -- --template react
cd buildbook
npm install
npm install @supabase/supabase-js react-router-dom recharts jspdf jspdf-autotable xlsx
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```
Configure Tailwind: set `content: ["./index.html","./src/**/*.{js,jsx}"]` in `tailwind.config.js`, and add the three `@tailwind` directives to `src/index.css`.

### 13.3 Create the Supabase backend
1. Go to <https://supabase.com>, create a free account and a **new project**. Save the database password.
2. In the project, open **SQL Editor** → paste and run the SQL from **§8** and the **view from §9**.
3. Open **Project Settings → API** and copy the **Project URL** and the **anon public key**.
4. Confirm **Storage** shows a `bills` bucket, and **Authentication → Providers → Email** is enabled.

### 13.4 Environment variables
Create `.env.local` in the project root (never commit it):
```
VITE_SUPABASE_URL=your-project-url
VITE_SUPABASE_ANON_KEY=your-anon-key
```
In `supabaseClient.js`:
```js
import { createClient } from '@supabase/supabase-js';
export const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_ANON_KEY
);
```

### 13.5 Run locally
```powershell
npm run dev
```
Open the printed URL (e.g. <http://localhost:5173>). **The first account you sign up with becomes the Owner.** Create a test project and an expense to confirm the flow.

### 13.6 Deploy (free)
- **Frontend → Vercel:** push the repo to GitHub, import it at <https://vercel.com>, set the two `VITE_` env vars in Vercel's project settings, deploy. You get a public URL.
- **Backend** is already live on Supabase. Add your Vercel URL to Supabase **Authentication → URL Configuration** (Site URL / redirect URLs).
- Later: point a custom domain at the Vercel project.

### 13.7 Free-tier reality check
Supabase free tier (Postgres + auth + storage) and Vercel free tier are enough for one contractor and a handful of supervisors with bill photos. Watch storage usage if many photos are uploaded; upgrade only if needed.

---

## 14. Acceptance Checklist (definition of done for Phase 1)

- [ ] First sign-up becomes Owner; later sign-ups become Supervisors (verify via trigger).
- [ ] Owner can create a **full-payment** project and a **running-bill** project.
- [ ] Adding an expense takes **under 15 seconds**; "Save & add another" works; bill photo uploads.
- [ ] Credit expenses appear in the **Dues** ledger and can be marked paid.
- [ ] Receipts and RA bills record money-in; retention and net-claimed auto-calculate.
- [ ] Per-project summary shows correct **Budget left, Cash in hand, Pending from owner, Pending to vendors, Expected profit** (cross-check the §9 formulas by hand).
- [ ] Portfolio cockpit totals are correct and cards are color-coded by budget burn.
- [ ] A **supervisor login cannot see or fetch** any budget, profit, or money-received data (test by trying to query `receipts` as supervisor — RLS must block it).
- [ ] Money displays with Indian formatting (₹1,25,000) and dates as DD MMM YYYY.

---

## 15. Notes for the Builder (Claude on the build machine)

- Build **Phase 1 end-to-end first** and verify it against §14 before touching Phase 2.
- Keep the UI clean and large-tap-friendly; this is used on phones at a construction site.
- Do **not** add features from the "out of scope" list (§1) unless explicitly asked.
- Enforce role rules in **both** the UI and the database (RLS is already in the schema — don't disable it).
- Prefer reading the `project_summary` view for dashboard numbers over recomputing in JS.
- If anything in this document is ambiguous, prefer the simplest option that satisfies the design pillars in §1 (clarity, speed, trust).
```
```

**End of BuildBook Build Guide.**
