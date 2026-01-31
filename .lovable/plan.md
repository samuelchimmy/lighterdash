

# LighterDash - Comprehensive Technical Documentation

## Table of Contents
1. Project Overview
2. Tech Stack
3. Application Architecture
4. Core Features & Components
5. Backend Services (Edge Functions)
6. Database Schema
7. API Integration (Lighter Protocol)
8. Data Flows
9. Admin & Export Tools
10. Development & Deployment

---

## 1. Project Overview

**LighterDash** is a community-built analytics dashboard for the Lighter decentralized trading platform. It provides real-time wallet tracking, market analytics, trade analysis, and various trading tools for Lighter protocol users.

**Live URL:** https://lighterdash.lovable.app

**Key Value Propositions:**
- Real-time wallet tracking with WebSocket connections
- AI-powered trade analysis from CSV uploads
- Multi-exchange support (Lighter, Nado, Hyperliquid)
- Platform-wide liquidation monitoring
- Futures trading calculators
- PDF/CSV export capabilities

---

## 2. Tech Stack

### Frontend Framework
```text
┌─────────────────────────────────────────────────────┐
│                    FRONTEND                          │
├─────────────────────────────────────────────────────┤
│  React 18.3.1          │ Core UI Library            │
│  Vite 5.4.19           │ Build Tool & Dev Server    │
│  TypeScript 5.8.3      │ Type Safety                │
│  React Router 6.30.1   │ Client-Side Routing        │
│  TanStack Query 5.83   │ Server State Management    │
└─────────────────────────────────────────────────────┘
```

### Styling & UI
```text
┌─────────────────────────────────────────────────────┐
│                  UI COMPONENTS                       │
├─────────────────────────────────────────────────────┤
│  Tailwind CSS 3.4.17   │ Utility-First CSS          │
│  Radix UI              │ Headless UI Primitives     │
│  shadcn/ui             │ Pre-built Components       │
│  Lucide React          │ Icon Library               │
│  HeroIcons             │ Additional Icons           │
│  next-themes           │ Dark/Light Mode Toggle     │
└─────────────────────────────────────────────────────┘
```

### Data Visualization
```text
┌─────────────────────────────────────────────────────┐
│                    CHARTS                            │
├─────────────────────────────────────────────────────┤
│  Recharts 2.15.4       │ Charts & Graphs            │
│  react-confetti        │ Celebration Animations     │
└─────────────────────────────────────────────────────┘
```

### Backend & Database
```text
┌─────────────────────────────────────────────────────┐
│                    BACKEND                           │
├─────────────────────────────────────────────────────┤
│  Supabase (Cloud)      │ PostgreSQL Database        │
│  Edge Functions        │ Serverless Backend Logic   │
│  Lovable AI Gateway    │ AI Integration             │
└─────────────────────────────────────────────────────┘
```

### Utilities
```text
┌─────────────────────────────────────────────────────┐
│                   UTILITIES                          │
├─────────────────────────────────────────────────────┤
│  PapaParse 5.5.3       │ CSV Parsing                │
│  jsPDF 3.0.3           │ PDF Generation             │
│  html2canvas           │ Image Export               │
│  date-fns 3.6.0        │ Date Manipulation          │
│  axios 1.13.2          │ HTTP Client                │
│  zod 3.25.76           │ Schema Validation          │
└─────────────────────────────────────────────────────┘
```

---

## 3. Application Architecture

### High-Level Architecture Diagram
```text
┌──────────────────────────────────────────────────────────────────────────────┐
│                              USER BROWSER                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                         React Application                               │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────────┐  │  │
│  │  │   Pages      │  │  Components  │  │   Hooks      │  │   Stores   │  │  │
│  │  │  - Index     │  │  - Dashboard │  │  - toast     │  │  - trade   │  │  │
│  │  │  - Analytics │  │  - Charts    │  │  - analysis  │  │    data    │  │  │
│  │  │  - Calculator│  │  - Tables    │  │  - mobile    │  │            │  │  │
│  │  │  - Liquidate │  │  - Forms     │  │              │  │            │  │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └────────────┘  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                    │                                          │
│                                    ▼                                          │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │                           lib/ Services                                 │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────────┐  │  │
│  │  │ lighter-api  │  │ csv-analyzer │  │ exchange-map │  │  cache-mgr │  │  │
│  │  │ (REST + WS)  │  │ (Parser)     │  │ (Detection)  │  │  (TTL)     │  │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └────────────┘  │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘
                                    │
            ┌───────────────────────┼───────────────────────┐
            ▼                       ▼                       ▼
┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
│   LIGHTER API       │  │   SUPABASE CLOUD    │  │   LOVABLE AI        │
│   (Mainnet)         │  │                     │  │   GATEWAY           │
├─────────────────────┤  ├─────────────────────┤  ├─────────────────────┤
│ REST Endpoints:     │  │ Edge Functions:     │  │ Gemini 2.5 Flash    │
│ - /accountsByL1Addr │  │ - analyze-patterns  │  │                     │
│ - /orderBookDetails │  │ - get-trade-insight │  │ Used for:           │
│ - /marketStats      │  │ - auto-map-headers  │  │ - Pattern Analysis  │
│ - /account          │  │                     │  │ - Trade Insights    │
│                     │  │ Database Tables:    │  │ - Column Mapping    │
│ WebSocket Channels: │  │ - liquidations      │  │                     │
│ - user_stats/{id}   │  │ - leaderboard       │  │                     │
│ - account_all/{id}  │  │ - trade_notes       │  │                     │
│ - trade/{market}    │  │ - trade_comments    │  │                     │
│ - market_stats/{id} │  │ - alert_preferences │  │                     │
└─────────────────────┘  └─────────────────────┘  └─────────────────────┘
```

### File Structure
```text
src/
├── pages/                    # Route Components
│   ├── Index.tsx             # Homepage + Wallet Tracker
│   ├── LighterAnalytics.tsx  # Market Analytics
│   ├── FuturesCalculator.tsx # Trading Calculators
│   ├── Liquidations.tsx      # Platform Liquidations
│   ├── TradeAnalyzer.tsx     # CSV Trade Analysis
│   ├── ColumnMapper.tsx      # Custom CSV Mapping
│   ├── CommunityHub.tsx      # Wallet Comparison
│   └── About.tsx             # About Page
│
├── components/               # Reusable Components
│   ├── Dashboard.tsx         # Main Wallet Dashboard
│   ├── analyzer/             # Trade Analysis Components
│   ├── calculators/          # Calculator Components
│   └── ui/                   # shadcn/ui Components
│
├── lib/                      # Core Libraries
│   ├── lighter-api.ts        # Lighter REST + WebSocket
│   ├── csv-trade-analyzer.ts # Trade Analysis Logic
│   ├── exchangeMappings.ts   # Exchange Detection
│   ├── markets.ts            # Market Symbol Resolver
│   ├── cache-manager.ts      # In-Memory Caching
│   ├── export-utils.ts       # CSV Export
│   ├── pdf-export.ts         # PDF Generation
│   └── image-export.ts       # Social Card Generation
│
├── hooks/                    # Custom React Hooks
│   ├── use-trade-analysis.ts # Trade Analysis Logic
│   ├── use-toast.ts          # Toast Notifications
│   └── use-mobile.tsx        # Responsive Detection
│
├── stores/                   # State Management
│   └── tradeDataStore.ts     # Temporary Trade Data Store
│
├── types/                    # TypeScript Definitions
│   └── lighter.ts            # Lighter API Types
│
└── integrations/supabase/    # Supabase Integration
    ├── client.ts             # Supabase Client
    └── types.ts              # Database Types
```

---

## 4. Core Features & Components

### 4.1 Wallet Tracker (Homepage)

**Flow Diagram:**
```text
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│  Enter      │     │  Validate    │     │  Get Account    │
│  Wallet     │────▶│  ETH Address │────▶│  Index from     │
│  Address    │     │  (0x...)     │     │  Lighter API    │
└─────────────┘     └──────────────┘     └─────────────────┘
                                                  │
                                                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                    WEBSOCKET CONNECTIONS                         │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │ user_stats/{id} │  │ account_all/{id}│  │account_all_     │  │
│  │                 │  │                 │  │ trades/{id}     │  │
│  │ - Portfolio     │  │ - Positions     │  │ - Trade History │  │
│  │ - Leverage      │  │ - Funding       │  │ - Volumes       │  │
│  │ - Margin        │  │ - Pool Shares   │  │                 │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                      DASHBOARD COMPONENTS                        │
├─────────────────────────────────────────────────────────────────┤
│  SummaryCard │ AccountStats │ PositionsTable │ TradesHistory   │
│  PnlChart    │ PortfolioChart │ PerformanceMetrics │ Alerts    │
└─────────────────────────────────────────────────────────────────┘
```

**Key Components:**
- `WalletInput.tsx` - Address input with validation
- `Dashboard.tsx` - Main dashboard orchestrator (~664 lines)
- `SummaryCard.tsx` - PnL summary with win rate
- `AccountStats.tsx` - Detailed account metrics
- `PositionsTable.tsx` - Open positions grid
- `TradesHistory.tsx` - Historical trades list
- `PnlChart.tsx` - PnL visualization over time

### 4.2 Universal AI Trade Analyzer

**Exchange Detection Flow:**
```text
┌─────────────────┐
│  Upload CSV     │
│  (Any Format)   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│               HEADER DETECTION ENGINE                        │
│  detectExchange(headers) → ExchangeDetectionResult          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌───────────────┐   ┌───────────────┐   ┌──────────────┐  │
│   │    LIGHTER    │   │     NADO      │   │ HYPERLIQUID  │  │
│   │  Headers:     │   │  Headers:     │   │  Headers:    │  │
│   │  Market,Side, │   │  Time,Market, │   │  time,coin,  │  │
│   │  Date,Size... │   │  Direction... │   │  dir,px...   │  │
│   └───────────────┘   └───────────────┘   └──────────────┘  │
│          │                   │                   │           │
│          │         70% Header Match Required     │           │
│          ▼                   ▼                   ▼           │
│   ┌───────────────────────────────────────────────────────┐ │
│   │  MATCH FOUND → Auto-map with exchange-specific mapper │ │
│   │  NO MATCH → Redirect to Column Mapper Page            │ │
│   └───────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
         │
         ▼ (If Unknown Format)
┌─────────────────────────────────────────────────────────────┐
│                   COLUMN MAPPER PAGE                         │
├─────────────────────────────────────────────────────────────┤
│  1. Call auto-map-headers Edge Function                     │
│  2. AI analyzes headers + sample data                       │
│  3. Pre-fills mapping suggestions with ✨ AI badge          │
│  4. User confirms/adjusts mappings                          │
│  5. Apply mapCustomToCSVTrade() transformation              │
└─────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                   ANALYSIS ENGINE                            │
│  analyzeAllTrades(trades: CSVTrade[]) → AnalysisResult      │
├─────────────────────────────────────────────────────────────┤
│  calculateKPIs()         │ Net PnL, Win Rate, Profit Factor │
│  analyzeBySide()         │ Long vs Short Performance        │
│  analyzeByRole()         │ Maker vs Taker Performance       │
│  analyzeByType()         │ Limit vs Market Performance      │
│  analyzeHourlyPatterns() │ Best Trading Hours               │
│  analyzeDailyPatterns()  │ Best Trading Days                │
│  analyzeByMarket()       │ Per-Asset Breakdown              │
│  calculateCumulativePnL()│ Equity Curve Data                │
└─────────────────────────────────────────────────────────────┘
```

**Standardized Trade Format (CSVTrade):**
```typescript
interface CSVTrade {
  date: Date;        // Trade timestamp
  market: string;    // Trading pair (e.g., "BTC-USD")
  side: 'Long' | 'Short';
  size: number;      // Position size
  price: number;     // Entry/exit price
  closedPnL: number; // Realized profit/loss
  fee: number;       // Trading fees
  role: 'Maker' | 'Taker';
  type: 'Limit' | 'Market';
}
```

### 4.3 Futures Calculators

**Calculator Types:**
```text
┌─────────────────────────────────────────────────────────────┐
│                    FUTURES CALCULATOR                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────┐     ┌─────────────────┐                │
│  │  PnL Calculator │     │ Target Price    │                │
│  │  Entry + Exit   │     │ Calculator      │                │
│  │  = Profit/Loss  │     │ PnL Goal → Price│                │
│  └─────────────────┘     └─────────────────┘                │
│                                                              │
│  ┌─────────────────┐     ┌─────────────────┐                │
│  │  Liquidation    │     │  Max Open       │                │
│  │  Price Calc     │     │  Calculator     │                │
│  │  Margin → Liq   │     │ Margin → Size   │                │
│  └─────────────────┘     └─────────────────┘                │
│                                                              │
│  ┌─────────────────┐                                        │
│  │  Open Price     │     All calculators support:           │
│  │  Calculator     │     - Long/Short toggle                │
│  │  Reverse calc   │     - Leverage slider (1-100x)         │
│  └─────────────────┘     - Dynamic market selection         │
└─────────────────────────────────────────────────────────────┘
```

### 4.4 Liquidation Monitor

**Real-Time Liquidation Tracking:**
```text
┌───────────────────────────────────────────────────────────────┐
│                 LIQUIDATION MONITOR                            │
├───────────────────────────────────────────────────────────────┤
│                                                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │              WebSocket: Trade Streams                    │  │
│  │  Subscribe to: trade/{marketId} for markets 1-10        │  │
│  │  Filter: type === 'liquidation' OR usd_amount > $10k   │  │
│  └─────────────────────────────────────────────────────────┘  │
│                            │                                   │
│                            ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │           LIVE PLATFORM FEED                             │  │
│  │  Real-time liquidation events across all markets        │  │
│  └─────────────────────────────────────────────────────────┘  │
│                            │                                   │
│                            ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │         SUPABASE: liquidations table                     │  │
│  │  - Store events for historical analysis                 │  │
│  │  - Realtime subscription for new inserts                │  │
│  └─────────────────────────────────────────────────────────┘  │
│                            │                                   │
│                            ▼                                   │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────────┐  │
│  │ Stats Cards   │  │ Live Feed    │  │ Heatmap Chart     │  │
│  │ Total Events  │  │ (Last 50)    │  │ Price vs Volume   │  │
│  │ Total Volume  │  │              │  │                   │  │
│  │ Avg Liq Size  │  │              │  │                   │  │
│  └───────────────┘  └───────────────┘  └───────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

---

## 5. Backend Services (Edge Functions)

### 5.1 analyze-patterns
**Purpose:** AI-powered pattern recognition from trade data
**Endpoint:** `supabase/functions/analyze-patterns`

```text
Input:
{
  trades: LighterTrade[],
  positions: Position[]
}

Processing:
1. Prepare trade summary with time metadata
2. Call Lovable AI (Gemini 2.5 Flash) with tool calling
3. Extract structured patterns via identify_patterns function

Output:
{
  patterns: [
    {
      name: string,
      description: string,
      conditions: string[],
      winRate: number,
      sampleSize: number,
      confidence: "low" | "medium" | "high",
      recommendation: string
    }
  ],
  summary: string,
  topRecommendations: string[]
}
```

### 5.2 get-trade-insight
**Purpose:** Generate personalized trading insights
**Endpoint:** `supabase/functions/get-trade-insight`

```text
Supported metric_types:
- side_analysis      → Long vs Short performance
- maker_taker        → Maker vs Taker profitability
- limit_market       → Limit vs Market order analysis
- time_pattern       → Time-based performance patterns
- market_performance → Per-market analysis
- overall_performance → Comprehensive KPI analysis

Output:
{
  insight: string  // 2-4 sentences of AI coaching
}
```

### 5.3 auto-map-headers
**Purpose:** AI-powered CSV column mapping
**Endpoint:** `supabase/functions/auto-map-headers`

```text
Input:
{
  userHeaders: string[],
  sampleData: Record<string, string>
}

Processing:
1. Construct prompt with standard fields schema
2. Call Lovable AI Gateway
3. Parse JSON response, handle markdown fences

Output:
{
  mappings: {
    date: string,     // User's date column header
    market: string,   // User's market column header
    side: string,     // User's side column header
    size: string,     // ...etc
    price: string,
    closedPnL: string,
    fee: string,
    role: string,
    type: string
  },
  success: boolean
}
```

---

## 6. Database Schema

```text
┌─────────────────────────────────────────────────────────────────────┐
│                        DATABASE TABLES                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  liquidations                                                        │
│  ├── id: uuid (PK)                                                  │
│  ├── wallet_address: string                                         │
│  ├── market_id: integer                                             │
│  ├── symbol: string                                                 │
│  ├── event_type: string ('liquidation' | 'deleverage')              │
│  ├── price: number                                                  │
│  ├── size: number                                                   │
│  ├── usdc_amount: number                                            │
│  ├── timestamp: number                                              │
│  ├── settlement_price: number (nullable)                            │
│  └── created_at: timestamp                                          │
│                                                                      │
│  leaderboard_entries                                                 │
│  ├── id: uuid (PK)                                                  │
│  ├── wallet_address: string                                         │
│  ├── display_name: string                                           │
│  ├── total_pnl: number                                              │
│  ├── total_trades: integer                                          │
│  ├── total_volume: number                                           │
│  ├── win_rate: number                                               │
│  ├── rank: integer                                                  │
│  ├── is_public: boolean                                             │
│  └── last_updated: timestamp                                        │
│                                                                      │
│  trade_notes                                                         │
│  ├── id: uuid (PK)                                                  │
│  ├── user_id: string (FK → auth.users)                              │
│  ├── wallet_address: string                                         │
│  ├── trade_id: string                                               │
│  ├── market_id: integer                                             │
│  ├── note: text                                                     │
│  ├── tags: string[]                                                 │
│  └── created_at / updated_at: timestamp                             │
│                                                                      │
│  trade_comments                                                      │
│  ├── id: uuid (PK)                                                  │
│  ├── user_id: string (FK → auth.users)                              │
│  ├── trade_id: string                                               │
│  ├── comment: text                                                  │
│  ├── likes: integer                                                 │
│  ├── parent_comment_id: uuid (nullable, self-FK)                    │
│  └── created_at / updated_at: timestamp                             │
│                                                                      │
│  alert_preferences                                                   │
│  ├── id: uuid (PK)                                                  │
│  ├── user_id: string (FK → auth.users)                              │
│  ├── wallet_address: string                                         │
│  ├── notify_on_liquidation: boolean                                 │
│  ├── notify_on_low_margin: boolean                                  │
│  ├── notify_on_large_pnl: boolean                                   │
│  ├── low_margin_threshold: number                                   │
│  ├── high_margin_threshold: number                                  │
│  └── pnl_change_threshold: number                                   │
│                                                                      │
│  backtest_results                                                    │
│  ├── id: uuid (PK)                                                  │
│  ├── user_id: string                                                │
│  ├── name: string                                                   │
│  ├── strategy_config: jsonb                                         │
│  ├── results_data: jsonb                                            │
│  ├── start_date / end_date: date                                    │
│  ├── total_return / win_rate / max_drawdown: number                 │
│  └── sharpe_ratio: number                                           │
│                                                                      │
│  copy_trading_signals                                                │
│  ├── id: uuid (PK)                                                  │
│  ├── provider_wallet: string                                        │
│  ├── provider_name: string                                          │
│  ├── total_pnl / win_rate / avg_trade_size: number                  │
│  ├── total_followers: integer                                       │
│  └── is_public: boolean                                             │
│                                                                      │
│  wallet_comparisons                                                  │
│  ├── id: uuid (PK)                                                  │
│  ├── user_id: string                                                │
│  ├── name: string                                                   │
│  └── wallet_addresses: string[]                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 7. API Integration (Lighter Protocol)

### REST Endpoints Used

| Endpoint | Purpose | Response |
|----------|---------|----------|
| `GET /api/v1/accountsByL1Address?l1_address=0x...` | Get account index from wallet | `{ sub_accounts: [{ index, l1_address, collateral }] }` |
| `GET /api/v1/account?by=index&value={id}` | Get account snapshot | `{ accounts: [{ positions, trades, collateral }] }` |
| `GET /api/v1/orderBookDetails` | Get all markets with order books | `{ order_book_details: [...] }` |
| `GET /api/v1/marketStats` | Get market statistics | `{ market_stats: [...] }` |

### WebSocket Channels

| Channel | Data Received |
|---------|---------------|
| `user_stats/{account_id}` | Portfolio value, leverage, margin, buying power |
| `account_all/{account_id}` | Positions, funding histories, pool shares |
| `account_all_trades/{account_id}` | Trade history with volumes |
| `account_all_orders/{account_id}` | Open orders |
| `account_tx/{account_id}` | Transaction history |
| `trade/{market_id}` | Live trades (used for liquidation detection) |
| `market_stats/{market_id}` | Live market stats |

### Data Normalization

```typescript
// Positions can come as object or array - normalize to array
normalizePositions(input: Record<string, Position> | Position[]): Position[]

// Trades can come as nested object - flatten and sort
normalizeTrades(input: Record<string, LighterTrade[]> | LighterTrade[]): LighterTrade[]

// Market stats have mixed snake/camel case - normalize
normalizeMarketStats(raw: any): MarketStats | null
```

---

## 8. Data Flows

### Wallet Connection Flow
```text
User enters wallet → Validate ETH address → Get account_index from REST API
    → Connect WebSocket → Subscribe to channels → Stream real-time updates
    → Update React state → Re-render Dashboard components
```

### Trade Analysis Flow
```text
User uploads CSV → PapaParse reads file → Detect exchange headers
    → (Match) Auto-map with exchange mapper → Analyze trades
    → (No Match) Store raw data → Redirect to Column Mapper
        → AI suggests mappings → User confirms → Transform data
        → Analyze trades → Display results
```

### Milestone Celebration Flow
```text
WebSocket receives user_stats update → Calculate current PnL
    → Compare with previous PnL reference
    → If milestone crossed (0, $100, $500, $1000):
        → Trigger confetti animation
        → Show toast notification
```

---

## 9. Admin & Export Tools

### Export Capabilities

| Type | Format | Data Included |
|------|--------|---------------|
| Positions Export | CSV | Symbol, Side, Size, Entry, Value, PnL, Liq Price |
| Trades Export | CSV | ID, Market, Type, Size, Price, Amount, Timestamp, Fees |
| Account Stats | CSV | Collateral, Portfolio, Leverage, Margin, Balance |
| All Data | CSV | Combined exports + Summary |
| PDF Report | PDF | Header, Account Summary, Positions Table, Recent Trades |
| Share Card | PNG | PnL, Account Value, Win Rate (Social-optimized) |
| Trade Analysis PDF | PDF | KPIs, Charts, Market Breakdown |

### Caching System

```typescript
class CacheManager {
  defaultTTL = 5 * 60 * 1000; // 5 minutes
  
  set<T>(key: string, data: T, ttl?: number)
  get<T>(key: string): T | null
  has(key: string): boolean
  invalidate(key: string)
  invalidatePattern(pattern: RegExp)
  clear()
  getStats() // Returns cache size and entry ages
}

// Usage with helper
const data = await cachedFetch('market-stats', () => api.getMarketStats());
```

---

## 10. Development & Deployment

### Local Development
```bash
npm install        # Install dependencies
npm run dev        # Start Vite dev server (port 5173)
npm run build      # Production build
npm run preview    # Preview production build
```

### Environment Variables
```text
VITE_SUPABASE_URL        # Supabase project URL
VITE_SUPABASE_PUBLISHABLE_KEY  # Supabase anon key
VITE_SUPABASE_PROJECT_ID # Supabase project ID
LOVABLE_API_KEY          # (Backend only) AI Gateway key
```

### Deployment
- Frontend deploys automatically via Lovable Cloud
- Edge Functions deploy automatically on file changes
- Database migrations managed through Lovable Cloud UI

### SEO Configuration
- Sitemap at `/sitemap.xml`
- Robots.txt with sitemap reference
- Structured data (JSON-LD) on homepage
- Open Graph and Twitter Card meta tags
- FAQ section with schema markup ready

---

## Appendix: Key Type Definitions

```typescript
// Account data types
interface UserStats {
  collateral: string;
  portfolio_value: string;
  leverage: string;
  available_balance: string;
  margin_usage: string;
  buying_power: string;
}

interface Position {
  market_id: number;
  symbol: string;
  position: string;
  avg_entry_price: string;
  position_value: string;
  unrealized_pnl: string;
  realized_pnl: string;
  liquidation_price: string;
  margin_mode: number;
}

interface LighterTrade {
  trade_id: number;
  market_id: number;
  size: string;
  price: string;
  usd_amount: string;
  type: string;
  timestamp: number;
}

// Analysis types
interface AnalysisResult {
  kpis: KPIMetrics;
  sideAnalysis: SideAnalysis;
  roleAnalysis: RoleAnalysis;
  typeAnalysis: TypeAnalysis;
  hourlyPatterns: HourlyPattern[];
  dailyPatterns: DailyPattern[];
  marketBreakdown: MarketBreakdown[];
  cumulativePnL: CumulativePnLPoint[];
  periodPnL: { period: string; pnl: number }[];
}
```

---

*Documentation generated for LighterDash v1.2.0*
*Last updated: January 2025*

