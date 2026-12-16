# Using qefum-hsl-convert

This usage guide shows how to run qefum-hsl-convert on color values, from a one-off hsl convert check to a step in a CI job.

```sh
python -m qefum-hsl-convert sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
