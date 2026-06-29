# Agent Sprite Forge Skill Usage

This directory is for learning how to use the installed Agent Sprite Forge Codex skills.

Installed skills:

- `$generate2dsprite`: create and postprocess 2D sprites, animation sheets, props, spells, projectiles, impacts, summons, and transparent GIF exports.
- `$generate2dmap`: create 2D maps, layered maps, tilemaps, side-scroller stages, prop packs, collision/zones metadata, and engine-ready map bundles.

Original project:

- https://github.com/0x0funky/agent-sprite-forge

Installed locations on this machine:

- `C:\Users\Administrator\.codex\skills\generate2dsprite`
- `C:\Users\Administrator\.codex\skills\generate2dmap`
- `C:\Users\Administrator\.codex\skill-runtime\agent-sprite-forge`

## How To Invoke

In Codex, mention the skill name directly in your request:

```text
Use $generate2dsprite to create a 4-frame pixel-art idle animation for a small slime knight.
```

```text
Use $generate2dmap to create a top-down RPG forest shrine map with layered props, collision metadata, an encounter grass zone, and exits.
```

You can also describe the goal naturally. The skill is designed for Codex to infer sheet size, frame count, map mode, prop strategy, and postprocessing details.

## Sprite Prompts

Good sprite requests usually include:

- asset kind: player, NPC, creature, prop, spell, projectile, impact, summon, or FX
- action: idle, walk, run, attack, cast, shoot, hurt, death, projectile, impact, or explode
- view: topdown, side, or 3/4
- style: pixel art, clean HD, retro pixel, pixel-inspired, or match an existing reference
- output need: transparent sheet, frames, GIF, engine atlas, or separate FX/projectile/impact assets

Examples:

```text
Use $generate2dsprite to create a side-view clean HD goblin archer idle animation, 4 frames, transparent output and GIF preview.
```

```text
Use $generate2dsprite to create a top-down 4-direction walk sheet for a 16-bit RPG healer NPC.
```

```text
Use $generate2dsprite to create a spell bundle for a wizard casting a blue fire orb: caster cast sheet, projectile loop, and impact burst as separate assets.
```

For controllable heroes with multiple actions, ask for a `hero_action_bundle` style result:

```text
Use $generate2dsprite to create a side-view hero action bundle for a cyberpunk runner: idle, run, shoot body animation, separate muzzle flash, projectile, and impact assets.
```

## Map Prompts

Good map requests usually include:

- genre or mode: top-down RPG, Pokemon-like route, tower defense, survivors arena, side-scroller, tactical grid, room chunk, or flat battle background
- editability: baked image, layered raster, tilemap, Godot TileMap, Unity Tilemap, Tiled JSON, LDtk, or raw PNG/JSON
- gameplay needs: collision, walkable zones, exits, spawns, build slots, encounter zones, camera bounds, triggers
- prop strategy: separate props, y-sorted props, prop pack, platform strips, or one-by-one important props
- style and size: clean HD, retro pixel, pixel-inspired, side-view parallax, tile dimensions, pixel dimensions

Examples:

```text
Use $generate2dmap to create a clean HD top-down RPG forest shrine map using a layered raster pipeline, separate y-sorted props, precise collision, encounter grass zones, a rest point, and two exits.
```

```text
Use $generate2dmap to create a Pokemon-like town map as an editable tilemap with collision, building entrances, NPC spawn markers, and a flattened preview.
```

```text
Use $generate2dmap to create a side-scroller neon canal stage with parallax scenery layers, separate platforms, hazards, checkpoints, camera bounds, and collision metadata.
```

```text
Use $generate2dmap to create a tower defense forest pass scene with path metadata, build slots, blockers, spawn and exit hooks, separate props, and a QA preview.
```

## Useful Rules To Remember

- `$generate2dsprite` is for characters, creatures, props, projectiles, impact effects, spells, and animation sheets.
- `$generate2dmap` is for maps, levels, stages, collision, zones, scene metadata, and map previews.
- For playable maps, ask for layers, props, collision, zones, and metadata instead of only a single flat image.
- For hero attacks, request body animation separately from wide slash arcs, muzzle flashes, projectiles, and impacts.
- If using a reference image, show or attach the image in the Codex conversation before asking the skill to match it.

## Practice Flow

1. Start with a small sprite request.
2. Ask for one map with explicit collision/zones.
3. Ask for a map plus matching props.
4. Ask for a small playable prototype only after you are comfortable with the generated asset bundle.

## Generate2dsprite Learning Plan

For a step-by-step Chinese learning path for `$generate2dsprite`, see:

- [`learning/generate2dsprite/README.md`](./learning/generate2dsprite/README.md)
