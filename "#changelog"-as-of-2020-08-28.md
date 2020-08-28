LazyDragon07/12/2020
Uninstalled emojichat
Multiverse portals now no longer automatically default to portals in the destination worlds
Added Plotsquared plugin
Disabled discordsrv discord linked account requirement
Reason: Plugin was requiring relink on every server restart. Users currently still have to be manually given build/break perms so this is not a big security issue.
Tried + considered a few different chat formatting plugins until we eventually wound up right back on VentureChat

LazyDragon07/12/2020
DiscordSRV console now on this server (#console), can now chat from this server as well. Messages from #game-chat are sent to the FromAdmins VentureChat channel (sending them to global overrode the livposting discord chat as the default chat) and messages from #admin-chat are sent to Admin

LazyDragon07/12/2020
Paper-90 jar installed, removed Paper-81 and Paper-Latest-1.16.1 jars. (For some reason we had two paper jars?)
EssentialsX updated to 2.18.0

LazyDragon07/12/2020
added plugin: multiverse-netherportals
reason: can handle having a nether for every world, can also disable nether access for specific worlds
added plugin: CommandHook
reason: allows for use of vanilla selectors (which for some fucking reason don't work by default on Bukkit)
Server is no longer saving every ten minutes, we (Maxine & I) feel the hourly backups are sufficient, at least at our current size

LazyDragon07/18/2020
DiscordSRV no longer requiring relink on every restart

LazyDragon07/24/2020
livcrafting.club now redirects to the new server

LazyDragon07/24/2020
users now display their essentials nicknames, still needs to be changed so that the nicknames show up in advancements and join/leave messages (deluxejoin may be required for this)

LazyDragon07/25/2020
new server now requires linked discord (should not have the bug where it asks for a relink every time the server restarts)

LazyDragon07/25/2020
now using multiverse instead of hyperverse
added chunkmaster

LazyDragon07/26/2020
added griefprevention
added actionannouncer

LazyDragon07/27/2020
added dynmap

LazyDragon07/28/2020
changed some config files values


- Bukkit.yml
  - spawn-limits: monsters:50, animals:8, water-animals:3, ambient:1
  - chunk-gc.period-in-ticks: 400
  - ticks-per.monster-spawns: 4

- Spigot.yml
  - save-user-cache-on-stop-only: true
  - max-tick-time: tile:1000, entity:1000
  - mob-spawn-range:6
  - entity-activation-range: animals:16, monsters: 24, raiders: 48, misc:8
  - tick-inactive-villagers: false
  - merge-radius: item:4.0, exp:6/0
  - nerf-spawner-mobs: true
  - arrow-despawn-rate: 300

- Paper.yml
  - max-auto-save-chunks-per-tick: 8
  - optimize-explosions: true
  - mob-spawner-tick-rate: 2
  - disable-chest-cat-detection: true
  - container-update-tick-rate: 2
  - max-entity-collisions: 2
  - grass-spread-tick-rate: 4
  - despawn-ranges: soft:28, hard:96
  - non-player-arrow-despawn-rate: 60
  - creative-arrow-despawn-rate: 60
  - prevent-moving-into-unloaded-chunks: true
  - armor-stands-tick: false
  - per-player-mob-spawns: true
  - alt-item-despawn-rate: true
    - COBBLESTONE: 300, NETHERRACK: 300

- Server.Properties
  - view-distance: 8

LazyDragon07/29/2020
FIXED `change-playerlist` was not set to true
FIXED `nickname-prefix` was set to `~` instead of being blank
CHANGED `custom-join-message` to `{PLAYER} joined the game`
CHANGED `custom-leave-message` to `{PLAYER} left the game`
CHANGED `afk-list-name` to `{PLAYER}`
CHANGED `login-attack-delay` to `0` from `5`
CHANGED `respawn-listener-priority` to `highest` from `high`
CHANGED `respawn-at-anchor` to `true`

LazyDragon07/29/2020
harbor percentage required to skip night changed to 20%

LazyDragon07/29/2020
dynmap renders chunks every 1 minute instead of every 1 second

LazyDragon07/30/2020
CHANGED removed griefprevention
CHANGED added worldguard
CHANGED added LWCX
CHANGED Essentials config.yml line 1035 to "respawn-at-home: true" (from "false")

LazyDragon07/30/2020
CHANGED join and leave messages are yellow now
CHANGED disable-creature-trampling: true
CHANGED disable-player-trampling: true
CHANGED block-creeper-block-damage: true

LazyDragon08/09/2020
FIXED #5 setting multiple homes works now lol

LazyDragon08/11/2020
FIXED #7 Chests are no longer claimed by default
CHANGED #20 Grass ticks every 0.25 seconds instead of every 4

LazyDragon08/11/2020
ADDED creative plot world

LazyDragon08/14/2020
CHANGED
WorldGuard/config.yml
+ disable-enderman-griefing: true
- disable-enderman-griefing: false
