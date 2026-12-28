
# Taskwarrior `on-exit` hooks

Taskwarrior runs an `on-exit` hook **after command processing, just before displaying the command output**. The hook can inspect tasks affected by the command, perform follow-up actions, and display feedback to the user.

## Input and output

The hook receives **zero or more JSON objects** on standard input (`stdin`), one per line. Each object represents a task added or modified by the command. A read-only command can leave `stdin` empty, and a bulk update can supply multiple lines. Read until end of input to handle both cases.

For example, `task 119 done` could supply the following input. Only the relevant fields are shown.

```json
{"description":"Workday Timesheet","project":"gizmo","status":"completed","due":"20261129T230000Z"}
```

The hook can write a plain-text message to `stdout`. Taskwarrior displays it as feedback at the end of the command. Exit with status `0` for success. If the hook exits with a nonzero status, Taskwarrior reports an error. The original task change has already been processed by this point.

## When to use it

Use `on-exit` for actions that follow a task change. For example, when the hook sees a completed `Workday Timesheet` in the `gizmo` project, it can calculate the last weekday of the following month and create the next task with a separate `task rc.hooks=off add` command. The `rc.hooks=off` override prevents the nested command from invoking hooks again.

An `on-exit` hook sees the resulting task state. If you need to compare the original and proposed values or reject a change before it is saved, use `on-modify`.

## Hook location

With hooks enabled, Taskwarrior looks for executable files whose names start with `on-exit` in the hooks directory. On this installation, an example path is `/home/ggomezsa/.task/hooks/on-exit-workday-timesheet`. If multiple `on-exit` hooks are installed, Taskwarrior runs them in filename order.

[Taskwarrior Hooks documentation](https://taskwarrior.org/docs/hooks/)

| Decision | Hook behavior                                                                   | Result                                                  |
| -------- | ------------------------------------------------------------------------------- | ------------------------------------------------------- |
| Accept   | Write the proposed task to `stdout` and exit with status `0`.                   | Taskwarrior saves the proposed change.                  |
| Adjust   | Edit the proposed task, write the result to `stdout`, and exit with status `0`. | Taskwarrior saves the version returned by the hook.     |
| Reject   | Write an explanatory message to `stdout` and exit with a nonzero status.        | Taskwarrior aborts the change and displays the message. |


# Example Usage
The following on-exit hook creates a new task due on the last working Friday of the following month when a specific task is marked as done.

```
 %> mkdir -p ~/.local/libexec/taskwarrior
 %> vim ~/.local/libexec/taskwarrior/workday-timesheet.mjs
 ...
 %> ln -s $HOME/.local/libexec/taskwarrior/workday-timesheet.mjs $HOME/.task/hooks/on-exit-workday-timesheet
```

`workday-timesheet.mjs`
```
import { execFileSync } from 'node:child_process';
import { readFileSync } from 'node:fs';

const description = 'Workday Timesheet';
const project = 'gizmo';
const tasktags = '+workday';

const pragueMonth = new Intl.DateTimeFormat('en', {
  timeZone: 'Europe/Prague',
  year: 'numeric',
  month: 'numeric',
});

function nextDueDate(due) {
  // Taskwarrior exports dates as YYYYMMDDTHHMMSSZ.
  const iso = due.replace(
    /^(\d{4})(\d{2})(\d{2})T(\d{2})(\d{2})(\d{2})Z$/,
    '$1-$2-$3T$4:$5:$6Z',
  );
  const parts = pragueMonth.formatToParts(new Date(iso));
  const year = Number(parts.find(({ type }) => type === 'year').value);
  const month = Number(parts.find(({ type }) => type === 'month').value);

  // Day zero of the month after the target month is its last day.
  const deadline = new Date(Date.UTC(year, month + 1, 0));
  while (deadline.getUTCDay() === 0 || deadline.getUTCDay() === 6) {
    deadline.setUTCDate(deadline.getUTCDate() - 1);
  }
  return deadline.toISOString().slice(0, 10);
}

function runTask(...args) {
  return execFileSync(
    'task',
    ['rc.hooks=off', 'rc.verbose=nothing', 'rc.dateformat=Y-M-D', ...args],
    { encoding: 'utf8', timeout: 10_000 },
  );
}

try {
  const lines = readFileSync(0, 'utf8').split('\n').filter(line => line.trim());

  for (const line of lines) {
    const task = JSON.parse(line);
    if (
      task.status !== 'completed' ||
      task.project !== project ||
      task.description !== description ||
      !task.due
    ) {
      continue;
    }

    const deadline = nextDueDate(task.due);
    const filters = [`project:${project}`, `due:${deadline}`];
    const existing = JSON.parse(runTask(...filters, 'status.not:deleted', 'export'));
    if (existing.some(task => task.description === description)) {
      continue;
    }

    runTask('add', description, ...filters, tasktags);
    console.log(`Created ${description} with due date ${deadline}.`);
  }
} catch (error) {
  console.log(`Could not schedule the next ${description}: ${error.message}`);
  process.exitCode = 1;
}
```

```
%> task add "Workday Timesheet" due:2026-11-30 project:gizmo
Created task 119.
```
