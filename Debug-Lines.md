When debugging functions, it's helpful to be able to print debug messages in chat to inspect and verify what your function is doing.

This is typically achievable via `tellraw`, but it is limited and cumbersome to use for this purpose. Datamancer introduces a feature called *debug lines* which allow you to write out text as a template, expand it with data dynamically, and then send the result to OP players.

Debug lines start with a `#!` (making them compatible with vanilla, as they won't do anything there). The rest of the line is called the debug line's *template*, which will be modified with the data you specify inside *placeholders*. When function execution reaches a debug line, it will be processed and printed to chat.


For example:
```mcfunction
#! This is a debug line!
```
This will be printed to chat as-is. Cool, but boring:

![image](https://github.com/Trivaxy/datamancer/assets/13611030/689915dd-03cc-4370-a133-03068c0ddf8d)

# Placeholders
Debug lines shine once you start using *placeholders*. A placeholder is a string inside your template which will expand when it is processed into another string containing the data you request.

It's best illustrated with an example:
```mcfunction
scoreboard players set @s coins 80
#! I have {score @s coins} coins in my balance.
```
The above debug line has the placeholder `{score @s coins}`. This placeholder will retrieve the score for the specified entity and objective and substitute itself with that score. The result is this:

![image](https://github.com/Trivaxy/datamancer/assets/13611030/34259b6b-2a79-4f26-ad0a-40161ff97818)

That's much more interesting.

The syntax for a placeholder is simply `{placeholder}`. If the placeholder takes arguments, such as the one from above, they are separated by whitespace: `{placeholder arg1 arg2 ...}`. Placeholders can have optional arguments as well.

Placeholder arguments are often the exact same ones vanilla uses. For example, you can pass any entity selector as the first argument to `score`, since placeholders often rely on vanilla doing all the parsing for them. In other words, the arguments you typically write out for regular commands are also the ones placeholders work with, so there really isn't anything specifically unique to placeholders. For example, if a placeholder expects a block position, then supply it with a block position the same way you would for normal commands (e.g `{block ~ ~5 ~}`) and it will work exactly as you'd expect.

Let's try passing in more than one entity to the `score` placeholder.
```mcfunction
scoreboard players set Player1 coins 50
scoreboard players set Player2 coins 100
scoreboard players set Player3 coins 200
#! The coins everyone has are {score @e[type=player] coins}
```
![image](https://github.com/Trivaxy/datamancer/assets/13611030/59869689-6dcb-4ccd-b95c-3c664cfcf5d1)

Some placeholders don't have a problem with it!