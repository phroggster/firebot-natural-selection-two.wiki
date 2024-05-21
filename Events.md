# Events
This plugin adds the following events to [Firebot](https://firebot.app):

| Id | Description | Variable Example(s) |
|---|---|---|
| `connected` | Occurs when a connection is first established to a server. | |
| `map-changed` | Occurs after a map has been loaded. | |
| `map-changing` | Occurs when the map starts changing, *but* *before* *we* *know* *what* *map* *is* *next.* | |
| `round-completed` | Occurs when either (or perhaps neither) team wins a round. | |
| `round-completed`:`$winningTeam` | The name of the team that won the round. | "Aliens", "Marines" |
| `skill-updated` | Occurs when a player's skill information is updated. | |

These events are potentially doable, but not (yet) implemented:
- `Chat Message`
- `Killed`

The following events are desired, but seemingly cannot be implemented without breaking in-game consistency checking. Much sadge:
- `Commander Start`
- `Commander End`
- `Evolve`
- `Joined Team`
- `Map Changing` (but with information about what map is being loaded)
- `Map Vote Started`
- `Research Started`
- `Research Completed`
- `Round Reset`
- `Round Start`
- `Server Disconnected`