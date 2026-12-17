# Using tulen-rdate-count

This usage guide shows how to run tulen-rdate-count on calendar files, from a one-off rdate count check to a step in a CI job.

```sh
npx tulen-rdate-count sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
