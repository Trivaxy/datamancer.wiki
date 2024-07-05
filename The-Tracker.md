When debugging, you often want to be able to keep tabs on specific values or variables in real-time. Datamancer provides a useful feature for this, known as the *tracker*.

You can control the tracker by adding and removing *entries* from it. Every entry is responsible for tracking arbitrary data and displaying it in any arbitrary way.

⚠️ The tracker can only be used by OP players.

# Entries

The tracker consists of *entries*, where every entry is simply a *template*. Working with the tracker is as simple as running commands to add and remove templates from it.

(Tip: to understand how the tracker is used, make sure you read the [Templates & Placeholders](https://github.com/Trivaxy/datamancer/wiki/Templates-&-Placeholders) page first.)

Suppose we want the tracker to track how many entities are currently alive. All it takes is one command:

- `/tracker add Alive: {count @e}`

The `Alive: {count @e}` is the template we pass as an argument. You can specify whatever string you want here and the placeholders will be expanded by the tracker.

On the left side of your screen, you will see the tracker pop up and do its work:

![image](https://github.com/Trivaxy/datamancer/assets/13611030/134b6fd1-e009-49c4-87e3-67c3e2902c86)

In just one command, you've successfully made the tracker count how many entities are alive.

The `0` at the left is simply the index of the entry, which is used to refer to them when working with the tracker.

Let's try some more things. We'll run the following commands:
- `/tracker add Standing on {state ~ ~-1 ~}`
- `/tracker add Time: {time realtime}`
- `/tracker add My position: {entity @s Pos}`

![image](https://github.com/Trivaxy/datamancer/assets/13611030/8ec4c1ad-3c34-41b0-ab4a-59ef869ccf7e)
 
Occasionally, you might see strange output like this:

![image](https://github.com/Trivaxy/datamancer/assets/13611030/caf5ae65-a8f9-4a69-bcb4-c9838b3bd156)

This simply means your template has incorrect syntax somewhere or an error happened when expanding the placeholders. Make sure you revise the template and try again.

That's basically all there is to the tracker! You simply add and remove templates as needed. You can, of course, get much more sophisticated than this - make sure to read up on all the different [placeholder types](https://github.com/Trivaxy/datamancer/wiki/Templates-&-Placeholders#placeholder-types).

## `/tracker add <template>`

Adds an entry to the tracker using the specified template.

## `/tracker remove <id>`

Removes an entry from the tracker based on its index.

## `/tracker clear`

Removes all entries from the tracker.




