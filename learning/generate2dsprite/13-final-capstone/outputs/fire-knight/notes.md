# Fire Knight Capstone Notes

Lesson: 13-final-capstone
Bundle: side-view fire knight mini asset pack
Style: clean pixel fantasy

## Asset Plan

- idle body: 2x2, body-only, stable feet anchor
- run body: 2x3, body-only, stable feet anchor
- attack body: 2x2, body-only, no large slash, projectile, impact, or detached dust
- slash fx: 2x2, standalone overlay FX
- hit impact spark: 2x2, standalone impact FX

## QC Notes

- Body actions use repeated identity anchors: dark charcoal plate armor, red-orange heated edges, ember chest core, compact horned helmet, small flame plume, short dark red scarf/cape strip, flame-forged sword.
- Attack body is separated from slash and impact so the character body is not shrunk by a wide FX bounding box.
- Slash FX and hit impact are standalone assets intended to be layered by the game runtime.
- Per project instruction, outputs keep raw solid-magenta PNGs. No extra background removal pass was performed.
