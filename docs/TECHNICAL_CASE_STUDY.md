# Technical Case Study: Hangman

An engineering write-up of Hangman as a product delivered to two environments: a touch-first Android Mobile app and an Android TV app. It is based on read-only inspection of both production codebases. No production source is reproduced; descriptions are deliberately high level.

## 1. Product context

Hangman is a deliberately simple game, which makes it a clean vehicle for a cross-environment engineering study. The same rules, content and economy run on a phone held in portrait and on a TV driven by a remote with four arrow keys. Most of the interesting decisions concern input, structure and platform services rather than the game itself.

The TV app came first and was the behavioural reference. The Mobile app is a port, documented with a parity matrix, a verification report and a release checklist.

## 2. Requirements that shaped the design

| Area | Requirement |
|---|---|
| Input | Touch on phones; D-pad and select on TV; no touch assumption on TV |
| Content | Nine categories by four difficulty tiers, anti-repeat, three free categories |
| Modes | Easy, Medium, Hard, Kids, Timed; local multiplayer for 2 to 6 |
| Economy | Daily hint, hint bundles, category unlocks, Pro; rewarded ads |
| Resilience | Phones may kill the app mid-round |
| Reach | Many languages on Mobile |
| Observability | Analytics that stay useful and bounded on a remote |

## 3. Mobile architecture

Structured in layers: pure-Dart **domain** (round, word bank, multiplayer match, scoring rules), **data** (preference-backed settings, hints, unlocks, leaderboard, in-progress game state, player identity), **services** (ads, billing, notifications, analytics, auth, updates, leaderboard sync), and **UI** (screens and a small widget kit). The domain layer has no Flutter dependency and is unit tested. See [ARCHITECTURE.md](ARCHITECTURE.md).

- **Startup.** Portrait lock, service initialisation, a splash that decides between restoring a saved round, the player-ID step or the main menu, and an app-open ad bounded by a single load attempt.
- **Onboarding.** Language selection, then a player ID with optional sign-in, then a six-step coach-mark tour on the main menu.
- **Localisation.** Generated strings in 20 languages; the locale service notifies listeners and is re-read after a reset.
- **Persistence.** Settings, hint balance (with daily refresh and a legacy-key migration), category unlocks, leaderboard JSON and the active-game snapshot.
- **Billing.** One store-agnostic service for hint consumables, category non-consumables and the Pro subscription, with fallback prices when the store is unavailable and a receipt-verifier seam.
- **Ads.** A mediation SDK with Firestore-controlled placements, a master kill switch and on-demand loading. A missing config document or field defaults to enabled (fail-open), and a disabled rewarded placement makes the reward unavailable, never free.
- **Notifications.** Push with a top-level background handler that does no routing, and validated payload routing when the app is foregrounded.
- **Tests.** Rules, persistence, billing, locale, notifications, analytics and several widget tests.

## 4. Android TV architecture

A smaller codebase built around focus. Screens use a family of focusable widgets that provide a visible focus state, sound feedback hooks and a shared activation shortcut map. Gameplay uses explicit focus links between the back button, hint button and keyboard grid, with the last top key remembered. A native Kotlin `SoundPool` provides low-latency effects, and a native billing manager handles category products. Ads use Unity Ads. Analytics use a throttled, de-duplicated tracker so remote movement does not flood events. The manifest declares a Leanback launcher with a banner and sensor-landscape orientation.

## 5. Game design as data

- **Word bank.** Nine categories by four difficulty tiers with anti-repeat memory; the Mobile port lifted the lists into an instantiable class instead of a module-level global.
- **Round state machine.** Typed guess outcomes (already over, already guessed, correct, completes the word, wrong, last life lost) so the UI never recomputes state; hints reveal a random hidden letter at no cost; a perfect-round bonus depends on whether any wrong guess was made.
- **Scoring and lives.** Constants were centralised and documented on Mobile instead of being magic numbers in widgets.
- **Multiplayer.** A match object rotates turns, ranks players by score and returns all top scorers on ties.
- **Revive.** One revive per round through a rewarded ad.

## 6. Mobile vs TV engineering

See [MOBILE_VS_TV.md](MOBILE_VS_TV.md). In short: the same game, two structures. TV keeps rules inline and invests in focus; Mobile extracts rules, adds resilience and social features, and unifies services.

## 7. Monetisation and policy

- **Hints and unlocks** are purchases; **Pro** removes ads and unlocks categories.
- **Ads** are limited to one interstitial per game on both apps; rewarded ads gate a revive and a category unlock, and a reward is never granted without a watched ad.
- **Consent.** Mobile requests tracking authorisation on iOS and gathers ad consent through the mediation SDK.

## 8. Performance

- Mobile: lazy singleton services, generated tones instead of audio files, on-demand ads, Firebase Performance traces.
- TV: native `SoundPool` for low-latency effects, hardware acceleration enabled, throttled analytics so focus movement is not slowed by logging.

## 9. Trade-offs and maintainability

- **Strengths:** a tested, framework-free rules layer on Mobile; explicit documents for parity, verification and release; clear scope decisions recorded where behaviour was deliberately not ported.
- **Weaknesses:** rules and billing are implemented twice; the TV app has less test coverage; some focus widgets on TV predate the shared button widget.

## 10. Possible next steps

- Move the domain layer into a package shared by both apps.
- Add server-side purchase verification behind the existing verifier interface.
- Extend the focus tests on TV (traversal order and the key-memory behaviour).
- Localise the TV app.
