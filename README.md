# OpenJudge AI

> **"One rubric. Every project. Smarter judging."**  
> **AI assists. Humans decide.**

OpenJudge AI is an evidence-backed AI judging assistant for hackathons, grant challenges, research competitions, and civic innovation events. It gives every submission a consistent, rubric-based first read backed by structured evidence so human judges can focus their limited time on informed final decisions rather than inconsistent first impressions.

---

## Core Principle

- **AI assists, never replaces:** Every AI recommendation, similarity signal, and integrity flag is framed as first-read support requiring human review.
- **Rubric-driven & explainable:** Scores follow a weighted competition rubric with per-criterion breakdowns, evidence bullets, confidence ratings, and risk factors.
- **Transparent human oversight:** Human judges retain complete control over final scores and decisions. Overrides and scoring changes are tracked in an audit log with justification notes.

---

## Key Features

### Organizer Portal
- **Dashboard & KPIs:** Monitor total submissions, AI review progress, completed human reviews, flagged projects, judge agreement rate, and score distribution charts.
- **Competition & Rubric Builder:** Create and configure competitions (`Hackathon`, `Grant Challenge`, `Research Competition`, `Civic Challenge`, or `Custom`) with weighted scoring criteria (1–10 scale).
- **Submission Management:** Browse, filter, and batch-trigger AI evaluations across the full seeded dataset (100 teams out of the box, anchored by flagship demo project **SmartWaste AI**).
- **Deep Project Analysis Workspace:** Multi-tab review for every submission:
  - `Overview` — Executive summary, problem/solution, stack, and metadata
  - `AI Judging Panel` — 4-agent evaluation (Technical Feasibility, Business Viability, Originality & Novelty, Impact & Utility)
  - `Debate` — Multi-agent deliberation across Technical, Business, Impact, and Consensus agents
  - `Explainable Scoring` — Weighted criterion-by-criterion contribution and evidence
  - `Originality` — Competition-level similarity scan and radial overlap graph (flagged for human review, never as plagiarism accusations)
  - `Integrity` — Consistency checks across Pitch vs. Code, Demo, and Architecture
  - `Human Scorecard` — Side-by-side rubric scoring directly within the analysis view
  - `AI vs. Human` — Score divergence comparison highlighting criteria with ≥ 2.0-point differences
- **Judge Calibration & Variance:** Box-plot telemetry across Judge Personas A–E to surface statistical scoring variance neutrally before results are finalized.
- **Post-Competition Analytics:** Scatter and criteria bar charts breaking down AI vs. human scoring performance and disagreement hotspots.
- **Final Results & Export:** Interactive leaderboard with final decision overrides, **CSV export**, and a printable **PDF summary report**.

### Judge Portal
- **Role & Persona Switcher (`/demo`):** Jump directly into any of 5 pre-configured judge personas.
- **Human Scorecard:** Score assigned projects on weighted rubric sliders with strengths, concerns, follow-up questions, justification notes, and AI evidence alongside.
- **Live Pitch Assistant:** View live pitch transcripts and generate, track, and copy tailored follow-up questions during live Q&A.

### Participant Portal
- **Team Management:** Manage team name and roster.
- **Guided Submission Workflow:** Step-by-step flow covering Project Details, Technical Details, Evidence Links (GitHub, live demo, video, pitch deck), Review, and Success confirmation.
- **AI Pre-Submission Check:** Client-side readiness guidance scoring completeness, problem clarity, technical completeness, impact evidence, rubric coverage, and evidence coverage before final submission.

### Guided Demo Tour
- Built-in **11-step interactive tour** (`DemoTourBar`) walking through the Dashboard, Submissions, AI Analysis, AI Panel, Multi-Agent Debate, Originality Scan, Human Scorecard, AI vs. Human Diff, Judge Calibration, Participant Portal, and Final Results.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Framework & Language** | React 18, TypeScript, Vite 5 |
| **Routing & State** | React Router v7, React Context + `localStorage` |
| **Styling & UI** | Tailwind CSS v4, Lucide React, Framer Motion, Canvas Confetti |
| **Charts & Visualization** | Recharts 3 |
| **3D Background** | Three.js, React Three Fiber, Drei, ShaderGradient |
| **AI Integration** | Google Gemini (`gemini-1.5-flash`) with deterministic local fallback |

---

## Getting Started

### Prerequisites
- **Node.js** 18+ and **npm**

### Installation

```bash
git clone <your-repo-url>
cd Openjudge_AI-main
npm install
```

### Optional: Enable Live Gemini AI Analysis

OpenJudge AI works out of the box with **zero configuration** using a deterministic **Local Fallback Analysis** engine. To enable live Google Gemini (`gemini-1.5-flash`) scoring, create a `.env.local` file in the project root:

```env
VITE_GEMINI_API_KEY=your_gemini_api_key_here
```

`VITE_AI_PROVIDER_KEY` is also supported as an alternative environment variable name. If no key is provided or a Gemini request fails/times out, the app automatically falls back to local deterministic analysis.

> **Security note:** Because this is a client-side Vite app, `VITE_*` variables are bundled into browser code. Restrict any API key by HTTP referrer/quota in Google AI Studio for demos, and move Gemini calls behind a server-side proxy before deploying to production.

### Run Locally

```bash
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`).

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check (`tsc -b`) and build for production into `dist/` |
| `npm run lint` | Run ESLint across the project |
| `npm run preview` | Preview the production build locally |

---

## Application Routes

| Route | View |
| --- | --- |
| `/` | Landing page |
| `/demo` | Role & Judge persona switcher |
| `/organizer` | Organizer dashboard & KPIs |
| `/organizer/competitions/new` | Create a new competition & rubric |
| `/organizer/competitions/:id/submissions` | Submission management table |
| `/organizer/competitions/:id/submissions/:submissionId` | Multi-tab AI & human project analysis |
| `/organizer/competitions/:id/calibration` | Judge calibration & variance analysis |
| `/organizer/competitions/:id/analytics` | Post-competition analytics |
| `/organizer/competitions/:id/results` | Final leaderboard & CSV/PDF export |
| `/organizer/live/:submissionId` | Live pitch assistant (organizer view) |
| `/judge/live/:submissionId` | Live pitch assistant (judge view) |
| `/judge/projects/:submissionId/score` | Human judge scorecard |
| `/participant` | Participant dashboard |
| `/participant/team` | Team management |
| `/participant/submission` | Submission hub |
| `/participant/submission/project` | Step 1: Project details |
| `/participant/submission/technical` | Step 2: Technical details |
| `/participant/submission/evidence` | Step 3: Evidence & links |
| `/participant/submission/review` | Step 4: Pre-submission check & review |
| `/participant/submission/success` | Step 5: Submission confirmation |

---

## Project Structure

```text
src/
├── components/
│   ├── charts/        # Recharts visualizations (distribution, scatter, calibration, originality)
│   └── common/        # Navbar, Sidebar, Footer, DemoTourBar, DisclaimerBanner, ShaderBackground
├── data/
│   └── demoData.ts    # Default competition, judge personas, and seeded 100-submission generator
├── hooks/
│   └── useCompetition.tsx  # Global app state, audit log, guided tour, and localStorage sync
├── pages/
│   ├── participant/   # Participant portal & multi-step submission wizard
│   └── *.tsx          # Landing, Demo Auth, Organizer & Judge views
├── services/
│   └── aiService.ts   # Multi-agent AI evaluation (Gemini + deterministic fallback) & score diffing
├── types/
│   └── index.ts       # Core TypeScript domain models
└── utils/
    ├── exportUtils.ts # CSV download & printable PDF summary generator
    ├── scoring.ts     # Weighted rubric calculation and badge formatting helpers
    └── seededRng.ts   # Deterministic PRNG for reproducible demo data
```

---

## Data Persistence & Demo State

There is **no backend or database required**. Competition settings, submissions, governance principles, and participant team details are persisted in browser `localStorage` under:

- `openjudge_competition`
- `openjudge_submissions`
- `openjudge_principle`
- `openjudge_team`

To reset the app to the default **National Student Innovation Challenge 2026** demo state, click into `/demo` → **Organizer Portal** (which reloads the demo competition) or clear those keys from your browser's Application storage.

---

## Scoring Formula

Weighted scores are computed across all competition criteria and rounded to one decimal place:

$$\text{weighted\_score} = \frac{\sum (\text{criterion\_score} \times \text{criterion\_weight})}{\sum \text{criterion\_weight}}$$

When comparing AI recommendations against human evaluations, any criterion or overall difference of **≥ 2.0 points** is flagged for organizer/panel review.
