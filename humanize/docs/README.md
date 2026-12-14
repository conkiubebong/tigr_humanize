# tigr-humanize documentation

Install with `daomai install tigr-humanize`. The module has no dependencies.

| Page | Contents |
|---|---|
| [Byte sizes](byte-sizes.md) | `humanize_bytes_binary`, `humanize_bytes_decimal` |
| [Durations](durations.md) | `humanize_duration` |
| [Float text](float-text.md) | `format_one_decimal`, `format_f64_display`, `format_f32_fixed` |

## Platforms

The tests pass on Windows x64 and Linux x64 with DaoMai 0.2.7. `update.json` lists `windows-x64` as the verified target of the releases. Other targets have not been tested.

## Running the tests

From the repository root on Windows:

```
powershell -ExecutionPolicy Bypass -File tests\run_tests.ps1
```

The runner builds and runs `tests/smoke_test.tg` and `tests/test_floatfmt.tg`. Pass `-Daomai PATH` if `daomai` is not on `PATH`.

`tests/format_edges.tg` checks both byte-size functions against a reference table that Python's `decimal` module produces. Run it separately:

```
python tests\reference_sizes.py sizes.txt
daomai run --path . tests\format_edges.tg -- sizes.txt
```
