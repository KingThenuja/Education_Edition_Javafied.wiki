
`pos(x, y, z)` is relative to you, `world(x, y, z)` is absolute. A value ending with `= ...` is optional; the stuff after the "=" is the default value.

Status: **works** = does what MakeCode does; **not yet** = accepted and checked, but it only prints a notice, and the program goes on.


## agent

| Python | JavaScript | Values (Parameters) | Status | What it does |
|---|---|---|---|---|
| `agent.teleport_to_player` | `agent.teleportToPlayer` | - | works | Brings the Agent to you. |
| `agent.move` | `agent.move` | direction, blocks = 1 | works | Moves the Agent in a direction, one block at a time. |
| `agent.turn` | `agent.turn` | direction | works | Turns the Agent left or right. |
| `agent.place` | `agent.place` | direction = forward | works | Places the block from the Agent's selected slot (or one you name) in a direction. |
| `agent.interact` | `agent.interact` | direction = forward | works | Uses the block the Agent is facing, like pressing a button or opening a door. |
| `agent.destroy` | `agent.destroy` | direction = forward | works | Breaks the block in a direction. The drops go into the Agent's inventory. |
| `agent.till` | `agent.till` | direction = forward | works | Turns grass or dirt in a direction into farmland. |
| `agent.attack` | `agent.attack` | direction = forward | works | Hits the nearest creature in a direction. |
| `agent.teleport` | `agent.teleport` | position, direction = south | works | Moves the Agent to a position and makes it face a compass direction. |
| `agent.set_assist` | `agent.setAssist` | assist, enabled = true | works | Turns an Agent helper on or off: placing blocks as it moves, or breaking what is in its way. |
| `agent.collect_all` | `agent.collectAll` | - | works | Picks up every item lying around the Agent. |
| `agent.collect` | `agent.collect` | item | works | Picks up the items of one kind lying around the Agent. |
| `agent.set_slot` | `agent.setSlot` | slot | works | Chooses which inventory slot (1 to 27) the Agent uses for placing. |
| `agent.set_item` | `agent.setItem` | item, count = 1, slot = 1 | creative | Puts items into a slot of the Agent's inventory (creative players only). |
| `agent.drop_all` | `agent.dropAll` | direction = forward | works | Drops everything the Agent carries, in a direction. |
| `agent.drop` | `agent.drop` | direction = forward, slot = 1, amount = 1 | works | Drops some items from one slot, in a direction. |
| `agent.transfer` | `agent.transfer` | quantity, source_slot, destination_slot | works | Moves items from one inventory slot to another. |
| `agent.wait` | `agent.wait` | ticks = 20 | works | Pauses the program. 20 ticks are 1 second. |

## player

| Python | JavaScript | Values (Parameters) | Status | What it does |
|---|---|---|---|---|
| `player.say` | `player.say` | message | works | Makes you say something in chat. |
| `player.teleport` | `player.teleport` | to | works | Teleports you to a position. |
| `player.execute` | `player.execute` | command | works | Runs a command as you. |
| `player.tell` | `player.tell` | target, message | works | Sends a private message to a target. |
| `player.run_chat_command` | `player.runChatCommand` | command | works | Runs a chat command as you. |
| `player.run_chat_command_with_arguments` | `player.runChatCommandWithArguments` | command, arguments = "" | works | Runs a chat command with its arguments as you. |

## blocks

| Python | JavaScript | Values (Parameters) | Status | What it does |
|---|---|---|---|---|
| `blocks.place` | `blocks.place` | block, position | works | Places one block at a position. |
| `blocks.fill` | `blocks.fill` | block, from, to, operation = REPLACE | works | Fills the space between two positions with a block. |
| `blocks.print` | `blocks.print` | text, block, position, direction = south | not yet | Writes text in blocks, starting at a position. |
| `blocks.replace` | `blocks.replace` | new_block, old_block, from, to | works | Swaps every block of one kind for another between two positions. |
| `blocks.clone` | `blocks.clone` | begin, end, destination, mask = REPLACE, mode = NORMAL | works | Copies the blocks between two positions to another place. |
| `blocks.clone_filtered` | `blocks.cloneFiltered` | begin, end, destination, block, mode = NORMAL | works | Copies only one kind of block between two positions to another place. |
| `blocks.save_structure` | `blocks.saveStructure` | name, from, to, include_entities = true, include_blocks = true, save_mode = MEMORY | not yet | Saves the area between two positions as a structure. |
| `blocks.load_structure` | `blocks.loadStructure` | name, to, rotation = DEGREES0, mirror = NONE, animation_mode = NONE, animation_seconds = 0, include_entities = true, include_blocks = true, integrity = 100 | works | Builds a saved structure at a position. |
| `blocks.delete_structure` | `blocks.deleteStructure` | name | not yet | Deletes a saved structure. |

## mobs

| Python | JavaScript | Values (Parameters) | Status | What it does |
|---|---|---|---|---|
| `mobs.spawn` | `mobs.spawn` | type, position | works | Spawns a creature at a position. |
| `mobs.kill` | `mobs.kill` | target | works | Kills the target. |
| `mobs.apply_effect` | `mobs.applyEffect` | effect, target, seconds, amplifier = 1 | works | Gives the target an effect for some seconds. |
| `mobs.clear_effect` | `mobs.clearEffect` | target | works | Removes every effect from the target. |
| `mobs.give` | `mobs.give` | target, item, amount = 1 | works | Gives items to the target. |
| `mobs.teleport_to_position` | `mobs.teleportToPosition` | target, position | works | Teleports the target to a position. |
| `mobs.teleport_to_player` | `mobs.teleportToPlayer` | target, destination | works | Teleports the target to another target. |
| `mobs.enchant` | `mobs.enchant` | target, enchantment, level = 1 | works | Enchants what the target is holding. |
| `mobs.execute_detect` | `mobs.executeDetect` | block, position, command | works | Runs a command if a block of one kind is at a position. |
| `mobs.execute` | `mobs.execute` | target, position, command | works | Runs a command as the target, at a position. |
| `mobs.spawn_particle` | `mobs.spawnParticle` | particle, position | works | Shows a particle effect at a position. |
| `mobs.target` | `mobs.target` | kind = LOCALPLAYER | works | A target: the nearest player, all players, and so on. Used inside other calls. |

## gameplay

| Python | JavaScript | Values (Parameters) | Status | What it does |
|---|---|---|---|---|
| `gameplay.set_weather` | `gameplay.setWeather` | weather | works | Changes the weather. |
| `gameplay.toggle_downfall` | `gameplay.toggleDownfall` | - | works | Switches between rain and clear weather. |
| `gameplay.time_set` | `gameplay.timeSet` | time | works | Sets the time of day. |
| `gameplay.time_add` | `gameplay.timeAdd` | amount | works | Moves the time of day forward. |
| `gameplay.set_difficulty` | `gameplay.setDifficulty` | difficulty | works | Changes the difficulty. |
| `gameplay.set_game_mode` | `gameplay.setGameMode` | mode, target | works | Changes a player's game mode. |
| `gameplay.title` | `gameplay.title` | target, title, subtitle = "" | works | Shows a big title (and a smaller subtitle) on a player's screen. |
| `gameplay.xp` | `gameplay.xp` | amount, target | works | Gives experience points. |
| `gameplay.set_game_rule` | `gameplay.setGameRule` | rule, enabled = true | works | Turns a game rule on or off. |
| `gameplay.time` | `gameplay.time` | time | works | A time of day: DAY, NIGHT, NOON, MIDNIGHT, SUNRISE or SUNSET. Used inside other calls. |

## loops

| Python | JavaScript | Values (Parameters) | Status | What it does |
|---|---|---|---|---|
| `loops.pause` | `loops.pause` | milliseconds | works | Waits for some milliseconds (1000 are 1 second). |
| `loops.run_in_background` | `loops.runInBackground` | handler | works | Runs a function next to the rest of the program, once. |
| `loops.forever` | `loops.forever` | handler | works | Runs a function again and again until you press Stop. |

## builder

| Python | JavaScript | Values (Parameters) | Status | What it does |
|---|---|---|---|---|
| `builder.move` | `builder.move` | direction, blocks = 1 | creative | Moves the Builder in a direction. |
| `builder.turn` | `builder.turn` | direction | creative | Turns the Builder left or right. |
| `builder.mark` | `builder.mark` | - | creative | Remembers where the Builder is. Lines, fills and walls start here. |
| `builder.teleport_to` | `builder.teleportTo` | position | creative | Moves the Builder to a position. |
| `builder.place` | `builder.place` | block | creative | Places a block where the Builder is. |
| `builder.trace_path` | `builder.tracePath` | block | creative | Places blocks along the path the Builder walked since the mark. |
| `builder.shift` | `builder.shift` | forward, up, left | creative | Jumps the Builder forward, up and to the left. |
| `builder.fill` | `builder.fill` | block | creative | Fills the box between the mark and the Builder. |
| `builder.line` | `builder.line` | block | creative | Draws a line from the mark to the Builder. |
| `builder.face` | `builder.face` | direction = north | creative | Makes the Builder face a compass direction. |
| `builder.set_origin` | `builder.setOrigin` | - | creative | Remembers the Builder's place as its origin. |
| `builder.teleport_to_origin` | `builder.teleportToOrigin` | - | creative | Sends the Builder back to its origin. |
| `builder.raise_wall` | `builder.raiseWall` | block, height | creative | Raises a wall along the walked path, this many blocks high. |
| `builder.copy` | `builder.copy` | - | creative | Copies the box between the mark and the Builder. |
| `builder.paste` | `builder.paste` | - | creative | Pastes the copied box where the Builder is. |
| `builder.push_state` | `builder.pushState` | - | creative | Remembers the Builder's place and direction. |
| `builder.pop_state` | `builder.popState` | - | creative | Goes back to the last remembered place and direction. |
| `builder.start_structure` | `builder.startStructure` | - | not yet | Starts recording what the Builder places as a structure. |
| `builder.save_structure` | `builder.saveStructure` | name, include_entities = true, replace_air_with_void = false | not yet | Saves the recorded structure. |
| `builder.load_structure` | `builder.loadStructure` | name, rotation = DEGREES0, mirror = NONE | creative | Builds a saved structure where the Builder is. |

## player

| Python | JavaScript | Values (Parameters) | Status | What it does |
|---|---|---|---|---|
| `player.on_died` | `player.onDied` | handler | works | Runs a function when you die. |
| `player.on_chat` | `player.onChat` | command, handler | works | Runs a function when you type this word in chat. |
| `player.on_arrow_shot` | `player.onArrowShot` | handler | works | Runs a function when you shoot an arrow. |
| `player.on_travelled` | `player.onTravelled` | method, handler | works | Runs a function for every block you travel that way: walking, swimming, riding... |
| `player.on_tell_command` | `player.onTellCommand` | command, handler | works | Runs a function when a /tell or /say message with exactly this text is sent. |
| `player.on_item_interacted` | `player.onItemInteracted` | item, handler | works | Runs a function when you use this item. |
| `player.on_teleported` | `player.onTeleported` | handler | works | Runs a function when you are teleported. |

## blocks

| Python | JavaScript | Values (Parameters) | Status | What it does |
|---|---|---|---|---|
| `blocks.on_block_placed` | `blocks.onBlockPlaced` | block, handler | works | Runs a function when you place this block. |
| `blocks.on_block_broken` | `blocks.onBlockBroken` | block, handler | works | Runs a function when you break this block. |

## mobs

| Python | JavaScript | Values (Parameters) | Status | What it does |
|---|---|---|---|---|
| `mobs.on_mob_killed` | `mobs.onMobKilled` | mob, handler | works | Runs a function when you kill this kind of mob. |

## shapes

| Python | JavaScript | Values (Parameters) | Status | What it does |
|---|---|---|---|---|
| `shapes.line` | `shapes.line` | block, from, to | creative | Draws a straight line of blocks between two positions. |
| `shapes.circle` | `shapes.circle` | block, center, radius, orientation, operation = REPLACE | creative | Draws a circle of blocks around a position. |
| `shapes.sphere` | `shapes.sphere` | block, center, radius, operation = REPLACE | creative | Draws a ball of blocks around a position. |

## The language around the calls

Python, JavaScript and Blocks all run the same calls. Around them, you can use:

| | Python | JavaScript | Blocks |
|---|---|---|---|
| Repeat | `for i in range(4):` | `for (let i = 0; i < 4; i++) { }` | `repeat 4` ... `end` |
| While | `while cond:` | `while (cond) { }` | |
| Over a list | `for x in my_list:` | `for (let x of myList) { }` | |
| Stop / skip a round | `break`, `continue` | `break;`, `continue;` | |
| Run next to the program, once | `loops.run_in_background(f)` | `loops.runInBackground(function () { })` | `background` ... `end` |
| Run again and again until Stop | `loops.forever(f)` | `loops.forever(function () { })` | `forever` ... `end` |
| When something happens | `player.on_chat("go", f)` | `player.onChat("go", function () { })` | `on chat go` ... `end` |
| Your own function | `def f(a: number) -> number:` | `function f(a: number): number { }` | |
| A function as a value | `loops.forever(f)`, `g = f` | `let g = function () { }` | |
| Lists | `[1, 2]`, `xs[0]`, `xs.append(3)`, `len(xs)`, `xs.pop()`, `xs.insert_at(i, v)`, `xs.remove_at(i)`, `xs.index_of(v)`, `xs.reverse()` | `[1, 2]`, `xs[0]`, `xs.push(3)`, `xs.length`, `xs.pop()`, `xs.insertAt(i, v)`, `xs.removeAt(i)`, `xs.indexOf(v)`, `xs.reverse()` | |
| Typed values | `list2: List[number] = []` | `let list2: number[] = []` | |

Types after a name are accepted and ignored. Numbers are whole numbers only. A list holds up to 1000 items, a program up to 5000 steps, and at most 8 things run at once.

## Events

The handler is recorded when the program runs and started every time the thing happens, until you press Stop or run the program again. Handlers run next to each other and next to the main program.

| Blocks | Python | Fires when | How it is noticed |
|---|---|---|---|
| `on died` | `player.on_died(f)` | you die | Fabric `AFTER_DEATH` |
| `on chat <word>` | `player.on_chat("word", f)` | the first word you type in chat is that word | Fabric `CHAT_MESSAGE` |
| `on arrow_shot` | `player.on_arrow_shot(f)` | you shoot an arrow | an arrow with you as owner appears |
| `on travelled <how>` | `player.on_travelled(WALK, f)` | you travel one block that way: walk, sprint, swim, fly, elytra, fall, climb, boat, minecart, horse, pig | the Agent watches where you are, every tick |
| `on tell <text>` | `player.on_tell_command("text", f)` | a `/tell` or `/say` message with exactly this text is sent | Fabric `COMMAND_MESSAGE`; it reaches every Agent, since the message's receiver is not known |
| `on item <item>` | `player.on_item_interacted(IRON_SHOVEL, f)` | you use that item, in the air or on a block | Fabric `UseItemCallback` / `UseBlockCallback` |
| `on teleported` | `player.on_teleported(f)` | you are moved more than 8 blocks in one tick | the Agent watches where you are, every tick |
| `on placed <block>` | `blocks.on_block_placed(FERN, f)` | you place that block | `BlockPlacedMixin` (add it to your mixins file) |
| `on broken <block>` | `blocks.on_block_broken(FERN, f)` | you break that block | Fabric `PlayerBlockBreakEvents.AFTER` |
| `on killed <mob>` | `mobs.on_mob_killed(SEA_TURTLE, f)` | you kill that kind of mob | Fabric `AFTER_DEATH` |

## Numbered copies: 25 of every event and loop

Every call that takes a function has 25 numbered copies, in every language: `player.on_chat`, `player.on_chat2`, `player.on_chat3` ... `player.on_chat25` (JavaScript: `player.onChat2` ...). That covers the ten events and `loops.run_in_background` and `loops.forever`.

- A call without a number of takes the **next free slot**, so several of them all keep working. A 26th is refused.
- A call with a number of uses **that slot**. Using the same number again replaces what was in it: a new handler replaces the old one, and a new loop replaces the running one.
- Different slots run side by side. `on_chat("hi", a)` and `on_chat2("hi", b)` both run when you type `hi`.
- Blocks mode: `forever2`, `background3`, `on chat2 hi`, `on died5`.
- Numbers outside 1 to 25 (`on_chat0`, `on_chat26`) are refused with a message.

---

## Languages

The Code Builder speaks nine languages. Pick one with the language button (a dropdown); a language that is still empty is filled from your blocks when you switch to it.

| Language | File | Calls are written | Notes |
|---|---|---|---|
| Blocks | .agentcommand | one command per line | the visual editor; code can't be turned back into blocks |
| Python | .py | `agent.move(FORWARD, 3)` | indent with 4 spaces |
| JavaScript | .js | `agent.move(FORWARD, 3);` | `let`, `function`, camelCase names |
| Lua | .lua | `agent.move(FORWARD, 3)` | `local`, `function ... end`, tables are lists and count from 1, `#t`, `..`, `table.insert` |
| Java | .java | `agent.move(FORWARD, 3);` | `public class Main` with `main`; arrays, `ArrayList`, lambdas `() -> { }` |
| C# | .cs | `Agent.Move(FORWARD, 3);` | `class Program` with `Main`; `List<int>`, `foreach`, lambdas `() => { }` |
| C++ | .cpp | `agent.move(FORWARD, 3);` | `int main()`; `std::vector`, range `for`, lambdas `[]() { }` |
| C | .c | `agent_move(FORWARD, 3);` | `int main(void)`; arrays; handlers are functions handed over by name |
| Rust | .rs | `agent.move_(FORWARD, 3);` | `fn main()`; `let`, `let mut`, `vec![]`, `for i in 0..4`, closures `\|\| { }` |

All of them run once to plan what the Agent does, with whole numbers only. Names work in any style (`teleport_to_player`, `teleportToPlayer`, `TeleportToPlayer`). `import`, `using`, `#include` and printing lines are skipped, and `main()` starts by itself. Division of whole numbers cuts off the rest (7 / 2 is 3) in Lua, Java, C#, C++, C and Rust. A name given a value inside a function changes the outer name of that name (Java, C#, C++, C, Rust, Lua and JavaScript); Python needs the name to be a local.

Not supported in the new languages: classes with fields and methods of their own (the class body is read as plain top-level code), generics beyond the list types above, `switch`, the `? :` operator, decimals, `match` in Rust, tables with names in Lua.

## Right-click menu (block editor)

On a block: Duplicate, Duplicate with blocks below, Copy, Cut, Add comment above, Collapse / Expand, Show / Hide extra values, What does this do?, Run from here, Delete block, Delete this and below.
On the workspace: Paste, Undo, Redo, Clean up blocks, Collapse all, Expand all, Reset view, Delete all blocks.
Ctrl+Z undoes, Ctrl+Y (or Ctrl+Shift+Z) redoes.

## Docs

The Docs button opens the documentation inside the editor (pages, search, examples in the language you choose). Its Wiki button opens `AgentEditorConfig.wikiUrl` (set in the mod settings, or as `DEFAULT_WIKI_URL` in the code).