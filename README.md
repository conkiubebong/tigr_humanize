# tigr-humanize

Format numbers in pure Tigr: byte sizes (IEC and SI), compact durations, one-decimal floats, and float text that matches what Rust prints. No module dependencies. Tested on Windows x64 and Linux x64.

## Install

```
daomai install tigr-humanize
```

## Quick start

```tigr
from humanize import humanize_bytes_binary, humanize_bytes_decimal, humanize_duration

def main() -> None:
    print(humanize_bytes_binary(1073741824))    # 1.0 GiB
    print(humanize_bytes_decimal(1000000))      # 1.0 MB
    print(humanize_duration(90061))             # 1d1h1m1s

main()
```

## Imports

| Import | Gives | Page |
|---|---|---|
| `humanize` | byte sizes | [Byte sizes](humanize/docs/byte-sizes.md) |
| `humanize` | durations | [Durations](humanize/docs/durations.md) |
| `humanize` | `format_one_decimal` | [Float text](humanize/docs/float-text.md) |
| `floatfmt` | Rust-style `{}` of an f64 and `{:.N}` of an f32 | [Float text](humanize/docs/float-text.md) |

Full index: [humanize/docs/README.md](humanize/docs/README.md). Licence: [MIT](humanize/LICENSE-MIT) or [Apache-2.0](humanize/LICENSE-APACHE).
