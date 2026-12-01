# Tide & Treasure Slots

Tide & Treasure Slots is a self-contained ocean-themed slot-machine game for
the browser. It uses a retro coastal presentation, animated reels, Web Audio
sound effects, and local browser state.

**Live app:** https://dacameragirl.github.io/ocean-slots/

## Implemented features

- Three animated reels with weighted ocean symbols.
- Bet choices of $1, $5, $10, $25, and $50.
- Triple-symbol payout multipliers for each symbol.
- Double-Neptune payout at 2x the selected bet.
- Max-bet control, spin button, keyboard activation with the Space bar, and
  visible win/loss feedback.
- Balance, selected bet, and spin count saved in `localStorage`.
- Local reset to a starting balance of $500.
- Responsive ocean-themed interface with bubbles and animated reel effects.
- Web Audio-generated controls and win sounds.

These values are **arcade credits** for the demo. The app does not use real
money, payments, accounts, or a backend.

## Run locally

The project has no dependency or build step:

```bash
git clone https://github.com/DaCameraGirl/ocean-slots.git
cd ocean-slots
python -m http.server 8000
```

Open `http://localhost:8000` in a browser.

## Repository contents

| File | Purpose |
| --- | --- |
| `index.html` | Complete interface, game logic, styling, and symbol configuration |
| `pulse.js` | Optional site-usage counter client |

The GitHub Pages deployment serves the repository root directly. No application
build artifacts or package installation are required.

## Privacy

The browser stores the demo balance, bet, and spin count in `localStorage`.
It can reset those values with the **reset $500** link.

The optional `pulse.js` counter sends page and usage events to the configured
Pulse endpoint unless analytics are disabled by the user's opt-out setting,
supported privacy signals, or local/private browsing context. The counter
script does not add credentials to its requests.

## Status

This is a small browser demo rather than a regulated or real-money gaming
application. No gameplay automation, external API integration, automated tests,
or license file is included in the repository.
