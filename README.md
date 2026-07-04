<div align="center">

# 💎 WealthTracker

### Premium Multi-Asset Portfolio Management

A production-grade, real-time wealth management dashboard for tracking Indian Stocks, Mutual Funds, US Stocks, and NPS — all in one place.

[![Next.js](https://img.shields.io/badge/Next.js-14+-000000?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![Convex](https://img.shields.io/badge/Convex-Reactive_Backend-FF6B35?style=for-the-badge)](https://convex.dev/)
[![Clerk](https://img.shields.io/badge/Clerk-Auth-6C47FF?style=for-the-badge)](https://clerk.com/)
[![Tailwind](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=for-the-badge&logo=typescript)](https://typescriptlang.org/)

</div>

---

## ✨ Features

| Feature | Description |
|---|---|
| 📊 **Real-Time Dashboard** | Premium command center with KPI cards, sparklines, animated counters |
| 🍩 **Deep-Insight Charts** | Interactive donut allocation, area performance, and P&L contribution charts |
| 📅 **P&L Calendar** | Color-coded monthly calendar with daily profit/loss visualization |
| 📋 **Reports & Analytics** | Open positions with XIRR, CAGR, and automated portfolio health insights |
| 💰 **Transaction Ledger** | Manual entry with ticker autocomplete + CSV/JSON bulk import/export |
| 🔒 **Multi-Tenancy Auth** | Secure per-user data isolation via Clerk + Convex |
| 💱 **Currency Toggle** | Seamless INR ↔ USD conversion using live forex rates |
| 👁️ **Privacy Mode** | Blur financial figures in public — percentages remain visible |
| 📈 **XIRR Engine** | Accurate internal rate of return for irregular cash flow portfolios |

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Frontend (Vercel)                     │
│         Next.js 14+ · Shadcn/ui · Recharts              │
│              Clerk Auth · Tailwind CSS                   │
└───────────────────────┬─────────────────────────────────┘
                        │ useQuery / useMutation (real-time)
                        ▼
┌─────────────────────────────────────────────────────────┐
│                Backend (Convex Cloud)                    │
│     Reactive Queries · Mutations · Actions · Crons      │
│    Schema: users, portfolios, transactions, assets      │
└──────┬──────────┬──────────┬──────────┬─────────────────┘
       │          │          │          │
       ▼          ▼          ▼          ▼
   MFapi.in   NPSNAV.in  Alpha     Frankfurter
   (MF NAV)   (NPS NAV)  Vantage   (Forex)
                          (US Stk)
                                     ▲
┌─────────────────────────────────────┤
│  Local Python Daemon                │
│  Finstack MCP → Convex HTTP Push    │
│  (Indian Stock Prices)              │
└─────────────────────────────────────┘
```

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | [Next.js 14+](https://nextjs.org/) (App Router, TypeScript) |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) v4 |
| **UI Components** | [Shadcn/ui](https://ui.shadcn.com/) (New York style) |
| **Icons** | [Lucide React](https://lucide.dev/) |
| **Charts** | [Recharts](https://recharts.org/) |
| **Backend** | [Convex](https://convex.dev/) (reactive queries, mutations, actions, crons) |
| **Authentication** | [Clerk](https://clerk.com/) (free tier, Convex integration) |
| **Indian Market Data** | [Finstack MCP](https://github.com/finstacklabs/finstack-mcp) (NSE/BSE via local daemon) |
| **Mutual Fund Data** | [MFapi.in](https://api.mfapi.in/) (free, no auth) |
| **NPS Data** | [NPSNAV.in](https://npsnav.in/) (free, no auth) |
| **US Stock Data** | [Alpha Vantage](https://www.alphavantage.co/) (free tier, API key) |
| **Forex Rates** | [Frankfurter](https://api.frankfurter.app/) (free, no auth, ECB data) |
| **Deployment** | [Vercel](https://vercel.com/) (frontend) + Convex Cloud (backend) |

## 📁 Project Structure

```
wealth/
├── planning/
│   └── PLAN.md                  # Detailed build task list
├── data/
│   └── portfolio.xlsx           # Real portfolio data
├── scripts/
│   └── finstack_sync.py         # Python daemon for Indian stock prices
├── convex/
│   ├── schema.ts                # Database schema (strict TypeScript types)
│   ├── auth.config.ts           # Clerk auth config
│   ├── users.ts                 # User queries/mutations
│   ├── portfolios.ts            # Portfolio CRUD
│   ├── transactions.ts          # Transaction CRUD + bulk import
│   ├── marketData.ts            # API sync actions + Finstack receiver
│   ├── analytics.ts             # Dashboard KPIs, allocation, performance
│   ├── xirr.ts                  # XIRR/CAGR calculations
│   └── crons.ts                 # Scheduled price sync jobs
├── src/
│   ├── app/
│   │   ├── layout.tsx           # Root layout (Clerk + Convex providers)
│   │   ├── globals.css          # Global styles + Tailwind
│   │   ├── (auth)/              # Sign-in / Sign-up pages
│   │   └── (dashboard)/         # Dashboard, calendar, reports, transactions
│   ├── components/
│   │   ├── providers/           # Convex client provider
│   │   ├── dashboard/           # KPI cards, charts, watchlist
│   │   ├── calendar/            # P&L calendar + day detail sheet
│   │   ├── reports/             # Positions table, insights panel
│   │   ├── transactions/        # Add modal, import/export
│   │   └── ui/                  # Privacy blur, currency display, etc.
│   └── lib/
│       ├── utils.ts             # Utility functions, formatters
│       ├── csv-parser.ts        # CSV/JSON import parser
│       └── xirr.ts              # Client-side XIRR calculation
├── middleware.ts                 # Clerk route protection
├── .env.local                   # API keys (not committed)
├── .gitignore
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── components.json              # Shadcn config
├── package.json
└── README.md                    # ← You are here
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18+ and **npm** (or pnpm/yarn)
- **Python** 3.10+ (for Finstack sync daemon only)
- Free accounts on:
  - [Convex](https://convex.dev/) — reactive backend
  - [Clerk](https://clerk.com/) — authentication
  - [Alpha Vantage](https://www.alphavantage.co/support/#api-key) — US stock data API key

### 1. Clone the repository

```bash
git clone https://github.com/vjpaij/wealth.git
cd wealth
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

Create a `.env.local` file in the project root:

```env
# Convex
NEXT_PUBLIC_CONVEX_URL=           # Auto-generated by `npx convex dev`

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# Alpha Vantage (US Stocks)
ALPHA_VANTAGE_API_KEY=            # Get free at alphavantage.co
```

### 4. Start the Convex backend

```bash
npx convex dev
```

This will prompt you to log in to Convex, create a project, and auto-generate the `NEXT_PUBLIC_CONVEX_URL`.

### 5. Start the Next.js dev server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

### 6. (Optional) Start the Finstack sync daemon

For live Indian stock prices, run the Python ingestion script:

```bash
pip install finstack-mcp mcp
python scripts/finstack_sync.py
```

> **Note:** The app works fully without this daemon — Indian stock prices will simply not auto-update until the daemon is running.

## 📊 Market Data Sources

| Data | Source | Auth | Update Frequency |
|---|---|---|---|
| Indian Stocks (NSE/BSE) | Finstack MCP (local daemon) | None | Every 15 seconds |
| Indian Mutual Funds | MFapi.in | None | 6x daily |
| NPS (National Pension System) | NPSNAV.in | None | Daily |
| US Stocks | Alpha Vantage | API Key | On demand (25 req/day free) |
| Forex (INR ↔ USD) | Frankfurter (ECB) | None | Daily ~16:00 CET |

## 🗺️ Roadmap

- [x] Project scaffolding & repository setup
- [ ] Phase 1: Next.js + Convex + Clerk + Shadcn/ui initialization
- [ ] Phase 2: Database schema & backend functions
- [ ] Phase 3: Dashboard UI (premium command center)
- [ ] Phase 4: Calendar & Reports
- [ ] Phase 5: Transaction management (manual + import/export)
- [ ] Phase 6: Polish & premium touches (animations, mobile, privacy, currency)
- [ ] Phase 7: Testing & deployment

## 📄 License

MIT

---

<div align="center">
  <sub>Built with ❤️ for wealth management</sub>
</div>
