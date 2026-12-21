# Troubleshooting

## I can see names through walls

1. Check `/culltag stats` twice. If sweeps stay still, check that CullTag is enabled on the dedicated server.
2. Stand within the default 32 blocks and leave spectator mode. Make sure the wall covers the name above the player's head.
3. Try solid stone. Glass and ordinary ice are [transparent](https://github.com/Renasca-Studios/wiki/wiki/culltag-configuration#transparent-blocks). Fences can leave gaps.
4. For a mob, check `cull_entity_nametags=true` and whether the entity reports a visible name.

## A name stays hidden or flickers

Run `/culltag disable` to release overrides. Check actual crouching, team visibility and [client mods](https://github.com/Renasca-Studios/wiki/wiki/culltag-compatibility). Run `/culltag enable` to restore culling.

If the name changes at a fixed distance, check `max_distance`. Cross that boundary and vanilla visibility resumes. If glass blocks a name, check the transparent tag count in the log after `/reload`.

## A crowded area slows down

Compare [average sweep times](https://github.com/Renasca-Studios/wiki/wiki/culltag-commands#reading-stats) with and without named mobs. A longer interval reduces the number of checks. A shorter range reduces the number of targets.

## Old scoreboard team

CullTag 1.1.4 leaves `culltag_hidden` alone. Run `/team list culltag_hidden` and check other mods and team settings. Back up your world before removing a team.

[View on the website](https://renasca-studios.github.io/wiki/culltag/troubleshooting/) | [CullTag](https://github.com/Renasca-Studios/wiki/wiki/culltag)
