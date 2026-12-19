# Poker Night Companion

A standalone, local-first tournament clock and record keeper for private home poker nights.

## Getting started

Open `index.html` in a browser. Add regular players from the Games tab, create or select a night, select the participants and enter the buy-in amount. Record the actual results and any transfers already made.

## Current version — Rev 2

- Configurable blind timer, starting stacks, chip values and maximum blinds
- Add 30 seconds; optionally pause at each blind change
- Player list, game records, buy-in counts, winners and prize totals
- Settlement balances and manually recorded partial payments
- Historical results and cumulative net results chart
- JSON backup and restore

## Data and privacy

The public source contains no actual player names, game results, or payment links. Records and settings are stored locally by the browser. Export a backup from the original app before moving to a different browser, device or web origin, and restore it in the new copy. Keep backups private; they can include player names and financial records. No bank credentials, payment processing or live multiplayer service is included.

## Roadmap (proposed, not implemented)

- Upfront deposits and cash-out tracking, with optional session limits
- Private authenticated shared session and phone-friendly player view
- Optional external payment request links (subject to provider terms; manual confirmation)
- Spotify playback controls
- Additional tablet and mobile testing

## Test

Run `node test-logic.cjs` from the repository root. This checks the standalone scripts with a lightweight DOM substitute, including basic calculation and timer behavior; full browser and device testing is still needed.
