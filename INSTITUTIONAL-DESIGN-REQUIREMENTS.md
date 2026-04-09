# Kephlex Website — Institutional Design Requirements

**From:** Kevin (via Claudia)
**To:** Fix Agent (a9c40c9db6cbd0bbf) / Next agent handling website
**Date:** 2026-04-09
**Priority:** HIGH — apply on top of all 20 functional fixes already completed

---

## REQUIREMENT: Premium Institutional Investment Trading Firm Aesthetic

The website must look like a **premium institutional investment trading firm** — Bloomberg Terminal meets Goldman Sachs research portal. **Do NOT make it look like a crypto trading app or retail trading platform.**

### Guiding principle
Institutional = clean, data-dense, professional, dark, monospace numbers. Every design choice should feel like it belongs in a prime brokerage terminal or a Goldman Sachs research portal.

---

## Specific Requirements

### 1. Color Scheme
- Keep `--bg:#0a0a0f` (already correct)
- Ensure the overall palette stays dark and professional
- No bright gradients, no retail-style neon glow effects that feel "crypto app"

### 2. Typography — Tighter & More Institutional
- Inter font is being loaded (Fix 7 already done) — USE IT everywhere
- Headlines: tighter letter-spacing (`.04em` negative), heavier weight (700-800), feel like a Goldman research report header — NOT a startup landing page
- Body text: slightly smaller, more compact line-height (1.4-1.5 range)
- All numbers and data values: use `font-family: 'JetBrains Mono', 'SF Mono', 'Cascadia Code', monospace` — monospace numbers throughout the entire data display
- Label text: uppercase, tight letter-spacing (`.08em`), smaller font size (`.7rem`)

### 3. Signal Cards — Bloomberg Terminal Style
- Clean data density, no wasted space
- Subtle 1px borders, no rounded corners (or very subtle: `border-radius: 4px` max)
- Monospace numbers for all price/percentage data
- Column-aligned data layout
- Remove any decorative elements that don't convey data
- Use subtle `rgba(255,255,255,0.04)` backgrounds instead of colored backgrounds for cards
- Hover state: only border color change, no `transform: translateY` — institutional UIs don't bounce

### 4. Stats Bar — Prime Brokerage Dashboard
- P&L numbers in green (#00c853) / red (#ff1744) — high contrast, no opacity
- Win rate should be prominent — larger number, labeled "WIN RATE"
- Clean grid layout with clear data hierarchy
- Labels in ALL CAPS with tight letter-spacing
- Remove card hover transform effects — keep it static and professional

### 5. Nav — Firm Navigation Bar
- Add "Research" and "Intelligence" to nav links alongside existing items
- Nav should feel like a financial firm's internal portal navigation
- Slightly smaller nav links (`.78rem`)
- Add a subtle right-side divider before any CTA buttons
- Use `letter-spacing: .03em` on nav links
- Nav logo: "KEPHLEX" in uppercase with a subtle monospace feel

### 6. Hero Section — Institutional Language
- Replace "AI-Powered Trading Signals" → **"Institutional Signal Intelligence"**
- Title: should feel like a Bloomberg product or Goldman research portal header
- Tagline should sound like a Bloomberg product description — something like: "Multi-source signal confluence across 80+ instruments. Regime-aware. Conviction-weighted. Proprietary."
- Remove any startup-y language ("cutting-edge", "powerful", etc.)
- The hero status pills should be labeled more institutionally: "REGIME: BEAR CRISIS" not just "BEAR CRISIS"

### 7. Signal Table Headers — Proper Financial Column Headers
Replace generic headers with proper financial column headers:
- "Instrument" (not "Ticker")
- "Rating" (not "Signal")
- "Conviction" (not "Confidence")
- "Entry"
- "Stop"
- "Target"
- "R/R" (not "Risk/Reward")
- "Setup" (not "Pattern")
- "Stage"

### 8. Market Intelligence Section
Add a new section **below the signals table** titled **"MARKET INTELLIGENCE"** styled like a Bloomberg market summary strip:

```
┌─ MARKET INTELLIGENCE ─────────────────────────────────────────────────────────┐
│  MARKET REGIME    │  FEAR & GREED    │  BTC STAGE       │  ALT SEASON PHASE   │
│  ● BEAR CRISIS    │  11 — EXT FEAR   │  Stage 2 ▲       │  BTC DOMINANCE      │
└───────────────────────────────────────────────────────────────────────────────┘
```

- Dark background (`var(--surface)`)
- 1px border (`var(--border)`)
- 4-column grid
- Each cell: label in uppercase + monospace value
- Regime badge: colored dot + text (red for CRISIS/BEAR, green for BULL)
- Pull data from existing JS variables already set by `loadLiveData()`
- Section ID: `#market-intelligence`

### 9. Footer — Firm-Style Footer
Replace any existing footer (or add if none exists) with:

```
Kephlex Capital Research  |  Proprietary & Confidential  |  © 2026
```

- Dark background (`#080810` or similar — slightly darker than `--bg`)
- 1px top border (`var(--border)`)
- Centered text
- Small font (`.72rem`)
- `color: var(--text-dim)`
- `letter-spacing: .04em`
- All uppercase
- Use `new Date().getFullYear()` for the year in JS, or hardcode 2026

### 10. Position Cards — Prime Brokerage Position Summary
- Tight, data-dense layout
- Professional 1px borders (no glow, no shadow)
- `border-radius: 4px` (not 12px)
- Ticker in monospace, uppercase, larger weight
- Stats in two-column grid: Entry / Current, Stop / Target, P&L / Stage
- P&L: green if positive, red if negative — monospace, no opacity
- Remove decorative hover transform effects

---

## Implementation Notes

- All 20 functional fixes (agent a9c40c9db6cbd0bbf) are already applied — do NOT revert them
- Only change styling/CSS, language/copy, and add the Market Intelligence section + footer
- The data pipeline is already working — this is purely a design/UX pass
- After changes, run: `node --check` on extracted JS to verify no syntax errors
- Commit with message: `style: institutional design pass — Bloomberg/Goldman aesthetic`

---

## Definition of Done

- [ ] Hero says "Institutional Signal Intelligence"
- [ ] Nav has "Research" and "Intelligence" links
- [ ] Signal table has proper financial column headers
- [ ] All numbers are in monospace font
- [ ] Market Intelligence section exists below signals table
- [ ] Footer shows "Kephlex Capital Research | Proprietary & Confidential | © 2026"
- [ ] No startup-y language anywhere on the page
- [ ] Cards/hover effects are static (no bouncing/floating)
- [ ] Overall feel: Bloomberg Terminal meets Goldman Sachs research portal
