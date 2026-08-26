# **games.md — Discord Bot Implementation Plan**
### Game 1: One Night Mafia (full implementation)

---

## 1. Overview

A Discord bot that runs **One Night Mafia** matches between **10 players** in a server.

Core loop per match:
1. Players join a **lobby** (`/mafia`)
2. Host starts (`/start`) → players are DM'd their **secret role**
3. **Night phase** runs in DM channels (abilities resolve in order)
4. **Day phase** → public accusation + voting (10 min)
5. Vote resolves → **winner determined** → **house points awarded**
6. Play **3 rounds** per event, accumulate house points

---

## 2. Tech Stack

| Layer | Choice |
|-------|--------|
| Language | Python 3.11+ |
| Library | `discord.py` (v2.x, slash commands) |
| Database | SQLite (stdlib `sqlite3`) |
| Scheduling | `asyncio` tasks for night/day timers |
| Config | `config.py` or `.env` |

---

## 3. Project Structure

```
house-of-games/
├── main.py               # Bot entry point, slash command registration
├── config.py             # Tokens, role deck, timers, point values
├── db.py                 # SQLite connection + schema + helpers
├── game.py               # GameManager, Game state machine, lobby logic
├── roles.py              # Role definitions (night actions)
├── night.py              # Night phase sequence & DM prompts
├── day.py                # Day phase, voting, resolution
├── scoring.py            # Winner logic + house point updates
├── utils.py              # Embeds, helpers, formatting
└── schema.sql            # DB schema (or inline in db.py)
```

---

## 4. Data Model (SQLite)

### 4.1 `players`
| column | type | notes |
|--------|------|-------|
| id | INTEGER PK | user_id |
| display_name | TEXT | |
| house_points | INTEGER | total accumulated |

### 4.2 `games`
| column | type | notes |
|--------|------|-------|
| id | INTEGER PK | |
| guild_id | TEXT | |
| channel_id | TEXT | day-phase channel |
| status | TEXT | lobby / night / day / resolved |
| round | INTEGER | 1..3 |
| created_at | TEXT | ISO timestamp |

### 4.3 `game_players`
| column | type | notes |
|--------|------|-------|
| game_id | INTEGER FK | |
| user_id | TEXT | |
| role | TEXT | assigned role |
| slot | INTEGER | seat index |

### 4.4 `night_state` (single row per game, JSON blobs are fine)
| column | type | notes |
|--------|------|-------|
| game_id | INTEGER PK | |
| center_cards | TEXT (JSON) | 3 role names in center |
| swaps | TEXT (JSON) | robber/troublemaker swap log |
| votes | TEXT (JSON) | day-phase votes |

---

## 5. Role Deck (default for 10 players)

13 cards total → **10 dealt to players, 3 to the center**.

| Role | Count | Team |
|------|-------|------|
| Mafia | 2 | Mafia |
| Henchman | 1 | Mafia |
| Tanner | 1 | Neutral |
| Investigator | 1 | Civilians |
| Robber | 1 | Civilians |
| Trouble Maker | 1 | Civilians |
| Insomniac | 1 | Civilians |
| Masons | 2 | Civilians |
| Civilian | 4 | Civilians |

> Deck counts are configurable in `config.py` (`ROLE_DECK`).

---

## 6. Commands (Slash Commands)

| Command | Permission | Description |
|---------|-----------|-------------|
| `/mafia` | everyone | Open a lobby for One Night Mafia |
| `/join` | everyone | Join the open lobby (max 10) |
| `/leave` | everyone | Leave the lobby |
| `/start` | host/admin | Start game, deal roles, begin night |
| `/role` | player | Re-send your role card via DM |
| `/vote @user` | player | Day-phase vote to eliminate |
| `/scoreboard` | everyone | Show house points leaderboard |
| `/points @user` | everyone | Show one player's house points |
| `/cancel` | host/admin | Abort current game |

> All game commands must be **guild-only** (no DMs/global).

---

## 7. Game State Machine

```
IDLE ──/mafia──▶ LOBBY ──/start──▶ NIGHT
                                    │
LOBBY ◀──/cancel──┐                 │  (each role prompted in order)
                  ▼                 ▼
                RESOLVED ◀── DAY ── votes done
                    │
                    └──▶ LOBBY (round 2/3)  OR  IDLE (match over)
```

Transitions are guarded in `game.py`. Every state change writes to DB and posts a status embed.

---

## 8. Lobby Flow

1. `/mafia` creates a lobby embed (list of joined players, count **x/10**).
2. `/join` appends player; update embed. Errors:
   - Lobby full (10/10)
   - Game already in progress
   - Already joined
3. `/start` only by host. Requirements: **exactly 10 players**.
4. Cancel clears lobby.

---

## 9. Role Assignment (Deal)

```
deck = shuffle(ROLE_DECK)          # 13 cards
players_cards = deck[0:10]         # dealt to the 10 players
center_cards  = deck[10:13]        # 3 center cards

for player, role in zip(players, players_cards):
    store in game_players
    send DM: "Your role is: X"  (embed, keep-secret)
```

- Deal is **random** per game.
- **Masons** are both DM'd the list of all mason user_ids.
- Role card DM uses `utils.build_role_card(role)` — secret, never in public channel.

---

## 10. Night Phase (DM Sequence)

Each role wakes **in order** (see plan.md). A role in the **center** never acts.

Global step helper: `night.py` iterates `NIGHT_ORDER` and DM-prompting only players holding that role.

| Step | Role | Action prompt |
|------|------|---------------|
| 1 | Mafia | See fellow mafia user_ids (henchman excluded). 30s. |
| 2 | Investigator | Pick a player **or** the center (2 cards). 30s. |
| 3 | Robber | Pick a player to swap with (and look at). 30s. |
| 4 | Trouble Maker | Pick **2 other players** to swap (no look). 30s. |
| 5 | Insomniac | See your own (current) card. 30s. |
| 6 | Masons | Already know each other (info sent at deal). No prompt. |
| 7 | Henchman | Revealed mafia's identity. No action. |

### DM interaction pattern
- Bot DM's the prompt + interactive options (dropsdown: player list / center).
- Waits up to `NIGHT_TIMEOUT` (30s) for a response; on timeout, role does nothing.
- **Buttons only** (no text parsing) to avoid mistakes — uses `discord.ui.View`.

### Ability rules (from plan.md)
- **Investigator**: choose one player's card, OR choose "center" → shown **2** of the 3 center cards.
- **Robber**: swap your card with a target player; you see the card you take.
- **Trouble Maker**: swap two *other* players' cards; you never see either.
- **Insomniac**: check your *current* card (may have changed).
- **Mafia / Henchman**: info-only, granted at deal/night.

All swaps are recorded in `night_state.swaps` so final resolution can apply them.

---

## 11. Day Phase

1. Post **day-phase embed** in the game channel: all alive players listed.
2. Players get **10 minutes** (`DAY_TIMEOUT`).
3. Each player may `/vote @user` — counted in `night_state.votes`. A player can change vote until phase ends.

### Vote resolution (on timeout)
- Count votes per target.
- **Most votes eliminated** (ties → no elimination).
- Optional: require majority (>50%) for elimination; configurable in `config.py`.

---

## 12. Resolution & Scoring

Final role state is computed by applying `swaps` to the dealt roles, then checking win conditions:

| Condition | Winner | Points |
|-----------|--------|--------|
| Eliminated player is **Mafia or Henchman** | Mafia team | 3 to each mafia-aligned player |
| Eliminated player **is** mafia and **not** Henchman | Civilians | 3 to each civilian-aligned player |
| Eliminated player is **Tanner** | Tanner | 7 to the Tanner |

> Tie/no-elimination → no points for that round.

- Points are applied to `players.house_points` via `scoring.py`.
- After round 3 (or `/cancel`), final scoreboard posted.

---

## 13. Rounds & Match Structure

- A **match** = 3 rounds (re-deal each round, reshuffle lobby order).
- House points accumulate across rounds (stored in DB, persists across restarts).
- After round 3 → `/scoreboard` shows overall winner.

---

## 14. Timers & Concurrency

| Timer | Length | Implementation |
|-------|--------|----------------|
| Night action | 30s | `asyncio.wait_for` on button interaction |
| Day phase | 10 min | `asyncio.create_task` + `sleep`, cancellable |
| Lobby idle | 5 min | auto-cancel empty lobby |

- All timers stored in `game.tasks` so `/cancel` can cancel them cleanly.
- Use one `GameManager` with per-guild game lock (no two games per guild simultaneously).

---

## 15. Edge Cases & Error Handling

- **Player leaves server / no DM permission** → bot DMs fail silently; use epheremal all time.
- **Bot restarts mid-game** → games marked `resolved` in `db.py` on startup; lobby state not recovered (documented limitation) — house points persist.
- **Duplicate user in one guild** → user_id + guild_id uniqueness.
- **Voting during wrong phase** → command rejected with friendly message.
- **Timeout on night action** → ability skipped, game continues (no crash).
- **Mason with no partner** (if deck config changed) → mason treated as civilian info-wise.

---

## 16. Implementation Milestones

1. **M0 — Scaffold**: `discord.py` bot boots, `/ping`, DB schema, config.
2. **M1 — Lobby**: `/mafia`, `/join`, `/leave`, `/start` (10 players), `/cancel`.
3. **M2 — Deal + Role cards**: random deal, center cards, DM role embeds, `/role`.
4. **M3 — Night phase**: mafia/investigator/robber/troublemaker/insomniac button flows + swaps log.
5. **M4 — Day phase**: `/nominate`, `/vote`, 10-min timer, vote resolution.
6. **M5 — Scoring**: win conditions, house points, `/scoreboard`, `/points`.
7. **M6 — Rounds & polish**: 3-round matches, edge cases, error handling, final scoreboard.

---

## 17. Config Reference (`config.py`)

```python
NIGHT_TIMEOUT = 30      # seconds per night action
DAY_TIMEOUT   = 600     # 10 minutes for day phase
MIN_PLAYERS   = 10
MAX_PLAYERS   = 10
ROUNDS        = 3
POINTS = {"mafia": 3, "civilian": 3, "tanner": 7}
ROLE_DECK = {
    "mafia": 1, "henchman": 1, "tanner": 1,
    "investigator": 1, "robber": 1, "troublemaker": 1,
    "insomniac": 1, "mason": 2, "civilian": 4,
}
NIGHT_ORDER = [
    "mafia", "investigator", "robber",
    "troublemaker", "insomniac", "mason", "henchman",
]
```
