# tint

Badge-style custom help for Blood's built-in `cli` parser, ported from Rust's
[`clor`](../clor) (`rupa`-style `USAGE` / `COMMANDS` / `OPTIONS` banners, Chalk-compatible
ANSI sequences, aligned columns).

`tint` does not replace the parser: it hijacks the `cli.Usage` value that
`cli.parse<T>` / `cli.run<T>` produce for `-h`, `--help` and `--help-all`, and renders
the badge page from the exact same `cli.Spec` facts (including subcommand help).
Running a command with no subcommand prints the same badge help page instead of the
plain built-in error, while keeping Blood's native exit code (`2`). Other parse errors
are rendered in the badge style too (`ERROR` / `USAGE` banners) via
`tint.report_to_stdout` / `tint.run`; `--version` and completions pass through untouched.

## Workspace

- `tint/` — the library (`style.blood`, `render.blood`, `lib.blood`)
- `demo/` — executable CLI used to compile-test and demo the library

`tint` declares no CLI flags and never reads argv or env for its own config: the caller
constructs a `tint.Config` explicitly (using `Theme`, `ColorChoice` and the config fields).

## Usage

```blood
@derive(cli.Command)
@cli.Command(name: "basic", about: "A basic demo program", version: "0.0.0")
pub struct Basic {
    commands: Commands,
}

pub fn main() -> u8 needs { std.sys.Env, std.sys.Stdio } {
    let cfg = tint.Config { theme: tint.Theme.Default, color: tint.ColorChoice.Auto, ..tint.Config.default() }
    tint.run<Basic>(cfg, { args => handle(args)? })
}
```

Or handle the `cli.Usage` yourself:

```blood
try {
    let args: Basic = tint.parse<Basic>(std.os.args())?
    handle(args)?
} catch {
    std.sys.IoError { .. } => 1,
    u => tint.report<Basic>(u, tint.Config.default()),
}
```

## Configuration

`Config` (derives `std.Default`):

| field | default | meaning |
|---|---|---|
| `theme` | `Theme.Default` | `Default` (green/blue/yellow badges), `Minimal` (soft foregrounds), `Vibrant` (bright fills) |
| `color` | `ColorChoice.Auto` | `Auto` honors `NO_COLOR`, `FORCE_COLOR`, `CLICOLOR_FORCE`, `CLICOLOR=0`, `TERM=dumb` and TTY detection; `Always` / `Never` override |
| `replace_help` | `true` | swap `-h` / `--help` / `--help-all` pages |
| `show_help_without_subcommand` | `true` | print badge help when no subcommand was given (native exit code kept) |
| `style_errors` | `true` | render other parse errors with `ERROR` / `USAGE` badges |

`ColorChoice.Auto` itself honors `NO_COLOR`, `FORCE_COLOR`, `CLICOLOR_FORCE`,
`CLICOLOR=0`, `TERM=dumb` and TTY detection when deciding whether to emit ANSI escapes;
it does not affect parsing.

## Running the demo

```sh
blood build demo.main -o /tmp/demo
/tmp/demo
/tmp/demo --help
FORCE_COLOR=1 /tmp/demo --help
/tmp/demo run --help
/tmp/demo run -n 3 -v
```

## Verification

```sh
blood check
blood lint
blood test
blood build demo.main -o /tmp/demo
```
