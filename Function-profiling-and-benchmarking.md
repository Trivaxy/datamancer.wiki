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

Generates a text file report containing the information the profiler gathered. Typically, the output will look similar to this:
```
Function                   iter   time(μs)     
crawler:check_block        2636   0.000002          
crawler:try_move           4512   0.000665     
crawler:pre_crawl          3006   0.001331     
crawler:crawl              752    0.005319     
crawler:crawl_all          1002   0.005988          
```
Every row will list:
- The function's name
- How many times the function was run *while the profiler was active* (iter)
- The time it takes, on average, for the function to execute *once*. The unit is microseconds (μs).

If you are in singleplayer, a clickable link to the report will be printed in chat. Datamancer will typically save this file in `datamancer/function_report.txt` inside your game instance's directory. In multiplayer you will need to navigate to this file manually.

# Benchmarking Tips ⌚

Although the profiler does the heavy lifting for you, it's still important that you use it properly!

- Whenever you change the test input to a function, clear the profiler, otherwise you will get inaccurate results! For example, imagine benchmarking a `sort` function on an array with 50 elements, then trying 100 elements without clearing the profiler first. You'll get inaccurate results since the results will get muddled together. Another recommended solution is splitting the function, e.g `sort_50`, `sort_100`, etc.

- Run your functions many times! The more you run your function, the more accurate the results. Datamancer's `/repeat` command is very helpful for this. A good minimum is 100 times, but higher is better.

- It's safer to clear the profiler than to assume it doesn't have any data.

- Before you start working on a fresh batch of benchmarks, ensure your profiler is in an empty state.

- Keep the environment consistent (assuming it's needed)! Functions that depend on things such as world state, entities, etc typically perform differently based on what's happening in your world.

- Be wary that profiling functions which have a very low execution time can be tricky, as the output may suffer from noise. Repeating your benchmarks until you're confident in your results is important.
