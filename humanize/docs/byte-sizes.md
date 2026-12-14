# Byte sizes

| Function | Step | Units |
|---|---|---|
| `humanize_bytes_binary(n: int) -> str` | 1024 (IEC) | `B`, `KiB`, `MiB`, `GiB`, `TiB`, `PiB` |
| `humanize_bytes_decimal(n: int) -> str` | 1000 (SI) | `B`, `KB`, `MB`, `GB`, `TB`, `PB` |

```tigr
from humanize import humanize_bytes_binary, humanize_bytes_decimal

def main() -> None:
    print(humanize_bytes_binary(512))       # 512 B
    print(humanize_bytes_binary(1536))      # 1.5 KiB
    print(humanize_bytes_decimal(1500))     # 1.5 KB
    print(humanize_bytes_binary(1048575))   # 1024.0 KiB
    print(humanize_bytes_decimal(999999))   # 1000.0 KB

main()
```

## Rules

- A value below one step is printed as a whole number with `B` and no decimal point.
- A larger value has exactly one decimal digit, rounded half up. The calculation uses integers only.
- The unit is chosen before rounding, so a value just under the next unit prints as `1024.0 KiB` or `1000.0 KB`, as the last two lines above show.
- `PiB` and `PB` are the largest units. Larger values keep that unit, for example `2000.0 PiB`.
- A negative value is not scaled: `-1024` prints as `-1024 B`.
