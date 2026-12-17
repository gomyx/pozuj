# pozuj

pozuj is a TypeScript utility that inspects measured quantities for round fix issues and returns a precise exit code.

pozuj - round fix for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/pozuj/releases) and [wiki](https://github.com/gomyx/pozuj/wiki)

## Motivation

The short version: dimensionless ratios still need a stated base to compare. Also, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx pozuj sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:gomyx/pozuj
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
pozuj [repair] quantity #1: dimensionless ratios still need a stated base to compare
pozuj [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
pozuj [pass] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
pozuj [note] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
pozuj [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
pozuj [note] quantity #6: the abbreviation m can mean metre or minute depending on con
pozuj [pass] quantity #7: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

pozuj only handles round fix for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
