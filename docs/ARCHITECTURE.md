# Architecture

All diagrams are original and conceptual. They describe responsibilities, not production class or file names.

## 1. Mobile layers

```mermaid
flowchart TD
    UI[Touch screens and widgets]
    DM[Domain layer<br/>round, word bank, multiplayer match, scoring rules<br/>no Flutter dependencies]
    DT[Data services<br/>settings, hints, unlocks, leaderboard, game state]
    SV[Services<br/>ads, billing, notifications, analytics, auth, updates]
    FB[Firebase]
    UI --> DM
    UI --> DT
    UI --> SV
    DT --> PREFS[(Local persistence)]
    SV --> FB
    DT <--> LS[Leaderboard sync] --> FB
```

The domain layer has no Flutter or platform dependencies, so the same rule code serves single-player and multiplayer and is covered by unit tests.

## 2. Android TV layers

```mermaid
flowchart TD
    UI[Focus-driven screens]
    GP[Gameplay screen state<br/>round, scoring and turn rotation inline]
    FW[Focusable widget family<br/>shared activation shortcuts]
    SV[Services<br/>Unity Ads, billing, audio, hints, leaderboard]
    AN[Analytics<br/>throttled focus + remote tracker]
    NT[Native Kotlin<br/>billing manager, sound pool]
    UI --> FW
    UI --> GP
    GP --> SV
    FW --> AN
    SV --> NT
```

## 3. A round

```mermaid
stateDiagram-v2
    [*] --> InProgress: choose category + difficulty
    InProgress --> InProgress: guess letter (correct or wrong, life lost)
    InProgress --> InProgress: use hint (reveals a letter, no life or score cost)
    InProgress --> Won: last hidden letter revealed
    InProgress --> Lost: last life lost
    Lost --> InProgress: revive (rewarded ad, once per round)
    Won --> [*]: next level, play again or home
    Lost --> [*]: game over
```

Guess outcomes distinguish "round already over", "already guessed", "correct", "correct and word complete", "wrong" and "wrong and out of lives", so the UI never has to re-derive state.

## 4. TV focus graph on the gameplay screen

```mermaid
flowchart TD
    BACK[Back button] -->|down| HINT[Hint button]
    HINT -->|up| BACK
    HINT -->|down| LAST{Last-focused<br/>top keyboard key?}
    LAST -->|yes| KEYL[Return to that key]
    LAST -->|no| KEY1[First key]
    KEYL --> GRID[26-key grid<br/>D-pad moves between keys]
    KEY1 --> GRID
    GRID -->|up from top row| HINT
```

All controls share one activation shortcut map (select, enter, numpad enter, gamepad A).

## 5. Persistence (Mobile)

```mermaid
flowchart LR
    G[Gameplay] --> S[Game state snapshot]
    S --> P[(Local persistence)]
    SP[Splash on relaunch] --> P
    P -->|snapshot exists| R[Restore round]
    P -->|none| M[Main menu]
```

Settings, hint balance and daily refresh, category unlocks and the leaderboard are persisted locally; the leaderboard also mirrors to the cloud when signed in. Only a single-player round is snapshotted; a multiplayer match is intentionally not.

## 6. Ads

```mermaid
flowchart TD
    EVT[Win / game over / category unlock / revive] --> PRO{Pro?}
    PRO -->|yes| SKIP[No ad]
    PRO -->|no| CFG{Kill switch off and placement not disabled?<br/>missing config defaults to enabled}
    CFG -->|no| SKIP
    CFG -->|yes| GUARD{Already shown an interstitial this game?}
    GUARD -->|yes| SKIP
    GUARD -->|no| SHOW[Load on demand and show]
```

On TV the same one-interstitial-per-game guard exists in a small controller; remote placement control and the Pro check are Mobile features.
