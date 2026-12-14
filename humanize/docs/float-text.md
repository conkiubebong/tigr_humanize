# Float text

## One decimal digit

`format_one_decimal(value: float) -> str`, imported from `humanize`, writes a value with exactly one digit after the decimal point, rounding halves up.

```tigr
from humanize import format_one_decimal

def main() -> None:
    print(format_one_decimal(2.0))      # 2.0
    print(format_one_decimal(0.25))     # 0.3
    print(format_one_decimal(10.19))    # 10.2

main()
```

Pass a value of 0 or more. Negative input gives a wrong result: `-1.5` prints as `-2.6`.

## Matching Rust output

The `floatfmt` import is for programs that must produce the same number text as a Rust original.

| Function | Rust equivalent |
|---|---|
| `format_f64_display(x: float) -> str` | `format!("{}", x)` of an `f64` |
| `format_f32_fixed(x: float, places: int) -> str` | `format!("{:.N}", x)` of an `f32` |

```tigr
from floatfmt import format_f64_display, format_f32_fixed

def main() -> None:
    print(format_f64_display(1.5))                      # 1.5
    print(format_f64_display(0.0000001))                # 0.0000001
    print(format_f64_display(100000000000000000000.0))  # 100000000000000000000
    print(format_f32_fixed(0.125, 2))                   # 0.12
    print(format_f32_fixed(1.0005, 3))                  # 1.000
    print(format_f32_fixed(2.5, 0))                     # 2

main()
```

`format_f64_display` writes the shortest digits that read back as the same value, never with an exponent. It writes `NaN`, `inf`, `-inf`, and `-0` for negative zero.

`format_f32_fixed` converts `x` to binary32, then rounds its exact value to `places` decimal places with ties to even. It writes `NaN`, `inf` and `-inf` as Rust does. `places` must be from 0 to 9. The function does not check it.

## Limits

- `format_f64_display` takes its digits from `str(x)`. When the exact value of a double is a tie at the 17th digit, such as `1341538170625153.25`, Tigr picks the even neighbour and Rust the upper one.
- `format_f32_fixed` is slow for very large values, which it writes by repeated digit multiplication.

## How it is tested

`tests/test_floatfmt.tg` compares both functions with `tests/golden_f64.txt` and `tests/golden_f32.txt`, which the Rust program in `tests/gen_floatfmt` generated. The f32 cases cover 0 to 6 places; 7 to 9 places have no reference cases. The f64 generator leaves out the 17th-digit ties described above.
