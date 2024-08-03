Datamancer provides a mechanic known as *templates*. These function similarly to function macros, however, their purpose is not to construct new commands and execute them, but simply to expand *placeholders* with data. They benefit you greatly when it comes to debugging and development.

There are two places in Datamancer where templates are used:
- [Debug Lines](https://github.com/Trivaxy/datamancer/wiki/Debug-Lines)
- The [Tracker](https://github.com/Trivaxy/datamancer/wiki/Tracker)

# Syntax

The syntax for templates and placeholders is incredibly simple.


A *template* can be any string whatsoever. Within a template, you can write *placeholders* which get substituted with data. When a template is processed, all these placeholders are expanded and you are given the resulting string.

The syntax of a placeholder is `{placeholder_type arg1 arg2 ...}`. An example of a template is `I have {score @s coins}!`, which when expanded (and assuming the player has `10` coins in the `coins` objective) will turn to `I have 10 coins!`

A placeholder type that takes no arguments is written simply as `{placeholder_type}`. A single placeholder type can be supplied with different numbers of arguments, which can change its behavior.

The actual arguments that are passed to placeholders are often the exact same kinds of arguments used in vanilla commands. For example, if a placeholder expects an entity selector, you can write any entity selector. If it expects a coordinate, you can write any coordinate in whatever form you want. In other words, the parsers for the arguments in placeholders are, in most cases, the same parsers used by vanilla commands!


# Placeholder Types

## `score`
*Arguments:*
- *entity selector* (targets)
- *objective* (objective name)

*Example:* `{score @e[tag=flag] hits}`

Will find the score for all targets in the specified objective and expand into a comma-separated list of scores.

## `entity`
*Arguments:*
- *entity selector* (max 1 entity)
- *path* (nbt path, optional)

*Example:* `{entity @s}`

Will expand into the NBT data for the entity. If `path` is specified, the NBT data at that path will be used instead.

## `block`
*Arguments:*
- *block position*
- *path* (nbt path, optional)

*Example:* `{block 0 ~10 0 Items[0].id}`

Will expand into the NBT data for the block entity at the given position. If `path` is specified, the NBT data at that path will be used instead.

## `storage`
*Arguments:*
- *resource location*
- *path* (nbt path, optional)

*Example:* `{storage foo:bar SomeData.Baz}`

Will expand into the NBT data in the specified storage. If `path` is specified, the NBT data at that path will be used instead.

## `list`
*Arguments:*
- *entity selector*

*Example:* `{list @a}`

Will expand into a comma-separated list of names for every entity found.

## `state`
*Arguments:*
- *block position*

*Example:* `{state ~ 0 ~}`

Will expand into the block state at the given position. The result is in the form `BlockName[property1=...,property2=...]`.

## `at`
*Arguments:*
- *entity selector* (optional)

*Example:* `{at}`

Will expand into the coordinates of the current execution context. If an entity selector is specified, will expand into a comma-separated list of coordinates for every entity found.

## `count`
*Arguments:*
- *entity selector*

*Example:* `{count @e[type=armadillo]}`

Will expand into the number of entities found by the selector.

## `time`
*Arguments:*
- *type* (`day`, `daytime`, `gametime`, `realtime`)

*Example:* `{time gametime}`

Will expand into different time values depending on the **type** specified:
- `day`: the number of in-game days passed
- `daytime`: the number of game ticks since dawn
- `gametime`: the age of the world in game ticks
- `realtime`: the formatted system date and time

For `day`, `daytime`, and `gametime`, the result is equivalent to the result of running the command `/time query <type>`.

## `looking`
*Arguments:*
- *entity selector* (raycast source, max 1 entity, optional)
- *float* (range, optional)

*Example:* `{looking @e[tag=minigame.gunowner,limit=1] 20}` 

Performs a raycast with the specified entity's eyes as the origin, travelling in the direction the entity is looking. If no entity selector is specified, then the current context's executor is used.
This ray will travel up to the specified range in blocks, with the placeholder expanding into the first block or entity hit. If no range is specified, the default is 5 blocks. The maximum allowed range is 100 blocks.