# Changelog

Every release of grav-logger, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.4.0 (2026-12-29)

### Requirements

- Needs grav 1.25.0 or later.

### Changed

- `JsonFormatter` writes each line with the standard library's `Json.write`, with no string made per value: about
  18% fewer instructions a line. Apart from the fix below, the lines are byte for byte the same.

### Fixed

- `JsonFormatter` cut a whole number past 32 bits in the context to its low 32 bits (an id of
  1735689600123456, a time in microseconds). It is written whole.
- `LineFormatter` did the same to a whole number in its `key=value` fields.

## 0.3.0 (2026-12-29)

### Requirements

- Needs grav 1.24.0 or later.

### Added

- Context as names and values in turn, beside the map: `info("slow", "ms", 420)`,
  on `LogChannel` and `Logging`, and `log(level, message, ...)`.
- `Logging.stack("a", "b")` and `new StackHandler(h1, h2)`, beside the arrays.

### Changed

- `LineFormatter` also quotes a value with a control character (it did for a space, a
  quote and an empty value): a value with a line break could forge a line of its own.

### Fixed

- `RotatingFileHandler` stayed locked for good when a formatter threw or the day's file
  could not be opened: the next line, on any thread, waited forever.
- `SyslogHandler` gave `openlog` a pointer to its name that could be freed while syslog
  still used it.

### Performance

- `JsonFormatter` writes into one buffer instead of building a JSON tree (same output):
  40% fewer instructions a line, 237 to 130 ms for 50,000 lines (median of 25).
- `with()`: a call without a context of its own no longer copies the channel's: about
  a third fewer instructions, 150 to 94 ms.
- A message that no handler wants builds no record: 9.4 to 2.0 ms.
- `LineFormatter` makes no string for a whole number: 6% fewer instructions, which does
  not show in the time of a benchmark that writes to a file.

## 0.2.2 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- README: code examples are coloured on GitHub.

## 0.2.1 (2026-11-20)

### Performance

- `LineFormatter` and `JsonFormatter` walk a record's context with a loop
  instead of a closure made for every line, and the line formatter reserves
  its buffer up front: about 20% fewer instructions per logged line (the
  benchmark's 5,000 lines: 30.0M to 25.0M, the rest is its own string
  building and the `write` per line).

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

Leveled, structured logging for [Grav](https://github.com/venomous-maker/grav): named channels, pluggable handlers (a file, daily-rotating files, standard error, syslog, or several at once) and formatters (a human-readable line, or one JSON object per line) — Laravel's Log facade and Monolog's handlers, in one small package with no runtime underneath it but the standard library.
