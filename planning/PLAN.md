# 📋 PLAN.md — Multi-Asset Portfolio Tracker Build Plan

> **Project**: WealthTracker — Premium Multi-Asset Portfolio Management
> **Stack**: Next.js 14+ · Convex · Clerk · Shadcn/ui · Recharts · Finstack MCP
> **Status**: 🟡 Planning Phase

---

## Prerequisites & Setup

- [ ] **P1**: Obtain API keys and accounts
  - [ ] Create Convex account at [convex.dev](https://convex.dev)
  - [ ] Create Clerk account at [clerk.com](https://clerk.com)
  - [ ] Generate GitHub Personal Access Token (for MCP)
  - [ ] Get Alpha Vantage API key at [alphavantage.co](https://www.alphavantage.co/support/#api-key)
  - [ ] Verify `finstack-mcp` is installed (`pip install finstack-mcp` or `uvx finstack-mcp`)
- [ ] **P2**: Set up MCP servers
  - [ ] Configure GitHub MCP (add PAT to mcp_config.json)
  - [ ] Verify Finstack MCP connection
  - [ ] Verify Convex MCP connection (after project init)
- [ ] **P3**: Reference old GitHub project for Finstack patterns
  - [ ] Locate old repository with Finstack integration
  - [ ] Document API patterns and data structures used
  - [ ] Adapt patterns for new architecture

---

## Phase 1: Project Scaffolding & Authentication

- [ ] **1.1**: Initialize Next.js 14+ project
  - [ ] Run `npx create-next-app@latest` with App Router, TypeScript, Tailwind CSS
  - [ ] Verify project builds and runs on `localhost:3000`
- [ ] **1.2**: Initialize Convex backend
  - [ ] Install Convex: `npm install convex`
  - [ ] Run `npx convex dev` to create project + generate config
  - [ ] Verify `NEXT_PUBLIC_CONVEX_URL` in `.env.local`
- [ ] **1.3**: Initialize Shadcn/ui
  - [ ] Run `npx shadcn@latest init` (New York style, dark theme, CSS variables)
  - [ ] Install core components: `button`, `card`, `input`, `dialog`, `dropdown-menu`, `table`, `tabs`, `chart`, `sheet`, `calendar`, `badge`, `avatar`, `tooltip`, `separator`, `select`, `command`, `popover`
  - [ ] Install `lucide-react` for icons
  - [ ] Install `recharts` for charts
- [ ] **1.4**: Set up Clerk authentication
  - [ ] Install: `npm install @clerk/nextjs`
  - [ ] Create `convex/auth.config.ts` with Clerk domain
  - [ ] Create `src/components/providers/convex-client-provider.tsx` (ConvexProviderWithClerk)
  - [ ] Update `src/app/layout.tsx` with ClerkProvider + ConvexClientProvider
  - [ ] Create `middleware.ts` for route protection
  - [ ] Add env vars: `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`
- [ ] **1.5**: Create auth pages
  - [ ] `src/app/(auth)/sign-in/[[...sign-in]]/page.tsx`
  - [ ] `src/app/(auth)/sign-up/[[...sign-up]]/page.tsx`
  - [ ] `src/app/(auth)/layout.tsx` — centered, premium dark auth layout
- [ ] **1.6**: Verify auth flow end-to-end
  - [ ] Sign up → Sign in → Redirect to dashboard → Sign out

---

## Phase 2: Convex Schema & Backend Functions

- [ ] **2.1**: Design and implement database schema
  - [ ] `convex/schema.ts` — Define tables:
    - [ ] `users` (tokenIdentifier, name, email, currency, privacyMode, targetAllocation)
    - [ ] `portfolios` (userId, name, description, isDefault)
    - [ ] `transactions` (userId, portfolioId, assetType, ticker, name, type, quantity, price, date, notes, currency)
    - [ ] `assets` (assetType, ticker, name, exchange, sector, expenseRatio, currentPrice, lastUpdated)
    - [ ] `priceHistory` (ticker, date, price, assetType)
    - [ ] `watchlist` (userId, ticker, assetType, addedAt)
    - [ ] `dailySnapshots` (userId, portfolioId, date, totalValue, invested, pnl, assetBreakdown)
  - [ ] Add indexes for query optimization and multi-tenancy
- [ ] **2.2**: Implement user functions
  - [ ] `convex/users.ts` — `store` (upsert on login), `getMe`, `updateSettings`
- [ ] **2.3**: Implement portfolio functions
  - [ ] `convex/portfolios.ts` — `create`, `list`, `getDefault`, `getPositions`
- [ ] **2.4**: Implement transaction functions
  - [ ] `convex/transactions.ts` — `create`, `list`, `bulkImport`, `exportAll`
  - [ ] Validate all mutations enforce multi-tenancy (userId from auth token)
- [ ] **2.5**: Implement market data sync layer
  - [ ] `convex/marketData.ts`:
    - [ ] `syncMutualFundPrices` action (MFapi.in)
    - [ ] `syncNPSPrices` action (NPSNAV.in)
    - [ ] `syncUSStockPrices` action (Alpha Vantage)
    - [ ] `syncForexRates` action (Frankfurter)
    - [ ] `updateIndianStockPrices` HTTP mutation (Receiver for Python daemon)
    - [ ] `searchAssets` action (autocomplete across providers)
  - [ ] `scripts/finstack_sync.py`:
    - [ ] Write Python daemon to run Finstack MCP subprocess and push to Convex
- [ ] **2.6**: Implement analytics functions
  - [ ] `convex/analytics.ts`:
    - [ ] `getDashboardKPIs` query (net worth, invested, 24h change, P&L)
    - [ ] `getAllocation` query (by class/sector/geography)
    - [ ] `getPerformanceHistory` query (1D/1W/1M/1Y/ALL)
    - [ ] `getPnLContribution` query (top gainers/losers)
    - [ ] `getDailyPnL` query (calendar data)
    - [ ] `getInsights` query (portfolio health flags)
- [ ] **2.7**: Implement XIRR engine
  - [ ] `convex/xirr.ts` — Newton-Raphson XIRR calculation for irregular cash flows
  - [ ] `src/lib/xirr.ts` — Client-side XIRR for instant display
- [ ] **2.8**: Set up cron jobs
  - [ ] `convex/crons.ts`:
    - [ ] Every 15 min (market hours): sync MF + Indian stock prices
    - [ ] Every hour: sync US stock + forex rates
    - [ ] Daily midnight: create portfolio daily snapshot

---

## Phase 3: Dashboard UI (Premium Command Center)

- [ ] **3.1**: Create dashboard layout shell
  - [ ] `src/app/(dashboard)/layout.tsx`:
    - [ ] Sidebar navigation (collapsible, glassmorphism)
    - [ ] Header bar with search, privacy toggle, currency toggle, user avatar
    - [ ] Dark mode default with subtle gradient background
    - [ ] Mobile-responsive: sidebar → bottom nav on small screens
- [ ] **3.2**: Build KPI summary cards
  - [ ] `src/components/dashboard/kpi-cards.tsx`:
    - [ ] Net Worth card (with sparkline)
    - [ ] Total Invested card
    - [ ] 24h Change card (absolute + %, color-coded)
    - [ ] All-Time P&L card
    - [ ] Asset Allocation % card
    - [ ] Animated counters, glassmorphism design
- [ ] **3.3**: Build allocation chart
  - [ ] `src/components/dashboard/allocation-chart.tsx`:
    - [ ] Interactive donut chart (Recharts PieChart with innerRadius)
    - [ ] Toggle: by asset class / by sector / by geography
    - [ ] Smooth hover animations, legend, tooltip
- [ ] **3.4**: Build performance chart
  - [ ] `src/components/dashboard/performance-chart.tsx`:
    - [ ] Smooth area chart with gradient fill
    - [ ] Time range selector: 1D, 1W, 1M, 1Y, ALL
    - [ ] Tooltip with detailed breakdown
    - [ ] Responsive sizing
- [ ] **3.5**: Build P&L contribution chart
  - [ ] `src/components/dashboard/pnl-contribution.tsx`:
    - [ ] Horizontal bar chart
    - [ ] Top 5 gainers (emerald) + Bottom 5 losers (crimson)
    - [ ] Sorted by magnitude
- [ ] **3.6**: Build watchlist component
  - [ ] `src/components/dashboard/watchlist.tsx`:
    - [ ] Inline component in dashboard
    - [ ] Real-time price updates via Convex reactive queries
    - [ ] Add/remove tickers with autocomplete
    - [ ] Mini sparklines per asset
- [ ] **3.7**: Build premium utility components
  - [ ] `src/components/ui/privacy-blur.tsx` — CSS blur toggle for financial figures
  - [ ] `src/components/ui/currency-display.tsx` — INR ↔ USD auto-conversion
  - [ ] `src/components/ui/animated-counter.tsx` — Smooth number animations
  - [ ] `src/components/ui/sparkline.tsx` — Tiny inline charts
- [ ] **3.8**: Compose main dashboard page
  - [ ] `src/app/(dashboard)/page.tsx` — Assemble all dashboard components
  - [ ] Verify reactive updates work (Convex useQuery)
  - [ ] Test privacy mode toggle
  - [ ] Test currency toggle

---

## Phase 4: Calendar & Reports

- [ ] **4.1**: Build P&L Calendar
  - [ ] `src/app/(dashboard)/calendar/page.tsx` — Calendar page
  - [ ] `src/components/calendar/pnl-calendar.tsx`:
    - [ ] Interactive monthly grid with navigation
    - [ ] Color-coded cells: emerald (profit) / crimson (loss)
    - [ ] Intensity scales with P&L magnitude
    - [ ] Hover tooltips with day summary
  - [ ] `src/components/calendar/day-detail-sheet.tsx`:
    - [ ] Shadcn Sheet (side drawer) on date click
    - [ ] Transactions on that date
    - [ ] Asset performance breakdown
    - [ ] Realized vs unrealized P&L
- [ ] **4.2**: Build Reports & Analytics page
  - [ ] `src/app/(dashboard)/reports/page.tsx` — Reports page
  - [ ] `src/components/reports/positions-table.tsx`:
    - [ ] Full data table with Shadcn Table
    - [ ] Columns: Asset, Type, Qty, Avg Buy, Current Price, Value, P&L, P&L%, XIRR, CAGR
    - [ ] Sortable, filterable, searchable
    - [ ] Color-coded P&L values
  - [ ] `src/components/reports/insights-panel.tsx`:
    - [ ] Over-diversification flag (>30 holdings)
    - [ ] High expense ratio flag (>1.5%)
    - [ ] Asset imbalance vs target allocation
    - [ ] Visual comparison against 60/40 or custom target

---

## Phase 5: Transaction Management

- [ ] **5.1**: Build transaction ledger page
  - [ ] `src/app/(dashboard)/transactions/page.tsx`:
    - [ ] Filterable/sortable transaction table
    - [ ] "Add Transaction" button
    - [ ] Import/Export buttons
- [ ] **5.2**: Build add transaction modal
  - [ ] `src/components/transactions/add-transaction-modal.tsx`:
    - [ ] Shadcn Dialog with form
    - [ ] Transaction type: Buy, Sell, Dividend, Split
    - [ ] Ticker autocomplete (Finstack/API powered)
    - [ ] Quantity, price, date inputs with validation
    - [ ] Notes field
    - [ ] Type-safe form handling
- [ ] **5.3**: Build import/export system
  - [ ] `src/components/transactions/import-export.tsx`:
    - [ ] Drag-and-drop CSV/JSON upload zone
    - [ ] File parsing with validation
    - [ ] Preview before import (with error highlighting)
    - [ ] Export to CSV/Excel download
  - [ ] `src/lib/csv-parser.ts` — Client-side CSV/JSON parser

---

## Phase 6: Polish & Premium Touches

- [ ] **6.1**: Premium styling & animations
  - [ ] Custom Tailwind theme: premium color palette (HSL-based, not generic)
  - [ ] Glassmorphism utility classes
  - [ ] Micro-animation keyframes: fade-in, slide-up, shimmer, counter-animate
  - [ ] Custom scrollbar styling
  - [ ] Loading skeletons for all data components
  - [ ] Smooth page transitions
- [ ] **6.2**: Mobile responsiveness
  - [ ] Sidebar → bottom nav on mobile
  - [ ] Charts resize responsively
  - [ ] Touch-friendly interactions
  - [ ] Cards stack vertically on small screens
  - [ ] Test on multiple viewports (375px, 768px, 1024px, 1440px)
- [ ] **6.3**: Currency conversion engine
  - [ ] Seamless ₹/$ toggle in header
  - [ ] All values auto-convert using live forex rates
  - [ ] Persisted preference in user settings
- [ ] **6.4**: Privacy mode
  - [ ] Eye icon toggle in header
  - [ ] Blur all absolute financial figures
  - [ ] Keep percentage changes visible
  - [ ] Persisted preference in user settings
- [ ] **6.5**: SEO & meta tags
  - [ ] Title tags per page
  - [ ] Meta descriptions
  - [ ] Proper heading hierarchy (single h1 per page)
  - [ ] Semantic HTML5 elements
  - [ ] Unique IDs on interactive elements

---

## Phase 7: Testing & Deployment

- [ ] **7.1**: Verification
  - [ ] TypeScript compilation: `npx tsc --noEmit`
  - [ ] Convex schema validation: `npx convex dev`
  - [ ] Next.js production build: `npm run build`
  - [ ] Lint: `npm run lint`
- [ ] **7.2**: End-to-end testing
  - [ ] Auth flow: sign up → sign in → dashboard → sign out
  - [ ] Transaction CRUD: add → edit → delete
  - [ ] Market data sync: trigger → verify prices update
  - [ ] Import/export: upload CSV → verify → download
  - [ ] Privacy mode: toggle → verify blur
  - [ ] Currency toggle: INR ↔ USD → verify conversion
  - [ ] Calendar: navigate → click date → verify drawer
  - [ ] Reports: verify table → check XIRR → check insights
- [ ] **7.3**: Deploy
  - [ ] Deploy Convex to production: `npx convex deploy`
  - [ ] Deploy Next.js to Vercel
  - [ ] Configure environment variables on Vercel
  - [ ] Verify production build

---

## Data & API Integration Notes

### Finstack MCP (Indian Market Data — Primary)
- **Type**: MCP Server (Python-based, 95+ tools)
- **Coverage**: NSE/BSE stocks, mutual funds, F&O, sentiment, analytics
- **Usage**: Via MCP protocol for AI-assisted data fetching; also wrap key tools for direct API calls in Convex actions
- **Key Tools**: `get_stock_brief`, `get_stock_timeline`, `get_mf_overlap`, `analyze_portfolio`, `get_social_sentiment`

### Supplementary Free APIs
| API | Data | Auth | Notes |
|-----|------|------|-------|
| MFapi.in | Mutual Fund NAV | None | 6x daily updates, free |
| NPSNAV.in | NPS NAV | None | Free, historical data |
| Alpha Vantage | US Stocks | API Key | 25 req/day free tier |
| Frankfurter | Forex (INR/USD) | None | Free, ECB data |

### Data Architecture
```
Finstack MCP → (MCP Protocol) → AI Agent → Convex Actions → Convex DB
MFapi.in    → (REST API)      → Convex Actions → Convex DB
NPSNAV.in   → (REST API)      → Convex Actions → Convex DB
Alpha Vantage → (REST API)    → Convex Actions → Convex DB
Frankfurter → (REST API)      → Convex Actions → Convex DB
```

---

## File Structure Summary

```
wealth/
├── planning/
│   └── PLAN.md              ← You are here
├── data/
│   └── portfolio.xlsx        ← Real portfolio data
├── convex/                   ← Backend (Convex)
│   ├── schema.ts
│   ├── auth.config.ts
│   ├── users.ts
│   ├── portfolios.ts
│   ├── transactions.ts
│   ├── marketData.ts
│   ├── analytics.ts
│   ├── xirr.ts
│   └── crons.ts
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── globals.css
│   │   ├── (auth)/
│   │   └── (dashboard)/
│   ├── components/
│   │   ├── providers/
│   │   ├── dashboard/
│   │   ├── calendar/
│   │   ├── reports/
│   │   ├── transactions/
│   │   └── ui/
│   └── lib/
├── middleware.ts
├── .env.local
└── package.json
```
