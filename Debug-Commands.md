This place lists the Current Debug Commands (! Commands)

!<thing> Commands

| Name | Usage | Details |
|---------|-------|---------|
|     Nudge|   `!nudge <Amount> {Up/Down}`   | Moves you Forward or Up/Down to the Amount you entered |
|     Info|   `!info`   | Shows the Server Info |
|     Script Reload|   `!script_reload`   | Reload all server scripts |
|     Unlock|   `!unlock`   | Empty Out State Flags |
|     Help|   `!help`   | Shows registered commands for your level and what they do |
| Inject| `!inject` | Injects a premade packet to the calling character |

!Set Commands

| Name | Usage | Details |
|---------|-------|---------|
|     Set Pos|   `!set pos <x> <y> <z>`   | Sets your position on the Zone  |
|     Unlock Aetheryte|   `!set unlockaetheryte`   | Unlocks All Aetheryte's  |
|     Unlock Discovery Point|   `!set discovery <ZoneID> <DiscoverID>`   | Unlocks that discover point  |
|     Reset Discovery Points|   `!set discovery_reset`   | Resets all Discover Points  |
|     Change/Unlock Class/Job|   `!set classjob <Class/JobID>`   | Changes your Class/Job to what you entered And also unlocks it|
|     Add Title|   `!add title <TitleID>`   | Add title from ID to list of available titles.|

!Get Commands

| Name | Usage | Details |
|---------|-------|---------|
|     Get Pos|   `!get pos`   | Will get your Current Position |

!Add Commands

| Name | Usage | Details |
|---------|-------|---------|
|     Add Status Effect|   `!add status <StatusID> <Duration> <Param>`   | Will add the entered Status Effect  |
|     Spawn BattleNpc|   `!add spawn <ModelID> <Name>`   | Will spawn the BattleNPC Entered  |
|     Send OPCode|   `!add op <OpCode>`   | Will send the OpCode Entered  |

!script Commands

| Name | Usage | Details |
|------|-------|---------|
| `unload` | `!script unload <name>` | Unloads a currently loaded script via its set name |
| `find` or `f` | `!script find <name>` | Searches loaded scripts names for the search term - case sensitive |
| `load` or `l` | `!script load <path>` | Loads the specified script from the supplied path |
| `queuereload` or `qrl` | `!script find queuereload <name>` | Queues a script to be reloaded on the next server tick |