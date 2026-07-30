# swissarmy
# ⚡ TalentOS - Next-Gen Agentic Recruitment CRM & ATS

TalentOS is a modern, data-dense, real-time recruitment platform inspired by **Attio's** flexible spreadsheet-like architecture. It combines automated candidate pipelining, predictive scoring, live web enrichment, and autonomous AI agents to automate high-touch recruitment tasks.

---

## 🛠️ Tech Stack

- **Framework:** Next.js (App Router, Server Actions, React Server Components)
- **Styling & UI:** Tailwind CSS, Shadcn UI, Lucide Icons, Tremor/Recharts (Data Visualizations)
- **Database & ORM:** PostgreSQL + Pgvector (for semantic matching) via Prisma / Drizzle ORM
- **Table Engine:** TanStack Table v8 (Dynamic columns, inline editing, grid views)
- **AI & Agent Architecture:** Vercel AI SDK / LangChain (Multi-agent tool calling)

---

## ✨ Key Features

### 1. Attio-Style Grid & Pipeline Engine
- **Dynamic Views:** Toggle between Kanban pipelines and high-density spreadsheet views.
- **Custom Attributes:** Inline cell editing, custom candidate fields, and instant global search (`Cmd + K`).

### 2. Autonomous AI Agents ("Agentic-First")
- **Candidate Matcher Agent:** Automatically screens applications, scores relevance, and drafts outreach.
- **Talent Nurturing Agent:** Monitors warm candidate pools and triggers automated multi-touch email/LinkedIn sequences.
- **Market Intelligence Agent:** Tracks client hiring surges, executive churn, and open positions across the web.
- **Task Executor Agent:** Handles state transitions automatically based on calendar invites, email replies, or assessment completion.

### 3. Predictive Intelligence & Readiness Scoring
- **Move Readiness Score (0–100%):** Ranks candidates likely to switch roles based on tenure, company volatility, LinkedIn activity, and skill updates.
- **Placement Likelihood Score:** Predicts match probability considering salary expectations, skill overlaps, and historical win rates.
- **Cultural Fit Profiler:** Evaluates candidate work style alignment against company/portfolio traits (e.g., startup velocity vs. enterprise governance).

### 4. Auto-Enrichment & Automated Profiles
- **Live Signal Listener:** Ingests open web data (GitHub commits, company funding news, blog posts) to update candidate and company profiles automatically without manual data entry.

### 5. Next Best Action (NBA) Engine
- A real-time queue providing recruiters with priority actions:
  - **Action:** *"Candidate readiness jumped to 85%."*
  - **Reasoning:** *"Hit 3-year tenure mark + target client raised Series B."*
  - **Execution:** 1-click execution to send a pre-drafted nurture sequence.

### 6. Competitive Market Analysis Dashboard
- Win/Loss analytics breakdown by industry, role seniority, compensation band, and competitor agency.
- Dedicated **Undercut & Loss Tracker** identifying deal-breaker trends (fee percentage, turnaround speed, compensation gaps).

---

## 🚦 Getting Started

### Prerequisites
- Node.js >= 18.x
- PostgreSQL database with `pgvector` extension enabled
- API Keys for OpenAI/Anthropic (via Vercel AI SDK) and enrichment provider (e.g., Exa / Clearbit)

### 1. Clone & Install
```bash
git clone [https://github.com/your-org/talentos-crm.git](https://github.com/your-org/talentos-crm.git)
cd talentos-crm
npm install
