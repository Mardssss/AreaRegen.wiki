# AreaRegen

AreaRegen is a Minecraft server plugin that automatically restores selected areas after they are damaged or changed. It is useful for TNT arenas, mines, event zones, PvP areas, survival protection areas, and temporary build zones.

The plugin started as a TNT explosion regeneration tool and now supports multiple regeneration triggers, so each area can decide what kind of changes should be restored.

## Main Features

- Regenerate blocks after explosions.
- Regenerate mined blocks.
- Restore blocks changed by fire.
- Restore blocks placed by players.
- Restore supported entity-caused block changes.
- Create custom cuboid areas in-game.
- Configure each area separately.
- Control regeneration delay and speed.
- Use blacklist and whitelist material filters.
- Choose safe container behavior to prevent item duplication.
- Optional WorldGuard support is planned for servers that prefer WorldGuard regions.

## Common Uses

- Prison mines that refill after players mine blocks.
- TNT arenas that rebuild themselves after explosions.
- Event areas that reset after player interaction.
- Protected zones where fire or grief damage should not stay permanent.
- PvP maps that restore between rounds.

## Wiki Pages

- [Setup](Setup.md)
- [Creating Areas](Creating-Areas.md)
- [Commands](Commands.md)
- [Triggers](Triggers.md)
- [Container Handling](Container-Handling.md)
- [Configuration](Configuration.md)
- [Permissions](Permissions.md)
- [FAQ](FAQ.md)
