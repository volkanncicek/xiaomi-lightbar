# Contributing

This is a one-person project. For a clear bug fix or a typo, open a pull request; for a change in behaviour, open an issue first. `BACKLOG.md` lists what is already decided.

## Running the checks

The project uses [uv](https://docs.astral.sh/uv/). CI runs exactly these, with the ESPHome version pinned in `uv.lock`:

```shell
uv run prek run --all-files
uv run esphome config example/compile-test.yaml
uv run esphome compile example/compile-test.yaml
```

`uv run prek install` once makes the first of them run on every commit.

On Windows, run the compile in WSL. Under Git Bash, and under any shell started from it, it fails with `MSys/Mingw is not supported`: ESPHome's ESP-IDF install refuses an MSYS environment.
