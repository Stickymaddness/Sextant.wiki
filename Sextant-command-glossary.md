For how to setup Sextant commands, please see the wiki page on [setting up sextant commands](https://github.com/Stickymaddness/Sextant/wiki/Setting-up-Sextant-Commands-from-VoiceAttack)

## Currently supported commands

Note that in addition to commands you issue via VoiceAttack, Sextant also responds to events in game, such as a scan completing or jumping into a new system, as well as a few other hidden surprises.

### `plan_expedition`

Sextant will import Road to Riches route data from clipboard, and respond with a breakdown of the expedition, detailing the number of planets, their classifications and the total number of systems.

### `extend_expedition` 

Similar to `plan_expedition`, import Road to Riches route data from clipboard, and add systems to the existing expedition

### `cancel_expedition`

Permanently delete all route data, use with caution.

### `find_next_system` 

Sextant will acknowledge the command via text-to-speech, open the galaxy map, enter the next system that you need to scan and search for it. The galaxy sub navigation menu for creating a route to the system will be open, but you will need to manually select it to create the route.

### `get_next_system` 

Sextant will respond with the name of the next system needing to be scanned

### `hello`

Testing command, sextant will respond with a greeting.

### `next_scan`

Sextant will respond with the next planet in the system that needs to be surface scanned.

### `scans_remaining`

Sextant will respond listing all planets in the current system still need to be surface scanned

### `expedition_progress`

Sextant will respond with a breakdown of the expedition, how long it has been in progress, the number of planets/systems that have been scanned, and the number remaining as well as a progress percentage.

### `skip_system`

Tells Sextant to mark the current system as scanned (even though it might not be)

### `rescan_system` 

Tells Sextant to mark the current system as needing surface scans. For example, if for some reason sextant thinks a system does not need any surface scans, but you do (eg: due to death).

### `clear-coms`

Tells Sextant to stop talking