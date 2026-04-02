# Rank Tracking

## Automatic Tracking

For these games, Atlas checks your rank automatically via APIs:

| Game | What to Enter |
|------|---------------|
| VALORANT | Riot ID (`Name#TAG`) |
| League of Legends | Riot ID (`Name#TAG`) |
| Counter-Strike 2 | Steam ID or vanity URL |
| Apex Legends | Origin/EA username |

### Commands

| Command | Description |
|---------|-------------|
| `/ranktrack add <game> <username>` | Register for tracking |
| `/ranktrack remove <game>` | Stop tracking |
| `/ranktrack list` | View tracked games |
| `/rank <game>` | Check rank on demand |
| `/rankhistory <game>` | Rank change timeline |
| `/ranklb <game>` | Server leaderboard |

### Queue Types

When registering, you can specify your queue type (e.g. Solo/Duo, Competitive, Premier).

Atlas checks ranks weekly and posts updates when they change.

## Manual Submission

For games without API access, submit your rank manually with a screenshot:

| Game | Queue Types |
|------|-------------|
| Overwatch 2 | Tank, Damage, Support, Open Queue |
| Fortnite | Build, Zero Build |
| Rocket League | 1v1, 2v2, 3v3 |
| Rainbow Six Siege | Ranked, Unranked |

### Commands

| Command | Description |
|---------|-------------|
| `/ranksubmit <game> <username> <rank>` | Submit rank with screenshot |
| `/submissionstatus` | Check submission status |

Committee reviews and approves or rejects submissions.
