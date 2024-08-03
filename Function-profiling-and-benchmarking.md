Datamancer comes with a *function profiler* that will gather execution information in the background as your functions run. The profiler is an immensely useful tool for benchmarking your functions and figuring out, on average, how fast they run / how much time they take. It will provide you with insight when it comes to investigating TPS drops, timing how fast your functions run, and comparing the execution speed of different functions.

⚠️ The function profiler can only be used by OP players.

Interacting with the profiler is done by the `/fprofile` command. 

## `/fprofile start`

Starts (or resumes) the profiler. While it is active, it will time the execution of any function that runs and gather data on it.

## `/fprofile stop`

Stops the profiler. This does not erase the data collected.

## `/fprofile clear`

Clears the profiler's data and makes it start from scratch.

⚠️ The function profiler is automatically restarted whenever you reload datapacks.

## `/fprofile dump`

Generates a table containing the information the profiler gathered. Here is an example output after profiling 3 functions:
```
╔═══════════════════════╤═════════════╤═════════════════════════╤═════════════╤═════════════╤════════════╗
║ Function              │ Mean (μs)   │ Standard Deviation (μs) │ Min (μs)    │ Max (μs)    │ Iterations ║
╠═══════════════════════╪═════════════╪═════════════════════════╪═════════════╪═════════════╪════════════╣
║       utils:fill_flat │ 2154.02000  │ 88.43291                │ 2089.00000  │ 2452.00000  │ 100        ║
╟───────────────────────┼─────────────┼─────────────────────────┼─────────────┼─────────────┼────────────╢
║   utils:setblock_flat │ 7476.56000  │ 222.36548               │ 7194.00000  │ 8138.00000  │ 100        ║
╟───────────────────────┼─────────────┼─────────────────────────┼─────────────┼─────────────┼────────────╢
║ utils:clone_flat_near │ 48943.38000 │ 5164.21646              │ 43876.00000 │ 65675.00000 │ 100        ║
╚═══════════════════════╧═════════════╧═════════════════════════╧═════════════╧═════════════╧════════════╝
```

The table consists of different columns describing various aspects about a function:
- **Function**: The profiled function's name
- **Mean**: The average time it takes for the function to run
- **Standard Deviation**: A statistical value that describes how variable the running time for your function is. A low standard deviation relative to the mean indicates the function will likely have consistent and predictable performance, while a higher standard deviation suggests greater variability in execution times.
- **Min**: The minimum amount of time it took to run your function on a particular invocation.
- **Max**: The maximum amount of time it took to run your function on a particular invocation.
- **Iterations**: The amount of times your function was run while the profiler was enabled. 

If you are in singleplayer, a clickable link to the generated report will be printed in chat. Datamancer will typically save this file in `datamancer/function_report.txt` inside your game instance's directory. In multiplayer you will need to navigate to this file manually.

Sometimes, the report may mention *overflows* occurring. An overflow happens when too many commands execute during function invocation, which causes execution to terminate without the function completing. This limit is controlled by the gamerule `maxCommandChainLength`. If overflows happen while you are profiling functions, try increasing the gamerule substantially to avoid them.

Additionally, you can specify which column to sort the table by and whether to do it in ascending or descending order by using this syntax:
`/fprofile dump [column] [ascending|descending]`. If nothing is specified, the default is sorting by mean execution time in descending order. Here are a few examples:
- `/fprofile dump iterations ascending` will sort the table according to iterations in ascending order
- `/fprofile dump min` will sort the table according to minimum execution time in descending order (if ascending/descending isn't specified, descending is the default)

# Benchmarking Tips ⌚

Although the profiler does the heavy lifting for you, it's still important that you use it properly!

- Whenever you change the test input to a function, clear the profiler, otherwise you will get inaccurate results! For example, imagine benchmarking a `sort` function on an array with 50 elements, then trying 100 elements without clearing the profiler first. You'll get inaccurate results since the results will get muddled together. Another recommended solution is splitting the function, e.g `sort_50`, `sort_100`, etc.

- Run your functions many times! The more you run your function, the more accurate the results. Datamancer's `/repeat` command is very helpful for this. A good minimum is 100 times, but higher is better.

- **Watch out for functions that take a long time**. If the number of commands executed exceeds `maxCommandChainLength`, the game will terminate the function, which may lead to inconsistent data.

- It's safer to clear the profiler than to assume it doesn't have any data. Before you start working on a fresh batch of benchmarks, ensure your profiler is in an empty state.

- [Debug lines](https://github.com/Trivaxy/datamancer/wiki/Debug-Lines) do have a performance impact, so avoid using them in a function you are profiling.

- Keep the environment consistent (assuming it's needed)! Functions that depend on things such as world state, entities, etc typically perform differently based on what's happening in your world.

- Be wary that profiling functions which have a very low execution time can be tricky, as the output may suffer from noise. Repeating your benchmarks until you're confident in your results is important.
