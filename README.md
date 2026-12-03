# Keepark

Keepark keeps an **ARK: Survival Ascended** server updated, backed up and running. It is the
second product in the Keep family and reuses [keep-core](https://github.com/jmhorn00/keep-core)
(adapter interface, config, schemas, deploy engine, agent) with an ARK adapter, the same way
[Keepcraft](https://github.com/jmhorn00/keepcraft) does for Minecraft.

**Status: placeholder.** Keepark is Phase 16 of the plan ("later, on demand"). Planned scope:

- SteamCMD adapter base (`app_update` install and update checks)
- ARK adapter: start command, ready pattern, RCON console, save, players (RCON / Steam A2S),
  world paths, Workshop/CurseForge mods
- Proton/Wine wrapper on Linux (ASA ships Windows-only server binaries)
- Same ops behavior as Keepcraft: crash recovery, player-aware restarts, verified backups,
  restore tests, notifications, systemd/cron and Windows Task Scheduler installers
