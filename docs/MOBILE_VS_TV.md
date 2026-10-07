# Mobile vs Android TV

Hangman ships as two Flutter applications that share an application ID and a Play listing. The Mobile app was built as a touch-first port of the TV app: the TV app was the reference for behaviour, and a parity matrix in the Mobile project maps every TV capability to its Mobile counterpart. This document compares the two using what is observable in both codebases.

<table>
  <tr>
    <td align="center"><img src="../assets/screenshots/hangman-mobile-gameplay.webp" width="200" alt="Mobile gameplay"/><br/><sub><b>Mobile</b>: real screenshot (portrait, touch)</sub></td>
    <td align="center"><img src="../assets/artwork/hangman-tv-launcher-banner.webp" width="320" alt="TV launcher banner"/><br/><sub><b>Android TV</b>: launcher artwork (not a screenshot)</sub></td>
  </tr>
</table>

## Summary

| Dimension | Mobile | Android TV |
|---|---|---|
| Orientation | Portrait | Landscape (sensor-based) |
| Manifest posture | Standard phone app | Leanback launcher, banner, touchscreen not assumed |
| Primary input | Touch | Remote D-pad and select; gamepad A also activates |
| Navigation model | Screens, lists and grids sized for thumbs; first-run coach-mark tour | Focus traversal; every control is a focusable widget |
| Keyboard | 26-key on-screen keyboard, tap to guess | 26-key on-screen keyboard grid, moved by D-pad with explicit focus links |
| Game rules | Framework-free classes with unit tests | Inline in the gameplay screen state |
| Multiplayer | Pass-and-play, 2 to 6, rotation in a tested class | Same rules, rotation tracked inline |
| Persistence | Settings, hints, unlocks, leaderboard, plus an in-progress round | Settings, hints, unlocks, leaderboard |
| Process resilience | Single-player round restored after the OS kills the app | No equivalent; not needed on TV |
| Accounts and sync | Google and Apple sign-in, claimed player ID, leaderboard sync | None |
| Ads | Mediation SDK, remote per-placement control, app-open ad | Unity Ads |
| Billing | One store-agnostic layer | Plugin for hints, native manager for categories |
| Notifications | Push with validated payload routing, in-app update | None |
| Telemetry | Event taxonomy with screen, journey, scroll, interaction and game analytics | Throttled, de-duplicated focus and remote analytics |
| Localisation | 20 languages | Not localised |
| Tests | Rules, persistence, billing, analytics, widgets | Analytics |

## Input architecture

### Mobile
Touch targets are laid out in single-column lists sized for portrait. The gameplay keyboard is tap-driven. A coach-mark tour explains the main menu on first run.

### Android TV
Every actionable control is a focusable widget with a visible focus state and a shared activation shortcut map. The gameplay screen defines explicit focus links: moving down from the back button reaches the hint button, and moving down again lands on the keyboard. The keyboard remembers the last top-row key that had focus, so moving up to the hint button and back down returns to the same key instead of the first one. The gameplay keyboard and the leaderboard list generate many focus events, so analytics ignore them per-press and aggregate instead.

## What is shared

- The word bank: nine categories by four difficulty tiers, with the first three categories free and anti-repeat memory.
- Game modes: Easy, Medium, Hard, Kids and Timed with the same presets.
- Hints: a daily free hint and five consumable bundles.
- Category unlocks: six non-consumable products, plus a revive-by-ad rule once per round.
- Product identifiers and the application ID.

## What differs by design

- **Rules in widget vs domain layer.** TV inlines the round state machine in a widget; Mobile extracted it into pure Dart classes so it can be tested and reused for single-player and multiplayer.
- **Billing.** TV split billing into the Play plugin (hints) and a custom native manager (categories). Mobile unified both behind one service built on the plugin.
- **Ads.** TV uses Unity Ads. Mobile moved to a mediation SDK with Firestore-controlled placements and an app-open ad.
- **Lifecycle.** Phones can kill a backgrounded app at any time, so Mobile snapshots the in-progress round.
- **Social.** Mobile adds a claimed leaderboard identity and cloud sync.

## Trade-offs

Porting kept feature parity cheap, but the two codebases now diverge: rules are tested on Mobile and not on TV, and the TV app still contains several ad-hoc focus widgets that predate its shared button widget. Extracting the domain layer into a package shared by both apps would remove that drift.
