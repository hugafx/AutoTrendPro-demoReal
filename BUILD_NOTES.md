# v2.5 build notes

- Preserved v2.3 public market-data WebSocket and reconnect system.
- Added independent `analyzeSniper()` engine.
- Added Auto Execution UI and authenticated Deriv OTP WebSocket.
- Added proposal/buy workflow for MULTUP/MULTDOWN.
- Added execution gates, duplicate protection and daily limits.
- No credentials are embedded in the source.
- Token is not persisted.
- Real Auto requires explicit confirmation.
