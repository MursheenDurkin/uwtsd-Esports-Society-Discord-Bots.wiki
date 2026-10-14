# Tournaments

Owain supports internal (members vs members) and external (vs other universities) tournaments.

## Formats

Single Elimination, Round Robin, Swiss, and Custom formats.

## Joining a Tournament

| Command | Description |
|---------|-------------|
| `/tournament list` | See open tournaments |
| `/tournament join <id> <team_name>` | Register a custom team |
| `/tournament join <id>` | Auto-import existing roster (captains) |
| `/tournament addplayer <@member>` | Add players to your team |
| `/tournament leave <id>` | Withdraw |

> Captains can auto-import their existing roster when joining.

## Following a Tournament

| Command | Description |
|---------|-------------|
| `/tournament info <id>` | Details, teams, match count |
| `/tournament standings <id>` | W/L standings |
| `/tournament matches <id>` | All matches with scores |

## Tournament Lifecycle

```
Open (registration) > Closed > In Progress > Completed
```

You must have an **active player profile** to join any tournament.
