> [!NOTE]
> **Mod version while writing page:** v1.0<br>
> **Last updated:** 12-04-2026<br>
> **Issues note:** IF YOU FIND ANY ISSUES OR PROBLEMS, REPORT THEM IMMEDIATELY IN <a href="https://github.com/KingThenuja/Education_Edition_Javafied/issues">THE ISSUES TAB</a>
>
# Start Here

## Code Builder
The Code Builder tells your agent what to do using blocks or code. Shift + right-click the Agent to open it.

### The Editor Buttons
- Run: Send the program to the Agent and start it.<br>
  Stop: Ends everything the Agent is doing.
- Save: Keeps the program with the Agent and in the projects folder found in ```[minecraft instance] -> agent -> projects -> [project name] -> [project file name]```
- Export: Writes a file you can share, found in ```[minecraft instance] -> agent -> exports -> [project file name]```
- Import: Loads a file that you or someone shared, found in ```[minecraft instance] -> agent -> imports -> [imported file name]```
- Examples: Ready-Made programs for you to run. Each one is written in every coding language.
- Language: Pick between these 9 languages: Blocks, Python, JavaScript, Lua, Java, C#, C++, C, and Rust.
- Docs: Open a built-in docs/wiki just like this one for every supported language.

### Your first program
You are writing in Blocks. This builds a square with stone on every side.<br>
<img width="340" height="186" alt="image" src="https://github.com/user-attachments/assets/1df31b3d-946d-4dcb-b7e5-c99173cf7cb2" />

The Agent walks, turns, and builds one step at a time. The Agent's messages (and mistakes in your program) appear in the Output.

# Languages
Every language can do everything the Agent can do. Switch the languages with the language button; when a language is still empty, your blocks are turned into code for you.

- Blocks: Drag blocks together. Switching to a different language turns them into code, but this can't be reversed, so be wary.
- Python: The shortest. Indent with 4 spaces, no semicolons.
- JavaScript: Let, function, braces, and semicolons.
- Lua: local, function ... end, lists are {1, 2} and count from 1.
- Java and C#: put the program in main. Whole numbers only. C# writes Agent.Move(...).
- C++: int main() with std::vector lists. C writes agent_move(...) and hands functions over by name.
- Rust: fn main(), let, vec![1, 2], closures like || { ... }. Write move_ because move is a Rust keyword.

**The same program in each:**

**Blocks**<br>
<img width="340" height="186" alt="image" src="https://github.com/user-attachments/assets/1df31b3d-946d-4dcb-b7e5-c99173cf7cb2" />

**Python**
```python
# Build a square, 4 sides
for i in range(4):
   agent.move(FORWARD, 3)
   agent.place("stone")
   agent.turn(RIGHT)
```
**JavaScript**
```javascript
// Build a square, 4 sides
for (let i = 0; i < 4; i++) {
   agent.move(FORWARD, 3)
   agent.place("stone")
   agent.turn(RIGHT)
}
```
**Lua**
```lua
-- Build a square, 4 sides
for i = 1, 4 do
   agent.move(FORWARD, 3)
   agent.place("stone")
   agent.turn(RIGHT)
end
```
**Java**
```java
public class Main {
   public static void main(String[] args) {
      // Build a square, 4 sides     
      for (let i = 0; i < 4; i++) {
         agent.move(FORWARD, 3);
         agent.place("stone");
         agent.turn(RIGHT);
      }
   }
}
```
**C#**
```cs
class Program 
{
   static void main() 
   {
      // Build a square, 4 sides     
      for (let i = 0; i < 4; i++) {
         agent.move(FORWARD, 3);
         agent.place("stone");
         agent.turn(RIGHT);
      }
   }
}
```
**C++**
```cpp
int main() {
   // Build a square, 4 sides     
   for (let i = 0; i < 4; i++) {
      agent.move(FORWARD, 3);
      agent.place("stone");
      agent.turn(RIGHT);
   }
}
```
**C**
```c
int main(void) {
   // Build a square, 4 sides     
   for (let i = 0; i < 4; i++) {
      agent.move(FORWARD, 3);
      agent.place("stone");
      agent.turn(RIGHT);
   }
   return 0;
}
```
**Rust**
```rs
fn main() {
   // Build a square, 4 sides     
   for _i in 0..4 {
      agent.move(FORWARD, 3);
      agent.place("stone");
      agent.turn(RIGHT);
   }
}
```

**Good to know**
- You run the program once to plan what the Agent does. Numbers are whole numbers, and a loop can't run for ever (use forever for that).
- Names of calls work in any style (not case sensitive to a certain point): agent.teleport_to_player, agent.teleportToPlayer and Agent.TeleportToPlayer all mean the same.
- Import, using, #include and printing lines are allowed and ignored. In Java, C#, C and C++, main() starts by itself.
- Division of whole numbers cuts off the rest in Java, C#, C++, C, Rust and Lua (7 / 2 is 3).

# Blocks editor   
## Building  
- Click a category on the left, then drag a block out of the list onto the workspace.
- Drop a block under another one to snap it on, or into the mouth of a repeat, forever, or event block.
- Dragging a block takes every block below it with it. Drop it back on the list to throw it away.
- Click a value to type it, or click a choice to pick from a list. The + on a block shows its extra values.
- Drag the empty workspace (or use the mouse wheel) to move around.

## Right-click menu
- On a block: Duplicate, Duplicate with blocks below, Copy, Cut, Add comment above, Collapse or Expand, Show or Hide extra values, What does this do?, Run from here, Delete, Delete this and below.
- On the workspace: Paste, Undo, Redo, Clean up blocks, Collapse all, Expand all, Reset view, Delete all blocks.
- Run from here sends only that block and the blocks below it to the Agent, and keeps your program as it was.

## Keys
- Ctrl + Z undoes, Ctrl + Y (or Ctrl + Shift + Z) redoes.
- Esc closes a menu, then the editor.

## Mistakes
A block with a mistake gets a red frame, and the status bar says what is wrong.

# Code editor");
- Suggestions pop up as you type. Up and Down choose, Tab or Enter accepts, Esc closes. Ctrl + Space opens them by hand.
- The grey text after the cursor shows what accepting would add. The row above the popup predicts a whole call.
- Tab indents the selected lines. New lines keep the indent of the line above (settings: Auto-indent, Tab size).
- Select with Shift + arrows or the mouse. Ctrl + A selects all; Ctrl + C, Ctrl + X, and Ctrl + V copy, cut, and paste.
- Long lines scroll sideways with the slider under the code.");
- Mistakes are underlined in red and listed under Problems as you type (turn this off in the settings).
- Problems lists mistakes, Output shows what the Agent says, Notes explains the call under the cursor.
        
# Cheat sheet
        
        