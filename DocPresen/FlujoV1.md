   Polymarket Gamma API (REST público)
            │
            │  cada 30s
            ▼
   ┌────────────────────┐
   │   poller (async)   │
   └────────────────────┘
            │
            ├──► PostgreSQL: INSERT en book_snapshots
            │
            ├──► Redis:      SET book:{condition_id} (TTL 60s)
            │
            ▼
   ┌────────────────────┐
   │     orchestrator   │
   └────────────────────┘
            │
            │  1. load_snapshots(últimos 30 min)
            ▼
   ┌────────────────────┐
   │  feature calculator│  → mid_price, spread, Δp 1m/5m, vol_z…
   └────────────────────┘
            │
            ▼
   ┌────────────────────┐
   │ overreaction edge  │  → EMA(mid) vs market_price, sigma>3?
   └────────────────────┘
            │
            │  Si sigma >= 3:
            ▼
   ┌────────────────────┐
   │ probability engine │  → p_fair = EMA(mid)
   └────────────────────┘
            │
            ▼
   ┌────────────────────┐
   │ Kelly sizer (κ.15) │  → shares + notional_usd
   └────────────────────┘
            │
            ▼
   ┌────────────────────┐
   │   risk engine      │  → ¿kill-switch? ¿MIN_EDGE? ¿MAX_RISK?
   └────────────────────┘
            │
            │  Si accepted:
            ▼
   ┌────────────────────┐
   │  paper execution   │  → calcula slippage, inserta PaperFill,
   │                    │    upserta PaperPosition
   └────────────────────┘
            │
            ├──► PostgreSQL: INSERT signals, fills_paper, portfolio_state
            │
            └──► Redis:      XADD umbra:signals (stream auditado)