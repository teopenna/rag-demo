# 03 · Read your first manifest record in Python

**After Task 02.** Use the [Python setup commands](../../README.md#python-setup). Your first function will find a source record by its ID.

1. In `python/tests/test_manifest.py`, write one test with two tiny records and ask for the second ID. Specify the field you expect back. Run `uv run --locked python -m pytest tests/test_manifest.py -q` from `python/` and read the first failure.
2. In `python/desco/manifest.py`, write a typed function for this lookup. Start with a list in memory. Learn how a function parameter, a loop, a dictionary key and a return value appear in this one example.
3. Add a thin reader that takes a `pathlib.Path`, loads your YAML, validates the fields your lookup needs and passes the records to it. Add the YAML reader with `uv add` and its typing stubs if needed. Decide how unknown IDs, missing fields and duplicate IDs should be reported. Exercise each failure with a small fixture.
4. Run the reader against your Task 01 manifest and run the repository gate. Open the missing-lines report and find your module.

**Hint.** Use pytest's `tmp_path` fixture for a tiny file. Test the lookup and the file reader separately so you can tell an ID mistake from a file-format mistake.

**Check your work.** The two starter IDs return their respective editions. An invalid fixture gives a meaningful error. From the root, `./python/scripts/check` now passes and measures executable lines in the reader. Bring the smallest test and explain how it exercises your function.
