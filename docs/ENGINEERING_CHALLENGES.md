# Engineering Challenges

Seven problems that stand out across both codebases. Outcomes describe observable behaviour in the code; no metrics are claimed.

---

## 1. Predictable remote navigation across a 26-key keyboard

**Problem**
A remote moves focus in four directions. Pure geometric focus search over a letter grid can jump to an unexpected key or lose focus when moving between the keyboard and the controls above it.

**Engineering approach**
- Focus nodes are created for the back button, the hint button and the first key, with explicit "move down" and "move up" links between them.
- The last top-row key that held focus is remembered, so returning from the hint button lands where the user left rather than at the first key.
- Controls are wrapped in a focus traversal group, and share an activation shortcut map for select, enter, numpad enter and a gamepad button.

**Trade-offs**
Explicit links must be updated whenever the layout changes.

**Outcome**
The keyboard and its neighbours are traversable in a predictable order with a remote.

---

## 2. Telemetry volume on a remote-driven UI

**Problem**
Scanning a grid or a long list produces a focus event per key press, and key repeat multiplies it. Logging each would flood analytics and risk slowing the remote.

**Engineering approach**
A tracker logs a focus event only for a meaningful transition between two distinct, stable control identifiers, coalesces repeats on the same control within a dedupe window, and treats high-volume widgets (the keyboard, the leaderboard) separately by aggregating. Sound feedback hooks run on every focus change but deliberately do not log. The tracker is plain Dart so it can be tested without Flutter.

**Trade-offs**
Throttling loses some fine-grained movement data in exchange for responsiveness and cost.

**Outcome**
Navigation analytics are useful and bounded.

---

## 3. Rules that live in a widget

**Problem**
In the TV app, round state, scoring and multiplayer turn order live inside the gameplay screen's state, which makes them hard to test and invites drift between single-player and multiplayer.

**Engineering approach**
When porting to Mobile, the rules were extracted into framework-free classes for the round, word bank, multiplayer match and scoring constants, with the previously magic numbers centralised and documented. A parity matrix mapped each TV capability to its Mobile equivalent and the evidence for it.

**Trade-offs**
The two apps now differ structurally, so a rule fix on one is not automatically a fix on the other.

**Outcome**
Game rules are defined once on Mobile and covered by unit tests, with an explicit record of where TV and Mobile differ.

---

## 4. Losing a game to the OS

**Problem**
Mobile operating systems can evict a backgrounded app at any time. A round that exists only in memory disappears and the player restarts from the menu.

**Engineering approach**
A game-state service snapshots the in-progress single-player round, and the splash screen restores it on relaunch if one exists. Multiplayer is explicitly out of scope because restoring it needs much more state (turn order, scores, the round within a match).

**Trade-offs**
The scope decision was recorded rather than left implicit.

**Outcome**
A single-player round resumes after the process is killed.

---

## 5. Two billing designs, one entitlement model

**Problem**
The TV app split billing into the official plugin for hint consumables and a custom Android-only native manager for category unlocks, which is two systems to keep correct.

**Engineering approach**
Mobile uses one store-agnostic billing layer on the plugin for hints, categories and the Pro subscription, with a test that locks the product identifiers to their exact literal values so a typo cannot silently break a purchase. A receipt-verifier interface exists so server-side verification can be added without touching purchase flow code.

**Trade-offs**
Dropping the native manager reduces code but means Mobile and TV no longer share a billing implementation.

**Outcome**
One entitlement path on Mobile, with identifiers protected by tests.

---

## 6. A leaderboard identity that must be unique

**Problem**
A global leaderboard needs unique names, but the player picks one before ever signing in, and may later sign in with an account that already owns a different one.

**Engineering approach**
The player chooses an ID during first-run onboarding. A username service checks availability live and then claims the ID; a race where someone else claims it between the check and the save is surfaced with the same "taken" message. If a later sign-in reveals the ID belongs to a different account, the splash screen routes back to the ID screen until a free one is saved. Syncing happens only for signed-in players and fails fast when offline instead of hanging.

**Trade-offs**
Local play stays unchanged for anyone who never signs in, at the cost of two kinds of leaderboard history.

**Outcome**
IDs stay unique and the conflict path ends with a valid ID.

---

## 7. Ads that should never double-fire

**Problem**
Rebuilds, navigation and multiple listeners can trigger the same interstitial more than once.

**Engineering approach**
A guard allows at most one interstitial per logical game attempt, ignoring duplicate triggers. On Mobile, ads are loaded on demand and controlled per placement from remote config, with a master kill switch. Missing config defaults to enabled so the app works before the backend is provisioned (fail-open, the opposite of the choice made in some sibling apps), and a disabled rewarded placement makes the reward unavailable rather than free. Pro users are skipped.

**Trade-offs**
A global flag must be reset at the right boundary (a new game).

**Outcome**
At most one interstitial per game on both platforms.
