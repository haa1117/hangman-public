<div align="center">

<img src="assets/branding/app-icon.png" alt="Hangman app icon" width="110" />

# Hangman

**A word-guessing game engineered for two interaction environments: a touch-first Mobile app and a remote-controlled Android TV app that share one game design.**

**Android Mobile · Android TV**<br/>
Flutter · Dart · Firebase · Play Billing · D-pad focus architecture

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Android TV](https://img.shields.io/badge/Android%20TV-D9822B?logo=androidtv&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![For sale](https://img.shields.io/badge/Product-For%20sale-7C4DFF)

<img src="assets/artwork/hangman-store-feature-graphic.webp" width="640" alt="Hangman store feature graphic: promotional artwork" />
<br/><sub><b>Product artwork</b>: store feature graphic (promotional artwork, not a screenshot).</sub>

</div>

---

## Get the App

<p>
  <a href="https://play.google.com/store/apps/details?id=com.futurewatch.hangman"><img alt="Get it on Google Play" src="https://img.shields.io/badge/Google%20Play-Get%20the%20app-414141?style=for-the-badge&logo=googleplay&logoColor=white" /></a>
</p>

The Play listing is titled "Hangman TV: Word Multiplayer". Mobile and TV share the same application ID.

<!-- fw-sale:start -->
## Reach & Availability

| | |
|---|---|
| **Product sale** | This is a Future Watch product and it is **available to buy or license** for your own business. [Ask about buying Hangman TV](https://futurewatch.co/contact?type=product&ref=hangman) or email [hassanalialvi1117@gmail.com](mailto:hassanalialvi1117@gmail.com). |
<!-- fw-sale:end -->

## Product at a Glance

| | |
|---|---|
| **What it is** | Classic hangman with categories, difficulty tiers, hints, timed rounds and local multiplayer |
| **Platforms** | Android Mobile (portrait, touch) and Android TV (landscape, remote). The Mobile project also contains an iOS target |
| **Content** | 9 word categories across 4 difficulty tiers; the first 3 categories are free |
| **Modes** | Easy, Medium, Hard, Kids, Timed (30 to 120 seconds); pass-and-play for 2 to 6 players |
| **Economy** | Daily free hint, hint bundles, category unlocks, Pro subscription, revive by rewarded ad |
| **Mobile code** | About 49k lines of Dart across game rules, persistence, billing, ads, notifications, analytics and UI |
| **TV code** | About 15k lines of Dart, with a Kotlin billing manager and native sound pool |
| **Languages** | 20 on Mobile |

## One Game. Two Interaction Models.

<p align="center">
  <img src="assets/diagrams/platform-overview.svg" alt="Platform overview: Mobile app, shared product design, Android TV app" width="900" />
</p>

| | Mobile | Android TV |
|---|---|---|
| **Input** | Touch | Remote D-pad and select |
| **Orientation** | Portrait | Landscape |
| **Navigation** | Screens with touch targets and a first-run coach-mark tour | Focus traversal with explicit focus links and a 26-key on-screen keyboard grid |
| **Game logic** | Extracted into framework-free, unit-tested classes | Inline in the gameplay screen state |
| **Resilience** | Single-player round restored after the OS kills the process | Not needed on TV; no equivalent |
| **Ads** | Ad mediation, remotely controlled per placement | Unity Ads |
| **Billing** | One store-agnostic layer for hints, categories and Pro | Hints through the Play plugin; categories through a native manager |
| **Telemetry** | Event taxonomy, screen and journey analytics | Throttled, de-duplicated focus and remote analytics |
| **Social** | Claimed player ID, leaderboard sync when signed in | Local leaderboard |

Full comparison: [docs/MOBILE_VS_TV.md](docs/MOBILE_VS_TV.md).

## Product Artwork (Android TV)

No Android TV screenshots are included. The two images below are production artwork for the TV listing and launcher.

<table>
  <tr>
    <td align="center"><img src="assets/artwork/hangman-store-feature-graphic.webp" width="420" alt="Store feature graphic"/><br/><sub><b>Store feature graphic</b><br/>Promotional artwork (not a screenshot)</sub></td>
    <td align="center"><img src="assets/artwork/hangman-tv-launcher-banner.webp" width="300" alt="TV launcher banner"/><br/><sub><b>TV launcher banner</b><br/>Launcher artwork (not a screenshot)</sub></td>
  </tr>
</table>

## Live Product Showcase (Mobile)

Real screenshots from the Android Mobile app.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/hangman-mobile-categories.webp" width="190" alt="Category selection with locked categories"/><br/><sub><b>Categories</b><br/>First 3 free</sub></td>
    <td align="center"><img src="assets/screenshots/hangman-mobile-gameplay.webp" width="190" alt="Gameplay with word slots, hint button, lives and keyboard"/><br/><sub><b>Gameplay</b><br/>Lives, hint, keyboard</sub></td>
    <td align="center"><img src="assets/screenshots/hangman-mobile-win.webp" width="190" alt="Win screen with confetti and score"/><br/><sub><b>Win</b><br/>Score and next level</sub></td>
    <td align="center"><img src="assets/screenshots/hangman-mobile-multiplayer-players.webp" width="190" alt="Player count selection for 2 to 6 players"/><br/><sub><b>Multiplayer</b><br/>2 to 6 players</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/hangman-mobile-hint-bundles.webp" width="190" alt="Hint bundles"/><br/><sub><b>Hint bundles</b><br/>Consumables</sub></td>
    <td align="center"><img src="assets/screenshots/hangman-mobile-pro-paywall.webp" width="190" alt="Hangman Pro paywall"/><br/><sub><b>Pro</b><br/>Monthly or yearly, trial</sub></td>
    <td align="center"><img src="assets/screenshots/hangman-mobile-player-id.webp" width="190" alt="Player ID and sign-in"/><br/><sub><b>Player ID</b><br/>Leaderboard name, optional sign-in</sub></td>
    <td align="center"><img src="assets/screenshots/hangman-mobile-main-menu-tour.webp" width="190" alt="Main menu with first-run tour"/><br/><sub><b>Main menu</b><br/>First-run tour</sub></td>
  </tr>
</table>

## Key Features

- **Game.** A framework-free round state machine with lives, hints, scoring and a perfect-round bonus; five difficulty modes including a timed mode with presets.
- **Content.** Nine categories by four difficulty tiers, with anti-repeat memory so words do not come back immediately.
- **Multiplayer.** Local pass-and-play with turn rotation, per-player scoring, standings and tie handling.
- **Hints and economy.** A free hint each day, five hint bundles, six category unlocks, and a Pro subscription that removes ads and unlocks everything.
- **Leaderboard.** Local history with Today, This Week and All-Time filters; on Mobile it syncs to the cloud when signed in, with a unique claimed player ID.
- **TV.** Every control reachable by D-pad, an on-screen keyboard grid, remote sound feedback and Leanback launcher support.

## Engineering Highlights

### Dropped remote input and focus on TV
- **Problem:** a hangman keyboard has 26 keys, and a remote can only move focus up, down, left and right. A purely geometric focus search would send the user to the wrong key or lose focus between the keyboard and the buttons above it.
- **Approach:** explicit focus links between the back button, the hint button and the keyboard grid, with the last-focused top key remembered so returning from the hint button lands where the user left. All controls share an activation shortcut map for select, enter, numpad enter and a gamepad button.
- **Outcome:** the keyboard is traversable predictably with a remote, and every control activates the same way.

### Telemetry that cannot flood on a remote
- **Problem:** scanning a keyboard grid or a long leaderboard generates a focus event per D-pad press. Logging each one would flood analytics and could hurt remote responsiveness.
- **Approach:** sound feedback fires on every focus change, but analytics fire only for meaningful transitions between stable control IDs, with a dedupe window for key repeat and separate aggregation for high-volume widgets.
- **Outcome:** useful navigation data without per-press event spam.

### Pulling game rules out of the widget
- **Problem:** on TV the round state, scoring and turn rotation live inside the gameplay screen state, which is hard to test and easy to let drift between single-player and multiplayer.
- **Approach:** the Mobile port extracted the rules into framework-free classes (round, word bank, multiplayer match, scoring constants) with unit tests, and every TV feature was mapped to a Mobile counterpart in a parity matrix.
- **Outcome:** one place defines the rules, and tests cover them once.

### Surviving a killed process
- **Problem:** phones evict backgrounded apps at any time, and a round held only in memory is lost.
- **Approach:** the in-progress single-player round is snapshotted and restored from the splash screen. Multiplayer is deliberately out of scope because restoring it needs substantially more state.
- **Outcome:** a single-player round resumes where the player left off after the process is killed.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

```mermaid
flowchart TD
    subgraph Shared design
        W[Word bank<br/>9 categories x 4 tiers]
        R[Round rules<br/>lives, hints, scoring]
        E[Economy<br/>hints, unlocks, Pro]
    end
    subgraph Mobile
        MU[Touch screens] --> MD[Domain layer<br/>pure Dart]
        MD --> MP[(Local persistence)]
        MP <--> MS[Leaderboard sync<br/>Firestore]
        MU --> MA[Ads + billing + push]
    end
    subgraph TV
        TU[Focus-driven screens] --> TG[Gameplay state<br/>inline]
        TU --> TF[Focus analytics<br/>throttled]
        TG --> TA[Unity Ads + billing]
    end
    W --> MD
    W --> TG
    R --> MD
    R --> TG
    E --> MA
    E --> TA
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Mobile | Android TV |
|---|---|---|
| App | Flutter / Dart 3 | Flutter / Dart 3 |
| Persistence | `shared_preferences` (settings, hints, unlocks, leaderboard, in-progress round) | `shared_preferences` |
| Ads | Ad-mediation SDK, Firestore remote config with kill switch | `unity_ads_plugin` |
| Billing | `in_app_purchase` | `in_app_purchase` plus Kotlin billing manager |
| Firebase | Core, Analytics, Crashlytics, Performance, Messaging, Auth, Firestore | Core, Analytics |
| Sign-in | Google, Apple | None |
| Audio | `audioplayers` with generated tones | Native `SoundPool` and audio service |
| Localisation | Generated, 20 languages | Not localised |
| Tests | Rules, persistence, billing, analytics, widgets | Analytics |

## Documentation

| Read | For |
|---|---|
| [Mobile vs Android TV](docs/MOBILE_VS_TV.md) | The central engineering comparison |
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | End-to-end write-up |
| [Architecture](docs/ARCHITECTURE.md) | Layers, flows and diagrams |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Product overview](docs/PRODUCT_OVERVIEW.md) | Gameplay, content and screens |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |

## Source Code

This repository is a portfolio showcase for a production application. Production source code is maintained privately. See [RIGHTS.md](RIGHTS.md) for usage terms.
