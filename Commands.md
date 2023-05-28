## Админские команды
| Name | Access level | Description | Plugin |
| ------------ | --------------- | ------ | -------- |
| redm_status          | f   | Notifies the console about the status of the mod                                | ReDeathmatch |
| redm_disable         | f   | Disables the Deathmatch system                                                  | ReDeathmatch |
| redm_enable          | f   | Enables the Deathmatch system                                                   | ReDeathmatch |
| redm_reload          | f   | Restarts the Deathmatch system                                                  | ReDeathmatch |
| redm_dump_cvars      | f   | Displays a list of the CVars loaded by the system                               | ReDeathmatch |
| redm_dump_equip      | f   | Displays a list of loaded ammunition, currently available to players            | ReDeathmatch |
| redm_convert_spawns  | f   | Converts old spawn files for the new system                                     | redm_spawns |
| redm_edit_spawns     | f   | Toggles the spawn editing mode                                                  | redm_spawns |

## Public commands
| Name | Description | Plugin |
| ------------ | -------- | ------ |
| redm               | Outputs basic information about the mod used | ReDeathmatch |
| !guns, /guns, drop | Switches the equipment selection menu        | ReDeathmatch |

---

### Using `redm_reload`
Arguments:
 - <file_name> - the name of the config file (optional)

The system reads the [[config file|Configuration]], resets the current round mode (if enabled), and notifies the console of a successful reboot.
> If the command argument is used, it will search for this file in the `amxmodx/configs/redm/<file_name>` folder.

Example: `redm_reload custom_config.json`

### Using `redm_convert_spawns`
When using the command, the system searches for files with mask `*.spawns.cfg` in directory `amxmodx/configs/csdm/spawns/`.
When recursively traversing the folder, each found file corresponding to the mask will be read and converted to the new architecture (JSON).
New, converted files will be located in the `amxmodx/data/redm/converted/` folder and will have a mask of the form: `*.spawns.json`.

After a successful conversion, the system will let you know that the conversion was successful:
`Editor_ConvertSpawns: Succefully convert N old spawn files.`

In case of any errors during the work of the converter, the system will inform in the server console (as well as in the logs) the reasons of operability.