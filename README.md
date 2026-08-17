# AutoTrade Pro v2.5 — Dual Strategy + Auto Execution

This build keeps the existing Current Strategy engine and adds a separate Sniper engine. Both use the same public live market feed but produce independent results.

## Automatic execution
The Auto tab supports authenticated Deriv execution for eligible synthetic symbols using `MULTUP` / `MULTDOWN` contracts.

- Default: OFF
- Demo Auto and Real Auto modes
- Current-only, Sniper-only, Either, or Both-must-agree gates
- Fixed stake and multiplier controls
- Maximum trades/day
- Maximum stake/trade
- Local daily loss guard
- Duplicate-signal protection
- Authenticated OTP WebSocket
- Automatic order proposal → buy → open-contract monitoring
- Token is session-only and is not saved to localStorage

The chart strategy Entry/SL/TP remain analytical levels. For multiplier contracts, broker-side protection is monetary and must not be misrepresented as the chart price SL/TP.

## Important
Test Demo Auto extensively before enabling Real Auto. Real trading can lose money.
