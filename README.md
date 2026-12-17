# tulen-rdate-count

tulen-rdate-count validates calendar files for rdate count and reports problems in a stable, sortable format.

Rdate count checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about rdate count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/tulen-rdate-count/releases) and [wiki](https://github.com/tahuq/tulen-rdate-count/wiki)

## The problem

UID collisions make clients merge unrelated events. That alone justifies a check. Add the fact that recurrence rules with time zones expand differently across DST changes.

## Setup

```sh
npm install github:tahuq/tulen-rdate-count
```

Zero dependencies; requires Node 20 or newer.

## Quick start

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

## Checks

- VTIMEZONE blocks can disagree with the current IANA rules.
- Lines longer than 75 octets must be folded.
- All-day events use DATE values, not midnight date-times.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. VTIMEZONE blocks can disagree with the current IANA rules. Lines longer than 75 octets must be folded. All-day events use DATE values, not midnight date-times. Exceptions to a recurrence are stored as separate RECURRENCE-ID events.

## Example run

```
[FIXABLE] tulen-rdate-count event=1 UID collisions make clients merge unrelated events
[OK] tulen-rdate-count event=2 recurrence rules with time zones expand differently across D
[OK] tulen-rdate-count event=3 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] tulen-rdate-count event=4 lines longer than 75 octets must be folded
[FIXABLE] tulen-rdate-count event=5 all-day events use DATE values, not midnight date-times
[FIXABLE] tulen-rdate-count event=6 exceptions to a recurrence are stored as separate RECURRENCE
[WARN] tulen-rdate-count event=7 UID collisions make clients merge unrelated events
[WARN] tulen-rdate-count event=8 recurrence rules with time zones expand differently across D
[FIXABLE] tulen-rdate-count event=9 VTIMEZONE blocks can disagree with the current IANA rules
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
