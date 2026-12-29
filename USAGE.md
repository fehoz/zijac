# Using zijac

This usage guide shows how to run zijac on Markdown files, from a one-off line fix check to a step in a CI job.

```sh
npx zijac input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N files |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
