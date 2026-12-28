# Taskwarrior `on-modify` hooks

Taskwarrior runs an `on-modify` hook **before saving a change to an existing task**. The hook receives both the original task and the proposed version. It can compare them to accept, adjust, or reject the change.

## Input and output

The hook receives two JSON objects on standard input (`stdin`), one per line.

1. The original task, before the change.
2. The proposed task, after Taskwarrior has applied the command.

For example, `task 42 modify priority:H` could produce the following input. Only the relevant fields are shown.

```
{"description":"Prepare report","priority":"M","status":"pending"}
{"description":"Prepare report","priority":"H","status":"pending"}
```

| Decision | Hook behavior                                                                   | Result                                                  |
| -------- | ------------------------------------------------------------------------------- | ------------------------------------------------------- |
| Accept   | Write the proposed task to `stdout` and exit with status `0`.                   | Taskwarrior saves the proposed change.                  |
| Adjust   | Edit the proposed task, write the result to `stdout`, and exit with status `0`. | Taskwarrior saves the version returned by the hook.     |
| Reject   | Write an explanatory message to `stdout` and exit with a nonzero status.        | Taskwarrior aborts the change and displays the message. |

When accepting or adjusting a change, return **one complete JSON object on a single line**, with the same task UUID.

## When it runs

`on-modify` is an event that also fires when a task is completed or deleted. To detect a completion, compare the two versions and check that `status` changed to `completed`. The same approach works for changes to fields such as `priority`, `project`, or `due`.

## Hook location

With hooks enabled, Taskwarrior looks for executable files whose names start with `on-modify` in the hooks directory. On this installation, an example path is `/home/ggomezsa/.task/hooks/on-modify-my-rule`. If multiple `on-modify` hooks are installed, Taskwarrior runs them in filename order.

[Taskwarrior Hooks documentation](https://taskwarrior.org/docs/hooks/?utm_source=chatgpt.com)
