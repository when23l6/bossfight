Persistent instructions for Claude Code. These rules apply to every session in this project.

Architecture Doc


If docs/architecture.md does not exist, create it before doing anything else. Keep it short (under ~60 lines): directory layout, main modules and their responsibilities, how data flows between them.
Read docs/architecture.md when the task requires understanding project structure. Do not guess the structure from memory.
After any task that changes the structure (new module, moved files, new directory), update docs/architecture.md in the same session.


Workflow


Multi-task requests: decompose, then run each subtask in an isolated subagent. When a request contains multiple subtasks:

First produce a numbered subtask list with a one-line spec for each (inputs, outputs, files involved).
Execute every subtask in this same session, in order — do not stop and ask between subtasks.
Run each subtask via the Task tool (a subagent with a fresh context). Give the subagent ONLY: its own subtask spec, docs/architecture.md, and the minimal interface facts it needs from earlier subtasks (e.g. a function signature). Never pass the previous subtask's conversation, reasoning, or full output.



Plan before editing. Within each subtask, before modifying code, list the files to read and the files to create/change with a one-line reason each, then execute exactly that plan.
Batch approval-required actions at the start and end. Anything that needs my confirmation — running bash commands, touching files outside the project root — must be gathered and requested together at the beginning of the task (setup) or at the very end (finalization). Never interrupt the middle of the work with permission requests. If a mid-task command is truly unavoidable, note it in the upfront plan so it can be approved in advance.


Code Structure


Never use a flat structure. Organize code into directories by responsibility. New files go into the appropriate subdirectory — never dump files into the project root or a single folder.
Hard limit: 300 lines of code per file. If a file would exceed 300 lines, split it into smaller modules before continuing. If an existing file is already over 300 lines, flag it and propose a split rather than growing it.


Do Not


Do not modify files unrelated to the current subtask.