# Pool-Game-DBS

## Overview
Pool-Game-DBS is a Python desktop pool game with a MySQL-backed account, progression, and administration system.  
The project includes:
- A Pygame game client (`Game.py`)
- A socket-based backend server (`server.py`)
- Database/auth/progression logic (`auth.py`)
- SQL schema + seed data + achievement procedure (`QueriesFileNew.sql`)

---

## Complete Feature Inventory (Counted)

The project currently implements **36 features**:

### A) Account and Access (4)
1. User registration with username/password validation.
2. Secure login with salted PBKDF2 password hash verification.
3. Role-based access flow (`PLAYER` vs `ADMIN`).
4. In-app password change for authenticated users.

### B) Core Gameplay (9)
5. Three selectable difficulties (Easy, Medium, Hard).
6. Difficulty-specific time limits and gameplay tuning.
7. Drag-and-release aiming and shot power mechanic.
8. Ball movement with friction-based deceleration.
9. Ball-to-ball and cue-to-ball collision physics.
10. Cushion rebound and table boundary handling.
11. Pocket detection with ball removal from play.
12. Foul handling (cue ball potted), score/time penalty, safe respawn.
13. Game completion logic (win/loss/timeout with final score resolution).

### C) Scoring, Progress, and History (7)
14. Dynamic scoring with difficulty multiplier.
15. End-of-game bonus scoring for successful runs.
16. Persistent game session storage.
17. Persistent per-shot event logging (`SHOT`, `POTTED`, `FOUL`, `COMBO`).
18. Personal mission history view with event timeline.
19. Personal top-10 high scores view.
20. Retrieval of global achievement catalog and player-earned achievements.

### D) Achievement System (4)
21. Real-time unlock: first potted ball (`First Potter`).
22. Real-time unlock: multi-pot combo (`Combo Shot`).
23. End-of-game achievement evaluation via stored procedure.
24. Achievement unlock popup notifications and locked/unlocked UI states.

### E) Admin Management (5)
25. Admin panel listing all users.
26. User stats visibility (games played, wins).
27. Promote player to admin.
28. Revoke admin back to player.
29. Ban/delete user from system.

### F) Networking and Backend API (3)
30. TCP client/server communication over JSON commands.
31. Length-prefixed server responses for reliable message framing.
32. Backend command routing for login, account, history, achievements, and admin actions.

### G) Data Integrity and Security (2)
33. Transactional registration across `User` and `Player` tables.
34. Constant-time password hash comparison (`hmac.compare_digest`) and per-user salts.

### H) UI/UX and Presentation (2)
35. Responsive/resizable rendering through virtual canvas scaling.
36. Polished UI/feedback layer: neon/glass theme, starfield background, particles, floating text, screen shake, audio effects.

---

## Architecture

### Client (`Game.py`)
- Handles login/registration screens, menus, gameplay loop, achievements UI, history, high scores, and admin screen.
- Sends commands to backend using `NetworkClient`.

### Server (`server.py`)
- Accepts socket connections.
- Parses incoming JSON commands.
- Routes each command to `auth.py` functions.
- Returns serialized JSON responses (supports `datetime` and `Decimal` conversion).

### Data and Business Logic (`auth.py`)
- MySQL connection and query execution.
- Authentication, role management, session persistence, event persistence.
- Achievement checks and admin operations.

### Database (`QueriesFileNew.sql`)
- Creates schema, lookup data, achievements, and stored procedure.

---

## Database Model Summary

The SQL setup defines **10 tables**:
- `User`
- `Player`
- `Admin`
- `DifficultyLevel`
- `Pocket`
- `Achievement`
- `GameSession`
- `GameParticipant`
- `GameEvent`
- `PlayerAchievement`

It also defines **1 stored procedure**:
- `sp_CheckPlayerAchievements` (awards end-of-game achievements).

---

## Backend Command API

`Game.py` uses these server commands:
- `LOGIN`
- `REGISTER`
- `CHANGE_PASSWORD`
- `GET_ACHIEVEMENTS`
- `GET_ALL_ACHIEVEMENTS`
- `GET_HISTORY`
- `GRANT_ACHIEVEMENT`
- `SAVE_SESSION`
- `SAVE_EVENTS`
- `CHECK_ACHIEVEMENTS`
- `GET_ALL_USERS`
- `PROMOTE_USER`
- `GET_PLAYER_HIGH_SCORES`
- `REVOKE_ADMIN`
- `BAN_USER`

---

## Requirements

- Python 3.10+ (recommended)
- MySQL Server 8+
- Python packages:
  - `pygame`
  - `mysql-connector-python`

Install dependencies:

```bash
pip install pygame mysql-connector-python
```

---

## Setup

1. **Configure MySQL credentials** in:
   - `auth.py`
   - Update:
     - `DB_HOST`
     - `DB_NAME`
     - `DB_USER`
     - `DB_PASS`

2. **Create and seed the database**:

```bash
mysql -u <user> -p < QueriesFileNew.sql
```

3. **Keep assets folder structure unchanged**:
   - `assets/`
   - `assets/sound/`

---

## Running the Project

Start backend server:

```bash
python server.py
```

In a second terminal, start client:

```bash
python Game.py
```

Default network target is `127.0.0.1:65432`.

---

## Player Flow

1. Register or login.
2. Open main menu.
3. Choose one:
   - Play game
   - View achievements
   - View mission history
   - View high scores
   - Change credentials
   - Logout
4. If playing:
   - Select difficulty
   - Complete game before timer ends
   - Session/events/achievements are persisted at game end

---

## Admin Flow

After admin login:
1. Open admin panel.
2. Browse users and stats.
3. Perform actions on selected users:
   - Promote to admin
   - Revoke admin
   - Ban user
   - View user history

---

## Troubleshooting

- **Client cannot connect to server**
  - Ensure `server.py` is running first.
  - Confirm IP/port match in `Game.py` and `server.py`.

- **Database connection errors**
  - Verify MySQL service is running.
  - Verify credentials in `auth.py`.
  - Re-run SQL setup if schema is missing.

- **Missing visuals/sounds**
  - Ensure `assets/` and `assets/sound/` are present.
  - If sound files are missing, game still runs with audio disabled.
