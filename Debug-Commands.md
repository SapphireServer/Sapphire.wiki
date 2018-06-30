This place lists the Current Debug Commands (! Commands)

!<thing> Commands

| Name | Usage | Details |
|---------|-------|---------|
| `nudge` |   `!nudge <Amount> {Up/Down}`   | Moves you forward or Up/Down by the amount entered |
| `info` |   `!info`   | Shows the Server Infos |
| `script_reload` |   `!script_reload`   | Reloads all server scripts |
| `unlock` |   `!unlock`   | Empties out State Flags |
| `help` |   `!help`   | Shows registered commands for your GM Level and what they do |
| `inject` | `!inject` | Injects a premade packet to the calling character |

!Set Commands

| Name | Usage | Details |
|---------|-------|---------|
| `pos` |   `!set pos <x> <y> <z>`   | Sets your position within the current Zone  |
| `discovery` |   `!set discovery <ZoneID> <DiscoverID>`   | Unlocks the discovery point entered |
| `discovery_reset` |   `!set discovery_reset`   | Resets all Discover Points |
| `classjob` |   `!set classjob <Class/JobID>`   | Changes your Class/Job to the entered one and unlocks it|
| `tele` |   `!set tele <AetheryteID>`   | Instantly teleports to the Aetheryte ID entered|
| `cfpenalty` |   `!set cfpenalty <time>`   | Sets a Duty Finder penalty (in minutes)|
| `mount` |   `!set mount <MountID>`   | Rides the Mount entered|


!Get Commands

| Name | Usage | Details |
|---------|-------|---------|
| `pos` |   `!get pos`   | Shows your current position, MapID and ZoneID |

!Add Commands

| Name | Usage | Details |
|---------|-------|---------|
| `status` |   `!add status <StatusID> <Duration> <Param>`   | Inflicts the entered Status Effect to the calling character |
| `title` |   `!add title <TitleID>`   | Adds the entered Title to the list of available Titles|
| `op` |   `!add op <OpCode>`   | Sends the OpCode entered  |

!instance Commands

| Name | Usage | Details |
|------|-------|---------|
| `create` or `cr` | `!instance cr <InstanceContentID>` | Creates an instance for the InstanceContent entered and gives you its ID |
| `bind` | `!instance bind <InstanceID>` | Binds player to the Instance entered |
| `unbind` | `!instance unbind <InstanceID>` | Unbinds player from the Instance entered |
| `createzone` or `crz` | `!instance crz <ZoneID>` | Creates an instance for the Zone entered and gives you its ID|
| `set` | `!instance set <index> <value>` | Alters the director vars of the instance |
| `objflag` | `!instance objflag <Eobj Name> <state1> <state2>` | Alters the eobj entered|
| `bgm` | `!instance bgm <BGMID>` | Changes the current background music to the one entered|
| `return` or `ret` | `!instance ret` | Exits the current instance|
| `remove` or `rm` | `!instance rm <InstanceID>` | Deletes the Instance entered|

!script Commands

| Name | Usage | Details |
|------|-------|---------|
| `unload` | `!script unload <name>` | Unloads a currently loaded script via its set name |
| `find` or `f` | `!script find <name>` | Searches loaded scripts names for the search term - case sensitive |
| `load` or `l` | `!script load <path>` | Loads the specified script from the supplied path |
| `queuereload` or `qrl` | `!script find queuereload <name>` | Queues a script to be reloaded on the next server tick |