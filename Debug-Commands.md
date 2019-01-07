This place lists the Current Debug Commands (! Commands)

!<thing> Commands

| Name | Usage | Details |
|---------|-------|---------|
| `nudge` |   `!nudge <Amount> {Up/Down}`   | Moves you forward or Up/Down by the amount entered |
| `info` |   `!info`   | Shows the Server Infos |
| `script_reload` |   `!script_reload`   | Reloads all server scripts |
| `unlock` |   `!unlock`   | Empties out State Flags |
| `help` |   `!help`   | Shows registered commands for your GM Level and what they do |
| `inject` | `!inject <packet file name>` | Injects a premade packet to the calling character |
| `injectc` | `!injectc <packet file name>` | Injects a premade chat packet to the calling character |

!Set Commands

| Name | Usage | Details |
|---------|-------|---------|
| `pos` |   `!set pos <x> <y> <z>`   | Sets your position within the current zone  |
| `discovery` |   `!set discovery <ZoneID> <DiscoverID>`   | Unlocks the discovery point entered |
| `discovery_reset` |   `!set discovery_reset`   | Resets all Discover Points |
| `classjob` |   `!set classjob <Class/JobID>`   | Changes your Class/Job to the entered one and unlocks it|
| `tele` |   `!set tele <AetheryteID>`   | Instantly teleports to the Aetheryte ID entered|
| `cfpenalty` |   `!set cfpenalty <time>`   | Sets a Duty Finder penalty (in minutes)|
| `mount` |   `!set mount <MountID>`   | Rides the Mount entered|
| `festival` |   `!set festival <festivalID> <additionalID>`   | Sets the current festival to the ID entered|
| `festivaldisable` |   `!set festivaldisable`   | Disables the current festival|


!Get Commands

| Name | Usage | Details |
|---------|-------|---------|
| `pos` |   `!get pos`   | Shows your current position, MapID and ZoneID |

!Add Commands

| Name | Usage | Details |
|---------|-------|---------|
| `bnpc` |   `!add bnpc <bNPCTemplateName>`   | Spawns the entered bNPC on the calling character (make sure you enter the bNPC's name and not its ID, for example, `!add bnpc littleladybug_49`)|
| `status` |   `!add status <StatusID> <Duration> <Param>`   | Inflicts the entered Status Effect to the calling character |
| `title` |   `!add title <TitleID>`   | Adds the entered Title to the list of available Titles|
| `op` |   `!add op <OpCode>`   | Sends the OpCode entered  |
| `actrl` |   Refer to the [Actor Control](/SapphireServer/Sapphire/wiki/ActorControl) page for usage   | Sends the Actor Control entered  |

!instance Commands

| Name | Usage | Details |
|------|-------|---------|
| `create` or `cr` | `!instance cr <InstanceContentID>` | Creates an instance for the InstanceContent entered and gives you its ID |
| `bind` | `!instance bind <InstanceID>` | Binds player to the instance entered |
| `unbind` | `!instance unbind <InstanceID>` | Unbinds player from the instance entered |
| `createzone` or `crz` | `!instance crz <ZoneID>` | Creates an instance for the zone or PublicContent entered and gives you its ID|
| `set` | `!instance set <index> <value>` | Alters the director vars of the instance |
| `objstate` | `!instance objflag <Eobj Name> <state>` | Alters the state of the eobj entered<br>(In most cases, `1` disables them, and `0` enables them)|
| `objflag` | `!instance objflag <Eobj Name> <flag1> <flag2>` | Alters the flags of the eobj entered|
| `bgm` | `!instance bgm <BGMID>` | Changes the current background music to the one entered<br>Only works in InstanceContent|
| `return` or `ret` | `!instance ret` | Exits the current instance|
| `remove` or `rm` | `!instance rm <InstanceID>` | Deletes the instance entered|

!replay Commands

| Name | Usage | Details |
|---------|-------|---------|
| `start` |   `!replay start <folder name>`   | Starts replaying the packets contained in the folder entered |
| `stop` |   `!replay stop`   | Stops a replay |
| `info` |   `!replay info`   | Shows infos about an ongoing replay |

!script Commands

| Name | Usage | Details |
|------|-------|---------|
| `unload` | `!script unload <name>` | Unloads a currently loaded script via its set name |
| `find` or `f` | `!script find <name>` | Searches loaded scripts names for the search term - case sensitive |
| `load` or `l` | `!script load <path>` | Loads the specified script from the supplied path |
| `queuereload` or `qrl` | `!script find queuereload <name>` | Queues a script to be reloaded on the next server tick |