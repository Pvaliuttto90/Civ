# 401(k) Dialer

A single-file, **fully local** 401(k) contribution helper. Turn the dials, see the
tax / paycheck / retirement impact instantly, and get plain-English suggestions
about whether you're contributing too much, too little, and how to split Roth vs.
pre-tax.

## Why it exists

Common worries this answers:

- **Too much / not enough?** Live check against the IRS limit and the ~15% savings
  rule of thumb, plus a per-paycheck dollar figure.
- **Am I leaving free money on the table?** Flags any employer match you're not
  capturing and tells you the exact rate to dial to.
- **Roth vs. pre-tax ("red")?** A split slider plus bracket-aware guidance on which
  way to lean.
- **Social Security taxes?** Makes the often-missed point explicit: a pre-tax
  401(k) lowers your *income* tax but **not** your 6.2% Social Security or 1.45%
  Medicare (FICA) tax — those come out of your full salary either way.

## Privacy

Everything runs in your browser. There is **no server, no network call, no
analytics**. The optional "Save locally" button uses your browser's
`localStorage` only — the data stays on your device.

## How to use it

Just open the file — no install, no build:

```bash
# macOS
open 401k-calculator/index.html
# Linux
xdg-open 401k-calculator/index.html
# Windows
start 401k-calculator\index.html
```

Or double-click `index.html` in a file browser.

## What it computes

- Employee contribution (annual + per paycheck), split into Roth / pre-tax
- Employer match captured vs. left on the table
- IRS 2026 deferral-limit room (with 50+ and 60–63 catch-ups)
- Estimated federal + state income tax saved, and the FICA that is **not** saved
- Take-home pay reduction (your actual cash out the door)
- Projected balance at retirement (current balance + contributions, compounded)
- Rule-based suggestions tailored to your inputs

## 2026 figures used

| Item | Value |
|---|---|
| Employee deferral limit | $24,500 |
| Catch-up (age 50–59, 64+) | +$8,000 → $32,500 |
| Super catch-up (age 60–63) | +$11,250 → $35,750 |
| Combined employee+employer (415(c)) | $72,000 ($80,000 with catch-up) |
| Mandatory Roth catch-up trigger | prior-year wages > $150,000 |
| Social Security wage base | $184,500 @ 6.2% |
| Medicare | 1.45% (+0.9% over $200k single / $250k joint) |
| Standard deduction | $16,100 single / $32,200 MFJ / $24,150 HoH |

Sources: IRS Rev. Proc. 2025-32, IRS Notice 2025-67, SSA 2026 fact sheet.

## Disclaimer

Educational estimates only, intentionally simplified (no NIIT, no IRA modeling,
no Social Security benefit projection, flat state-rate assumption). This is not
tax or investment advice — verify current limits and confirm specifics with a
professional and your plan documents before acting.
