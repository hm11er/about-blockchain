# Bitget RWA Platform — Naming Strategy

## Platform Name

| Option | Name | Notes |
|--------|------|-------|
| Brand Extension | **Bitget RWA** / **Bitget Assets** | Leverages existing brand recognition |
| Sub-brand | **BitRWA** | Concise, highlights RWA focus |
| Real Assets | **Bitget Real** | Emphasizes real-world assets |

---

## US Stock Ticker Convention

### Recommended: lowercase `b` prefix

```
bAAPL   bTSLA   bNVDA   bGOOGL   bMSFT
```

**Rationale:**
- `b` = Bitget — strong brand binding
- Consistent with industry norms: Mirror Protocol (`mAAPL`), Backed Finance (`bIBIT`)
- Short and gas-efficient for on-chain use

### Comparison of Options

| Format | Example | Verdict |
|--------|---------|---------|
| `b` prefix | `bAAPL` | ✅ **Recommended** — concise, branded |
| `.BG` suffix | `AAPL.BG` | ✅ Exchange-style, suitable for CEX display |
| `t` prefix | `tAAPL` | Neutral, generic, no brand differentiation |
| `-RWA` suffix | `AAPL-RWA` | Descriptive but long |
| `x` prefix | `xAAPL` | Overused by other projects — avoid |

---

## Two-Layer Naming System

| Layer | Format | Usage |
|-------|--------|-------|
| On-chain token | `bAAPL` | Smart contract token symbol |
| Platform trading pair | `AAPL.BG` | Exchange UI display (similar to `AAPL.NASDAQ`) |

This separates on-chain asset identity from platform trading pair display, keeping both layers logically clean.

---

## Industry Reference

| Platform | Prefix/Suffix | Example |
|----------|---------------|---------|
| Mirror Protocol | `m` prefix | `mAAPL` |
| Synthetix | `s` prefix | `sTSLA` |
| Backed Finance | `b` prefix | `bIBIT` |
| Dinari | `/d` suffix | `AAPL/d` |
| **Bitget RWA** | **`b` prefix** | **`bAAPL`** |
