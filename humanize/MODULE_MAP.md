# Module map

## Capabilities

Install `tigr_humanize` with `daomai install tigr_humanize` and import `humanize` or `floatfmt`. There are no external module dependencies. The release declares Windows x64. The current source also passes its tests on Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Format byte counts in IEC units such as KiB and MiB | `humanize_bytes_binary` | `humanize/__init__.tg` |
| Format byte counts in decimal SI units such as KB and MB | `humanize_bytes_decimal` | `humanize/__init__.tg` |
| Render nonnegative whole seconds as compact days, hours, minutes and seconds | `humanize_duration` | `humanize/__init__.tg` |
| Format nonnegative values with one decimal digit | `format_one_decimal` | `humanize/__init__.tg` |
| Write an f64 as Rust `{}` does | `format_f64_display` | `floatfmt.tg` |
| Write an f32 as Rust `{:.N}` does | `format_f32_fixed` | `floatfmt.tg` |

Byte-size functions use exact integer rounding. The float helpers require a backend with floating-point support.

See the [documentation](docs/README.md).

- Distribution: `tigr_humanize`
- Import identifiers: `humanize`, `floatfmt`

## Source ownership

- `humanize/__init__.tg` (import `humanize`)
- `floatfmt.tg` (import `floatfmt`)

## Public API

- `humanize/__init__.tg`: `format_one_decimal(value: float)`
- `humanize/__init__.tg`: `humanize_bytes_binary(n: int)`
- `humanize/__init__.tg`: `humanize_bytes_decimal(n: int)`
- `humanize/__init__.tg`: `humanize_duration(seconds: int)`
- `floatfmt.tg`: `format_f64_display(x: float)`
- `floatfmt.tg`: `format_f32_fixed(x: float, places: int)`

## Dependencies

- No import edges found.
