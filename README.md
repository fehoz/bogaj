# bogaj

Need step watch for cron schedules without pulling in a framework? bogaj does that one job in plain TypeScript.

bogaj: compact cron utility for step watch (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about step watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/bogaj/releases) and [wiki](https://github.com/fehoz/bogaj/wiki)

## Usage

```sh
npx bogaj input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, @reboot and other macros are not portable across schedulers. Second, time zones must be explicit or the host clock decides.

## Install

```sh
npm install github:fehoz/bogaj
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Some implementations accept seconds as a sixth field and others reject it.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N expressions |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

@reboot and other macros are not portable across schedulers. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Daylight-saving transitions can skip or repeat a scheduled hour. Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic.

## Example report

```
bogaj: expression 1: fix - @reboot and other macros are not portable across schedulers
bogaj: expression 2: ok - time zones must be explicit or the host clock decides
bogaj: expression 3: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
bogaj: expression 4: fix - daylight-saving transitions can skip or repeat a scheduled h
bogaj: expression 5: fix - some implementations accept seconds as a sixth field and oth
bogaj: expression 6: warn - quiet hours spanning midnight need wrap-around logic
bogaj: expression 7: ok - @reboot and other macros are not portable across schedulers
bogaj: expression 8: warn - time zones must be explicit or the host clock decides
bogaj: expression 9: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
