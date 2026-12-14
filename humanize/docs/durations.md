# Durations

`humanize_duration(seconds: int) -> str` writes whole seconds with the units `d`, `h`, `m` and `s`, largest first and without spaces.

```tigr
from humanize import humanize_duration

def main() -> None:
    print(humanize_duration(0))         # 0s
    print(humanize_duration(90))        # 1m30s
    print(humanize_duration(3600))      # 1h
    print(humanize_duration(3661))      # 1h1m1s
    print(humanize_duration(90000))     # 1d1h
    print(humanize_duration(90061))     # 1d1h1m1s

main()
```

## Rules

- A unit whose value is 0 is left out.
- An input of 0 gives `0s`.
- The largest unit is the day (86400 seconds). There are no weeks, months or years.
- Pass a value of 0 or more. Negative input is not supported and gives a wrong result: `-1` prints as `23h59m59s`.
