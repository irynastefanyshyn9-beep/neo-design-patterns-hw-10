A console TODO application built with the **Command design pattern**.
How the Command Pattern is implemented

Every action on tasks is encapsulated as a separate command class implementing the `Command` interface (`execute`, `undo`, `redo`):

| Command | Action |
|---|---|
| `AddTaskCommand` | Adds a task to the list |
| `RemoveTaskCommand` | Removes a task; saves a copy for restoration |
| `UpdateTaskCommand` | Updates task fields; saves the previous state |
| `CompleteTaskCommand` | Toggles `completed`; saves the previous status |

All commands are executed through `CommandHistory` — the single dispatcher that:
- maintains a stack of executed commands,
- delegates `execute`, `undo`, and `redo` calls to the appropriate command,
- tracks the current position in the stack.

`TaskManager` is the public API of the application — it creates commands and passes them to `CommandHistory`.

Running the project

bash
npm install
npx ts-node ./src/main.ts

How undo/redo works

- undo — calls `undo()` on the last executed command and moves the index back. Each command knows how to reverse its own action: `RemoveTaskCommand` restores the saved task, `UpdateTaskCommand` restores the old state, `CompleteTaskCommand` restores the previous `completed` value.
- redo — moves the index forward and calls `redo()` on the next command (which by default re-runs `execute()`).
- If a new command is executed after one or more `undo` calls, the undone branch is cleared and `redo` is no longer available for it.
