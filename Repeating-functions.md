The `/repeat` command can be used to run a function a specified number of times. This is especially useful when used with the function profiler.

⚠️ This command can only be used by OP players.

Its syntax is `/repeat <count> <function>`, where `count` is an integer that's at least 1 and `function` is either a function name or a tag.

If a function name is specified, it will be run `<count>` times. If it is a tag, every function under that tag will be run `<count>` times.

**Examples:**
- `/repeat 100 my_pack:my_function`
- `/repeat 20 #minecraft:tick`

⚠️ `/repeat` does not place restrictions on how long it can run. Used improperly, it can easily cause your game or server to stall.


