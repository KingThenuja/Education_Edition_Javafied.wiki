<html>
<body>
<!--StartFragment--><html><head></head><body><blockquote>
<p>[!NOTE]<br>
<strong>Mod version while writing page:</strong> v1.0&lt;br&gt;<br>
<strong>Last updated:</strong> 12-06-2026&lt;br&gt;<br>
<strong>Issues note:</strong> IF YOU FIND ANY ISSUES, PROBLEMS OR ERRORS, REPORT THEM IMMEDIATELY IN &lt;a href="https://github.com/KingThenuja/Education_Edition_Javafied/issues"&gt;THE ISSUES TAB&lt;/a&gt;</p>
</blockquote>
<h1>Start Here</h1>
<h2>└─ Code Builder</h2>
<p>The Code Builder tells your Agent what to do using blocks or code. Shift + right-click the Agent to open it.</p>
<h3>├─ About the Agent</h3>
<ul>
<li><code>/agent create</code> makes your Agent or brings it to you. Right-click it to open its inventory.</li>
<li>The Agent can't be hurt. It collects what it digs into its own inventory, and it needs blocks in there to place them. If it has none, it says so (for example <code>could not place - the Agent carries no stone</code>).</li>
<li>A program stops with a message in chat when a step fails, such as moving into a wall.</li>
</ul>
<h3>├─ The Editor Buttons</h3>
<ul>
<li>Run: Send the program to the Agent and start it.&lt;br&gt;
Stop: Ends everything the Agent is doing.</li>
<li>Save: Keeps the program with the Agent and in the projects folder, found in <code>[minecraft instance] -&gt; agent -&gt; projects -&gt; [project name] -&gt; [project file name]</code></li>
<li>Export: Writes a file you can share, found in <code>[minecraft instance] -&gt; agent -&gt; exports -&gt; [project file name]</code></li>
<li>Import: Loads a file that you or someone shared, found in <code>[minecraft instance] -&gt; agent -&gt; imports -&gt; [imported file name]</code>. Files of every language can be imported (<code>.agentcommand</code>, <code>.py</code>, <code>.js</code>, <code>.lua</code>, <code>.java</code>, <code>.cs</code>, <code>.cpp</code>, <code>.c</code>, <code>.rs</code>).</li>
<li>Examples: Ready-made programs for you to run. Each one is written in every language.</li>
<li>Language: A dropdown with the 9 languages: Blocks, Python, JavaScript, Lua, Java, C#, C++, C and Rust.</li>
<li>Docs: Opens a built-in version of this wiki, with search and examples in the language you choose. Its Wiki button opens this page.</li>
</ul>
<h3>├─ Commands</h3>

Command | What it does
-- | --
/agent create (or /agent tp) | Brings your Agent to you, or makes one.
/agent stop | Ends everything the Agent is doing.
/agent run | Runs the program saved in your Agent. Works from anywhere, in any dimension, as long as the Agent's chunk is loaded.
/agent run <language> <code> | Runs code typed in the chat. The saved program stays as it was.


<h1>Fixing problems</h1>
<h2>├─ The program is refused</h2>
<ul>
<li><code>the agent has no action called 'x'</code>: check the spelling. Press Ctrl + Space after the dot to see the calls.</li>
<li><code>'direction' is not a direction</code>: use <code>FORWARD</code>, <code>BACK</code>, <code>LEFT</code>, <code>RIGHT</code>, <code>UP</code> or <code>DOWN</code> (<code>turn</code> uses <code>LEFT</code> or <code>RIGHT</code>).</li>
<li><code>missing ';' at the end of this line</code>: Java, C#, C++, C and Rust need a semicolon after each statement.</li>
<li><code>decimal numbers are not supported</code>: use whole numbers.</li>
<li><code>the program runs for too long</code>: a loop that never ends. Use <code>forever</code> to repeat for ever.</li>
</ul>
<h2>├─ The Agent can't do it</h2>
<ul>
<li><code>could not place - the Agent carries no stone</code>: put the block into the Agent's inventory (right-click the Agent).</li>
<li>Shapes and the Builder need creative mode.</li>
<li><code>Something went wrong in x</code>: a step failed. The message after it says why.</li>
</ul>
<h2>└─ Not supported</h2>
<ul>
<li>Printing a block of text to a screen (<code>blocks.print</code>), saving or deleting structures, and the builder's <code>start</code> and <code>save_structure</code>.</li>
<li>Code can't be turned back into blocks. Classes with their own fields and methods, generics beyond the list types, <code>switch</code>, the <code>? :</code> operator, decimals, Rust <code>match</code> and Lua tables with names are not read in the new languages.</li>
<li>The Agent only runs in places that are loaded.</li>
</ul>
<p>See <a href="https://claude.ai/chat/Calls-Reference">Calls Reference</a> for every call.</p></body></html><!--EndFragment-->
</body>
</html>> [!NOTE]
> **Mod version while writing page:** v1.0<br>
> **Last updated:** 12-06-2026<br>
> **Issues note:** IF YOU FIND ANY ISSUES, PROBLEMS OR ERRORS, REPORT THEM IMMEDIATELY IN <a href="https://github.com/KingThenuja/Education_Edition_Javafied/issues">THE ISSUES TAB</a>
>

# Start Here

## └─ Code Builder
The Code Builder tells your Agent what to do using blocks or code. Shift + right-click the Agent to open it.

### ├─ About the Agent
- `/agent create` makes your Agent or brings it to you. Right-click it to open its inventory.
- The Agent can't be hurt. It collects what it digs into its own inventory, and it needs blocks in there to place them. If it has none, it says so (for example `could not place - the Agent carries no stone`).
- A program stops with a message in chat when a step fails, such as moving into a wall.

### ├─ The Editor Buttons
- Run: Send the program to the Agent and start it.<br>
  Stop: Ends everything the Agent is doing.
- Save: Keeps the program with the Agent and in the projects folder, found in ```[minecraft instance] -> agent -> projects -> [project name] -> [project file name]```
- Export: Writes a file you can share, found in ```[minecraft instance] -> agent -> exports -> [project file name]```
- Import: Loads a file that you or someone shared, found in ```[minecraft instance] -> agent -> imports -> [imported file name]```. Files of every language can be imported (`.agentcommand`, `.py`, `.js`, `.lua`, `.java`, `.cs`, `.cpp`, `.c`, `.rs`).
- Examples: Ready-made programs for you to run. Each one is written in every language.
- Language: A dropdown with the 9 languages: Blocks, Python, JavaScript, Lua, Java, C#, C++, C and Rust.
- Docs: Opens a built-in version of this wiki, with search and examples in the language you choose. Its Wiki button opens this page.

### ├─ Commands
| Command | What it does |
|---|---|
| `/agent create` (or `/agent tp`) | Brings your Agent to you, or makes one. |
| `/agent stop` | Ends everything the Agent is doing. |
| `/agent run` | Runs the program saved in your Agent. Works from anywhere, in any dimension, as long as the Agent's chunk is loaded. |
| `/agent run <language> <code>` | Runs code typed in the chat. The saved program stays as it was. |

**Code in the chat**

Every statement ends with a semicolon. The language is `blocks`, `python`, `javascript`, `lua`, `java`, `csharp`, `cpp`, `c` or `rust` (also `py`, `js`, `cs`, `c#`, `c++`, `rs`). Leave it out for Blocks.

```
/agent run
/agent run python for i in range(4): agent.move(FORWARD, 3); agent.turn(RIGHT)
/agent run javascript for (let i = 0; i < 4; i++) { agent.move(FORWARD, 3); agent.turn(RIGHT); }
/agent run lua for i = 1, 4 do agent.move(FORWARD, 3); agent.turn(RIGHT) end
/agent run java for (int i = 0; i < 4; i++) { agent.move(FORWARD, 3); agent.turn(RIGHT); }
/agent run csharp for (int i = 0; i < 4; i++) { Agent.Move(FORWARD, 3); Agent.Turn(RIGHT); }
/agent run cpp for (int i = 0; i < 4; i++) { agent.move(FORWARD, 3); agent.turn(RIGHT); }
/agent run c for (int i = 0; i < 4; i++) { agent_move(FORWARD, 3); agent_turn(RIGHT); }
/agent run rust for _i in 0..4 { agent.move_(FORWARD, 3); agent.turn(RIGHT); }
/agent run repeat 4; move forward 3; turn right; end
```

- Blocks: the semicolons become line breaks. Python: the semicolons become line breaks too, and (as in real Python one-liners) everything after the colon of a `for`, `while`, `if` or `def` is inside it; `else:` and `elif` start again at the left.
- Java, C++, C and Rust code is put inside `main` for you, unless it has a `main` of its own. A last missing semicolon is added. C# can begin with statements. There are no `#include` or `import` lines in chat.
- The same strict checks apply as in the editor, so a wrong type or an undeclared name is explained.
- A chat line holds about 256 characters; use the Code Builder for longer programs.
- From a command block or a function: `execute as @p run agent run`.

### └─ Your first program
You are writing in Blocks. This builds a square with stone on every side.<br>
<img width="340" height="186" alt="image" src="https://github.com/user-attachments/assets/1df31b3d-946d-4dcb-b7e5-c99173cf7cb2" />

The Agent walks, turns and builds one step at a time. The Agent's messages (and mistakes in your program) appear in the Output.

# Languages
Every language can do everything the Agent can do. Switch with the language button: when a language is still empty, your blocks are turned into code for you.

- **Blocks**: Drag blocks together. Switching to a different language turns them into code, but code can't be turned back into blocks, so be wary.
- **Python**: The shortest. Indent with 4 spaces, no semicolons.
- **JavaScript**: `let`, `function`, braces and semicolons.
- **Lua**: `local`, `function ... end`, lists are `{1, 2}` and count from 1.
- **Java and C#**: put the program in `main`. Whole numbers only. C# writes `Agent.Move(...)`.
- **C++**: `int main()` with `std::vector` lists. **C** writes `agent_move(...)` and hands functions over by name.
- **Rust**: `fn main()`, `let`, `vec![1, 2]`, closures like `|| { ... }`. Write `move_` because `move` is a Rust keyword.

## ├─ The same program in each
**Blocks**<br>
<img width="340" height="186" alt="image" src="https://github.com/user-attachments/assets/1df31b3d-946d-4dcb-b7e5-c99173cf7cb2" />

**Python**<br>
```python
# Build a square, 4 sides
for i in range(4):
    agent.move(FORWARD, 3)
    agent.place("stone")
    agent.turn(RIGHT)
```

**JavaScript**<br>
```javascript
// Build a square, 4 sides
for (let i = 0; i < 4; i++) {
    agent.move(FORWARD, 3);
    agent.place("stone");
    agent.turn(RIGHT);
}
```

**Lua**<br>
```lua
-- Build a square, 4 sides
for i = 1, 4 do
  agent.move(FORWARD, 3)
  agent.place("stone")
  agent.turn(RIGHT)
end
```

**Java**<br>
```java
public class Main {
    public static void main(String[] args) {
        // Build a square, 4 sides
        for (int i = 0; i < 4; i++) {
            agent.move(FORWARD, 3);
            agent.place("stone");
            agent.turn(RIGHT);
        }
    }
}
```

**C#**<br>
```csharp
class Program
{
    static void Main()
    {
        // Build a square, 4 sides
        for (int i = 0; i < 4; i++) {
            Agent.Move(FORWARD, 3);
            Agent.Place("stone");
            Agent.Turn(RIGHT);
        }
    }
}
```

**C++**<br>
```cpp
int main() {
    // Build a square, 4 sides
    for (int i = 0; i < 4; i++) {
        agent.move(FORWARD, 3);
        agent.place("stone");
        agent.turn(RIGHT);
    }
    return 0;
}
```

**C**<br>
```c
int main(void) {
    // Build a square, 4 sides
    for (int i = 0; i < 4; i++) {
        agent_move(FORWARD, 3);
        agent_place("stone");
        agent_turn(RIGHT);
    }
    return 0;
}
```

**Rust**<br>
```rust
fn main() {
    // Build a square, 4 sides
    for _i in 0..4 {
        agent.move_(FORWARD, 3);
        agent.place("stone");
        agent.turn(RIGHT);
    }
}
```

## ├─ Typed languages are strict
Java, C#, C++, C and Rust check your program the way their compilers do, and explain what is wrong.

| The mistake | What you are told |
|---|---|
| `public static void e(msg)` | `parameter 'msg' needs a type, for example String msg or int count` |
| `string s = "x";` in Java | `unknown type 'string' (Java writes String)` |
| `x = 5;` with no declaration | `'x' is not declared. Declare it first, for example int x = 0;` |
| `int x = 1; int x = 2;` | `'x' is already declared in this block` |
| `int x = "hello";` | `'x' holds a whole number, but this value is text` |
| `e(5)` where `e` wants text | `'e' wants text for 'msg', but this is a whole number` |
| `return 5;` in a `void` method | `this method is void, so it can't return a value` |
| an `int` method with no `return` | `'e' has to give back a whole number: add a return` |
| a call in a Java class body | `In Java, code has to be inside a method, for example main` |
| no `main` at all | `there is no main: the program starts in public static void main(String[] args)` |
| `break;` outside a loop | `'break' only works inside a loop` |
| a missing `;` | `missing ';' at the end of this line` |

Rust may declare a name again (shadowing), and C# may begin with statements. C prototypes (`int twice(int n);`) are fine.

## └─ Good to know
- You run the program once to plan what the Agent does. Numbers are whole numbers, and a loop can't run for ever (use `forever` for that).
- Names of calls work in any style: `agent.teleport_to_player`, `agent.teleportToPlayer` and `Agent.TeleportToPlayer` all mean the same.
- `import`, `using`, `#include` and printing lines are allowed and ignored. In Java, C#, C and C++, `main()` starts by itself.
- Division of whole numbers cuts off the rest in Java, C#, C++, C, Rust and Lua (`7 / 2` is `3`).
- In every language except Python, a name given a value inside a function changes the outer name of that name.

# Blocks editor
## ├─ Building
- Click a category on the left, then drag a block out of the list onto the workspace.
- Drop a block under another one to snap it on, or into the mouth of a `repeat`, `forever`, or event block.
- Dragging a block takes every block below it with it. Drop it back on the list to throw it away.
- Click a value to type it, or click a choice to pick from a list. The **+** on a block shows its extra values.
- Drag the empty workspace (or use the mouse wheel) to move around.

## ├─ Variables, lists and functions (the More tab)
The More tab has three buttons: **Make a variable**, **Make a list** and **Make a function**. Each puts a block with a fresh name (`variable1`, `list1`, `function1`) on the workspace. Click the name to change it.

| Block | In Blocks text | What it does |
|---|---|---|
| set | `set size to 3` | Gives a variable a value (using a name makes the variable). |
| change | `change size by 1` | Adds to a variable. |
| make list | `make list heights 2, 4, 6` | Makes a list, or empties it. The items are optional (the **+**). |
| add | `add 5 to heights` | Adds an item to the end of a list. |
| for each | `for each h in heights` ... `end` | Runs the blocks inside once for every item. |
| define | `define side n, m` ... `end` | Your own block. The values are optional (the **+**). |
| call | `call side 3, 4` | Runs your own block. |

- A **value** is a number, `"text"`, `$name` for a variable, and sums with `+ - * %` and brackets, like `$size * 2`. Values work in the new blocks and in the counts of `repeat`, `move` and `wait`. A whole `$name` can also be the text of a call such as `player.say($msg)`. Several values are separated by commas.
- Functions can be called before their block, can call each other and can change variables.
- Names are lower case letters, digits and underscores, and can't be a word programming languages use (like `list` or `int`).
- A program with these blocks runs as the Python the blocks become, so what runs is exactly what you would read.

**Example: a square with a function**
```
set size to 3
define side n
  move forward $n
  place stone
  turn right
end
repeat 4
  call side $size
end
```

As Python:
```python
def side(n):
    agent.move(FORWARD, n)
    agent.place("stone")
    agent.turn(RIGHT)

size = 3
for i in range(4):
    side(size)
```

As Java:
```java
public class Main {
    static int size = 0;
    static void side(int n) {
        agent.move(FORWARD, n);
        agent.place("stone");
        agent.turn(RIGHT);
    }

    public static void main(String[] args) {
        size = 3;
        for (int i = 0; i < 4; i++) {
            side(size);
        }
    }
}
```

As Rust:
```rust
static mut size: i32 = 0;
fn side(n: i32) {
    unsafe {
        agent.move_(FORWARD, n);
        agent.place("stone");
        agent.turn(RIGHT);
    }
}

fn main() {
    unsafe {
        size = 3;
        for _i in 0..4 {
            side(size);
        }
    }
}
```

## ├─ Right-click menu
- On a block: Duplicate, Duplicate with blocks below, Copy, Cut, Add comment above, Collapse or Expand, Show or Hide extra values, What does this do?, Run from here, Delete block, Delete this and below.
- On the workspace: Paste, Undo, Redo, Clean up blocks, Collapse all, Expand all, Reset view, Delete all blocks.
- **Run from here** sends only that block and the blocks below it to the Agent, and keeps your program as it was.

## ├─ Keys
- Ctrl + Z undoes, Ctrl + Y (or Ctrl + Shift + Z) redoes.
- Esc closes a menu, then the editor.

## └─ Mistakes
A block with a mistake gets a red frame, and the status bar says what is wrong. Mistakes name the line of the Blocks text:

| Message | Meaning |
|---|---|
| `Line 2: 'nothing' is not defined` | A variable, list or function that was never made. |
| `Line 2: this block has no 'end'` | A `repeat`, `define`, `for each` or event is never closed. |
| `Line 2: 'end' without a matching block to close` | An `end` too many. |
| `Line 1: 'list' can't be used as a name` | The name is a word programming languages use. |
| `Line 2: unknown command 'fly'` | Not a command. |
| `Line 1: can't understand 'set a to banana'` | Values are numbers, `"text"` or `$variables`. |

# Code editor
- Suggestions pop up as you type. Up and Down choose, Tab or Enter accepts, Esc closes. Ctrl + Space opens them by hand. They include the modifiers and types of the language (`public`, `static`, `sealed`, `String`, `fn`, `mut` ...) and ready-made lines such as `main`.
- The grey text after the cursor shows what accepting would add. The row above the popup predicts a whole call.
- Tab indents the selected lines. New lines keep the indent of the line above, one level deeper after a `:`, `{`, `then`, `do` or `repeat`.
- Select with Shift + arrows or the mouse. Ctrl + A selects all; Ctrl + C, Ctrl + X and Ctrl + V copy, cut and paste.
- Long lines scroll sideways with the slider under the code.
- Mistakes are underlined in red and listed under Problems as you type.
- Problems lists mistakes; Output shows what the Agent says; Notes explains the call under the cursor.

## └─ Settings
Found in Mod Menu, in the mod's config screen, under **Code Builder**.

| Setting | Default | What it does |
|---|---|---|
| New programs start in | Blocks | The language an Agent's first program opens in. |
| Start with an example | on | A new, empty program starts with a small example. |
| Keep open after Run | on | Stay in the editor when you press Run. |
| Wiki link | empty | The address the Docs screen's Wiki button opens. |
| Suggestions popup | on | Shows what you could type as you type. |
| Suggestion rows | 8 (3 to 10) | How many suggestions the popup lists. |
| Grey preview | on | Shows what accepting the suggestion would add. |
| Auto-indent | on | New lines keep the indent. |
| Tab size | 4 (2 to 8) | How many spaces one indent is. |
| Syntax colours | on | Colours keywords, calls, numbers, text and comments. |
| Indent guides | on | Thin lines for each level of indent. |
| Highlight current line | on | Lightens the line the cursor is on. |
| Check while typing | on | Marks mistakes as you type. |
| Snap distance | 16 (6 to 40) | How close a dragged block has to be to snap on. |
| Undo steps | 50 (5 to 200) | How many changes Ctrl + Z can take back. |
| Show block count | on | Shows how many blocks the program has. |

# Cheat sheet

## Blocks
Blocks are written as one command per line when you export them. Drag the blocks instead, or type:
```
move forward 3
place stone
turn right
repeat 4
  move forward 2
  turn right
end
on chat go
  move forward 3
end
```

## Python

**Move, place and turn**

```python
agent.move(FORWARD, 3)
agent.place("stone")
agent.turn(RIGHT)
```

**Repeat**

```python
for i in range(4):
    agent.move(FORWARD, 2)
    agent.turn(RIGHT)
```

**A variable**

```python
n = 3
agent.move(UP, n)
```

**If and else**

```python
n = 3
if n > 2:
    agent.move(UP)
else:
    agent.move(DOWN)
```

**While**

```python
n = 3
while n > 0:
    agent.move(UP)
    n -= 1
```

**A list**

```python
heights = [2, 4]
for h in heights:
    agent.move(UP, h)
```

**Your own function**

```python
def side(n):
    agent.move(FORWARD, n)
    agent.turn(RIGHT)

side(3)
```

**Do something when you type go in chat**

```python
def on_chat_1():
    agent.move(FORWARD, 3)

player.on_chat("go", on_chat_1)
```

## JavaScript

**Move, place and turn**

```javascript
agent.move(FORWARD, 3);
agent.place("stone");
agent.turn(RIGHT);
```

**Repeat**

```javascript
for (let i = 0; i < 4; i++) {
    agent.move(FORWARD, 2);
    agent.turn(RIGHT);
}
```

**A variable**

```javascript
let n = 3;
agent.move(UP, n);
```

**If and else**

```javascript
let n = 3;
if (n > 2) {
    agent.move(UP);
} else {
    agent.move(DOWN);
}
```

**While**

```javascript
let n = 3;
while (n > 0) {
    agent.move(UP);
    n--;
}
```

**A list**

```javascript
let heights = [2, 4];
for (let h of heights) {
    agent.move(UP, h);
}
```

**Your own function**

```javascript
function side(n) {
    agent.move(FORWARD, n);
    agent.turn(RIGHT);
}

side(3);
```

**Do something when you type go in chat**

```javascript
player.onChat("go", function () {
    agent.move(FORWARD, 3);
});
```

## Lua

**Move, place and turn**

```lua
agent.move(FORWARD, 3)
agent.place("stone")
agent.turn(RIGHT)
```

**Repeat**

```lua
for i = 1, 4 do
  agent.move(FORWARD, 2)
  agent.turn(RIGHT)
end
```

**A variable**

```lua
local n = 3
agent.move(UP, n)
```

**If and else**

```lua
local n = 3
if n > 2 then
  agent.move(UP)
else
  agent.move(DOWN)
end
```

**While**

```lua
local n = 3
while n > 0 do
  agent.move(UP)
  n = n - 1
end
```

**A list**

```lua
local heights = {2, 4}
for _, h in ipairs(heights) do
  agent.move(UP, h)
end
```

**Your own function**

```lua
function side(n)
  agent.move(FORWARD, n)
  agent.turn(RIGHT)
end

side(3)
```

**Do something when you type go in chat**

```lua
player.on_chat("go", function()
  agent.move(FORWARD, 3)
end)
```

## Java
Put the lines inside `main`. Functions go outside it.

**Move, place and turn**

```java
agent.move(FORWARD, 3);
agent.place("stone");
agent.turn(RIGHT);
```

**Repeat**

```java
for (int i = 0; i < 4; i++) {
    agent.move(FORWARD, 2);
    agent.turn(RIGHT);
}
```

**A variable**

```java
int n = 3;
agent.move(UP, n);
```

**If and else**

```java
int n = 3;
if (n > 2) {
    agent.move(UP);
} else {
    agent.move(DOWN);
}
```

**While**

```java
int n = 3;
while (n > 0) {
    agent.move(UP);
    n--;
}
```

**A list**

```java
int[] heights = {2, 4};
for (int h : heights) {
    agent.move(UP, h);
}
```

**Your own function**

```java
static void side(int n) {
    agent.move(FORWARD, n);
    agent.turn(RIGHT);
}

side(3);
```

**Do something when you type go in chat**

```java
player.onChat("go", () -> {
    agent.move(FORWARD, 3);
});
```

## C#
Put the lines inside `main`. Functions go outside it.

**Move, place and turn**

```csharp
Agent.Move(FORWARD, 3);
Agent.Place("stone");
Agent.Turn(RIGHT);
```

**Repeat**

```csharp
for (int i = 0; i < 4; i++) {
    Agent.Move(FORWARD, 2);
    Agent.Turn(RIGHT);
}
```

**A variable**

```csharp
int n = 3;
Agent.Move(UP, n);
```

**If and else**

```csharp
int n = 3;
if (n > 2) {
    Agent.Move(UP);
} else {
    Agent.Move(DOWN);
}
```

**While**

```csharp
int n = 3;
while (n > 0) {
    Agent.Move(UP);
    n--;
}
```

**A list**

```csharp
var heights = new List<int> { 2, 4 };
foreach (var h in heights) {
    Agent.Move(UP, h);
}
```

**Your own function**

```csharp
static void side(int n) {
    Agent.Move(FORWARD, n);
    Agent.Turn(RIGHT);
}

side(3);
```

**Do something when you type go in chat**

```csharp
Player.OnChat("go", () => {
    Agent.Move(FORWARD, 3);
});
```

## C++
Put the lines inside `main`. Functions go outside it.

**Move, place and turn**

```cpp
agent.move(FORWARD, 3);
agent.place("stone");
agent.turn(RIGHT);
```

**Repeat**

```cpp
for (int i = 0; i < 4; i++) {
    agent.move(FORWARD, 2);
    agent.turn(RIGHT);
}
```

**A variable**

```cpp
int n = 3;
agent.move(UP, n);
```

**If and else**

```cpp
int n = 3;
if (n > 2) {
    agent.move(UP);
} else {
    agent.move(DOWN);
}
```

**While**

```cpp
int n = 3;
while (n > 0) {
    agent.move(UP);
    n--;
}
```

**A list**

```cpp
std::vector<int> heights = {2, 4};
for (int h : heights) {
    agent.move(UP, h);
}
```

**Your own function**

```cpp
void side(int n) {
    agent.move(FORWARD, n);
    agent.turn(RIGHT);
}

side(3);
```

**Do something when you type go in chat**

```cpp
player.on_chat("go", []() {
    agent.move(FORWARD, 3);
});
```

## C
Put the lines inside `main`. Functions go outside it.

**Move, place and turn**

```c
agent_move(FORWARD, 3);
agent_place("stone");
agent_turn(RIGHT);
```

**Repeat**

```c
for (int i = 0; i < 4; i++) {
    agent_move(FORWARD, 2);
    agent_turn(RIGHT);
}
```

**A variable**

```c
int n = 3;
agent_move(UP, n);
```

**If and else**

```c
int n = 3;
if (n > 2) {
    agent_move(UP);
} else {
    agent_move(DOWN);
}
```

**While**

```c
int n = 3;
while (n > 0) {
    agent_move(UP);
    n--;
}
```

**A list**

```c
int heights[] = {2, 4};
for (int k = 0; k < 2; k++) {
    int h = heights[k];
    agent_move(UP, h);
}
```

**Your own function**

```c
void side(int n) {
    agent_move(FORWARD, n);
    agent_turn(RIGHT);
}

side(3);
```

**Do something when you type go in chat**

```c
void on_chat_1(void) {
    agent_move(FORWARD, 3);
}

player_on_chat("go", on_chat_1);
```

## Rust
Put the lines inside `main`. Functions go outside it.

**Move, place and turn**

```rust
agent.move_(FORWARD, 3);
agent.place("stone");
agent.turn(RIGHT);
```

**Repeat**

```rust
for _i in 0..4 {
    agent.move_(FORWARD, 2);
    agent.turn(RIGHT);
}
```

**A variable**

```rust
let mut n = 3;
agent.move_(UP, n);
```

**If and else**

```rust
let mut n = 3;
if n > 2 {
    agent.move_(UP);
} else {
    agent.move_(DOWN);
}
```

**While**

```rust
let mut n = 3;
while n > 0 {
    agent.move_(UP);
    n -= 1;
}
```

**A list**

```rust
let heights = vec![2, 4];
for h in &heights {
    agent.move_(UP, *h);
}
```

**Your own function**

```rust
fn side(n: i32) {
    agent.move_(FORWARD, n);
    agent.turn(RIGHT);
}

side(3);
```

**Do something when you type go in chat**

```rust
player.on_chat("go", || {
    agent.move_(FORWARD, 3);
});
```

# Events
An event runs a function when something happens, next to the rest of your program. Events and loops replace the one before them with the same name; to keep several, give each its own number from 1 to 25 on the end (`on_chat2`, `onChat3`, or `on chat2 stop` in Blocks).

**When you type `go` in chat, the Agent moves forward 3**

**Blocks**

```text
on chat go
  agent.move(FORWARD, 3)
end
```

**Python**

```python
def on_chat_1():
    agent.move(FORWARD, 3)
player.on_chat("go", on_chat_1)
```

**JavaScript**

```javascript
player.onChat("go", function () {
    agent.move(FORWARD, 3);
});
```

**Lua**

```lua
player.on_chat("go", function()
  agent.move(FORWARD, 3)
end)
```

**Java**

```java
public class Main {
    public static void main(String[] args) {
        player.onChat("go", () -> {
            agent.move(FORWARD, 3);
        });
    }
}
```

**C#**

```csharp
class Program
{
    static void Main()
    {
        Player.OnChat("go", () => {
            Agent.Move(FORWARD, 3);
        });
    }
}
```

**C++**

```cpp
int main() {
    player.on_chat("go", []() {
        agent.move(FORWARD, 3);
    });
    return 0;
}
```

**C**

```c
void on_chat_1(void) {
    agent_move(FORWARD, 3);
}

int main(void) {
    player_on_chat("go", on_chat_1);
    return 0;
}
```

**Rust**

```rust
fn main() {
    player.on_chat("go", || {
        agent.move_(FORWARD, 3);
    });
}
```

**All events**

| Blocks | Call | When it runs |
|---|---|---|
| `on arrow_shot` | `player.on_arrow_shot(...)` | Runs the blocks inside it whenever you shoot an arrow. |
| `on broken` | `blocks.on_block_broken(...)` | Runs the blocks inside it whenever you break this block. |
| `on chat` | `player.on_chat(...)` | Runs the blocks inside it whenever the first word you type in chat is this word. |
| `on died` | `player.on_died(...)` | Runs the blocks inside it whenever you die. |
| `on item` | `player.on_item_interacted(...)` | Runs the blocks inside it whenever you use this item. |
| `on killed` | `mobs.on_mob_killed(...)` | Runs the blocks inside it whenever you kill this kind of mob. |
| `on placed` | `blocks.on_block_placed(...)` | Runs the blocks inside it whenever you place this block. |
| `on teleported` | `player.on_teleported(...)` | Runs the blocks inside it whenever you are teleported. |
| `on tell` | `player.on_tell_command(...)` | Runs the blocks inside it when a /tell or /say message with exactly this text is sent. |
| `on travelled` | `player.on_travelled(...)` | Runs the blocks inside it for every block you travel that way. |

# Fixing problems
## ├─ The program is refused
- `the agent has no action called 'x'`: check the spelling. Press Ctrl + Space after the dot to see the calls.
- `'direction' is not a direction`: use `FORWARD`, `BACK`, `LEFT`, `RIGHT`, `UP` or `DOWN` (`turn` uses `LEFT` or `RIGHT`).
- `missing ';' at the end of this line`: Java, C#, C++, C and Rust need a semicolon after each statement.
- `decimal numbers are not supported`: use whole numbers.
- `the program runs for too long`: a loop that never ends. Use `forever` to repeat for ever.

## ├─ The Agent can't do it
- `could not place - the Agent carries no stone`: put the block into the Agent's inventory (right-click the Agent).
- Shapes and the Builder need creative mode.
- `Something went wrong in x`: a step failed. The message after it says why.

## └─ Not supported
- Printing a block of text to a screen (`blocks.print`), saving or deleting structures, and the builder's `start` and `save_structure`.
- Code can't be turned back into blocks. Classes with their own fields and methods, generics beyond the list types, `switch`, the `? :` operator, decimals, Rust `match` and Lua tables with names are not read in the new languages.
- The Agent only runs in places that are loaded.

See [[Calls Reference](https://claude.ai/chat/Calls-Reference)](Calls-Reference) for every call.