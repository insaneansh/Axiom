
# AXIOM

**AXIOM** is a Firebase-backed browser arcade and turn-based PvP number-deduction game. Built to run seamlessly as a standalone web app (such as on GitHub Pages) or inside embedded iframes, it combines solo precision rounds, competitive human-only PvP arenas, cloud-backed player identity and leaderboards, and synthesized Web Audio feedback.

---

## Key Highlights & Game Modes

### 1. Solo Arcade
* **Three Difficulty Tiers**:
  * **Easy (`0 – 1,000`)**: Up to `3.00 PTS` per win.
  * **Medium (`0 – 2,000`)**: Up to `6.00 PTS` per win.
  * **Hard (`0 – 5,000`)**: Up to `9.00 PTS` per win.
* **Directional Deduction Feedback**: Every guess immediately narrows the field with clear high/low range cues (`TOO LOW ↑` / `TOO HIGH ↓`), rewarding clean binary-search strategy and fewer attempts.
* **Random Roll (`RANDOM 🎲`)**: Populates a valid candidate number directly into the input field without auto-submitting, letting players either fire immediately or adjust before guessing.
* **Victory Summary Modal**: Celebrates wins with animated point count-ups, round stats, and one-click replay (`PLAY AGAIN`).

### 2. Human-Only Turn-Based PvP Arena
* **Zero Bots**: Every PvP match is strictly human-vs-human—no AI fillers or automated opponents.
* **Strict Turn-Based Rotation**: Enforces one active human player at a time, locking controls for waiting players and syncing live room state across connected players.
* **🔥 2X Intense Session Multiplier**: High-stakes matchups—such as outnumbered underdog splits, photo-finish clutches, or full-squad showdowns—trigger double-point (`2X`) rewards (`5.00 / 10.00 / 15.00 PTS`).

### 3. Matchmaking & Room Setup
* **6-Character Room Codes & Invite Links**: Generate a unique 6-character room code or copy a direct `?room=XXXXXX#pvp` invite link with one-click clipboard copy.
* **Flexible Match Formats & Custom Team Splits**: Supports **1v1**, **2v2**, **3v3**, and **Custom** room configurations (1–4 slots per side, up to 8 players total).
* **Team Switching & Host Controls**: Players can switch sides (`SWITCH TEAM ⇄`) between **Team Alpha** and **Team Omega**, while room hosts can adjust slot capacities or transfer players across teams before launching a match.

### 4. Persistent Player Identity & Leaderboards
* **Entry Name Prompt & Guest Option**: Prompts players to claim a name on entry (or jump in as a guest) and allows changing names anytime from the header.
* **Permanent `userId` & Unique Usernames**: Ties cumulative points to a persistent `userId` while enforcing unique usernames—renaming updates your existing leaderboard entry in place without resetting your score.
* **Cumulative Multi-Period Standings**: Tracks 2-decimal scores across **Daily**, **Weekly**, and **Monthly** leaderboard tabs.

### 5. Database & Backend (Firebase)
AXIOM uses **Firebase** as its database layer for cross-device persistence and real-time room synchronization:
* **Player Profiles & Uniqueness**: Maps each persistent `userId` to its display name while enforcing unique usernames so players keep their cumulative points when renaming.
* **Leaderboards**: Stores and aggregates 2-decimal cumulative scores across **Daily**, **Weekly**, and **Monthly** periods.
* **PvP Rooms & Turn State**: Syncs room codes (`1v1`, `2v2`, `3v3`, and `Custom` team slots), player assignments, active turn rotation, and `2X Intense Session` multipliers across connected players.

### 6. Visual Polish, Audio & Compatibility
* **Synchronized Dark & Light Modes**: Instant theme toggle between a deep obsidian-violet CRT arcade dark theme and a crisp light theme, persisted across sessions.
* **Synthesized Web Audio SFX**: Generates button clicks, dice rolls, range hints, and victory fanfares directly via the browser's Web Audio API—no external audio files required.
* **Responsive & Iframe-Ready**: Engineered with fluid viewport scaling and resilient embed compatibility so it runs reliably both full-screen and inside sandboxed iframes.

---

## How to Play
1. **Set Your Identity**: Enter a unique username when the entry dialog appears (or select **Play as Guest**).
2. **Choose a Mode**:
   * **Solo Arcade**: Pick **Easy**, **Medium**, or **Hard**, enter a number (or click **RANDOM 🎲**), and use `TOO LOW ↑` / `TOO HIGH ↓` hints to lock onto the target in as few guesses as possible.
   * **PvP Arena**: Create a room in **1v1**, **2v2**, **3v3**, or **Custom** format, share the 6-character code or invite link, balance teams, and take turns deducing the secret number.
3. **Climb the Boards**: Win rounds to stack cumulative points across **Daily**, **Weekly**, and **Monthly** rankings.

---

## AI Assistants Used in Development
* **Gemini**: Used for full-stack application architecture, iterative feature implementation (Solo Arcade, human-only PvP lobby/turn engine, custom player/team limits, persistent `userId` & username uniqueness, theme synchronization, and iframe resilience), promotional story visuals, and documentation.
* **GitHub Copilot**: Used alongside development for inline code suggestions, quick edits, and repository workflow assistance.
