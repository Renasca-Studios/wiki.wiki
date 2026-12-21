# How it works

Each viewer has a separate line of sight. CullTag traces from the viewer's eyes to the target's name. A beam can hide a name above a visible face. A low wall can have the opposite effect.

The line must intersect the block's collision shape. A gap between fence posts can let a name through. A post itself can block it. Water, lava and [transparent blocks](https://github.com/Renasca-Studios/wiki/wiki/culltag-configuration#transparent-blocks) let names through.

## What the client sees

For a blocked name, the server sends that viewer a sneaking flag. Vanilla hides the label behind cover. The target's pose and actual crouch state stay unchanged. The label stays hidden as the player moves behind the wall.

Each sweep repeats the check even when nobody moves. Opening a door can restore a name. Switching to spectator, moving out of range or changing dimensions also clears old overrides. A new connection starts with no overrides.

More nearby players mean more sightlines in both directions. Use [stats](https://github.com/Renasca-Studios/wiki/wiki/culltag-commands#reading-stats) to measure the cost on your own server.

[View on the website](https://renasca-studios.github.io/wiki/culltag/how-it-works/) | [CullTag](https://github.com/Renasca-Studios/wiki/wiki/culltag)
