# T13 inspection and focused validation — 2026-11-29

## Pinned source evidence

| Role | Inspected source |
|---|---|
| MIT implementation | [dnz `3e6ad4c`](https://github.com/edithatogo/dnz/tree/3e6ad4c9a476488d2630058114525302c86236d1) |
| GPL-2.0 upstream fork | [pydnz `38a03a6`](https://github.com/edithatogo/pydnz/tree/38a03a6ad3b313410fa749822a59c3d83242d60e) |
| Existing pinned reference | `pydnz` gitlink `86e876a5a2a6b5f9c5be2e3240422b88ce44276d`; unchanged |
| Existing facade | [Python API](https://github.com/edithatogo/dnz/blob/3e6ad4c9a476488d2630058114525302c86236d1/crates/dnz-python/python/dnz/api.py) and T05 completion evidence |

Both repositories were public and unarchived at inspection. The modern Python
manifest targets Python 3.14; the old fork's README describes older Python
consumers. Code movement is verified by the facade and shared Rust workspace,
but complete consumer migration is not verified. The previous canonical-DNZ
recommendation remains conditional on those consumer contracts.

## Local regression evidence

Command: `python -m unittest discover -s crates/dnz-python/python/tests -v`.

- Before the fix: 3 existing tests passed, new repeated-filter test failed:
  `['Audio'] != ['Images', 'Audio']`.
- After the fix: all 4 tests passed, including AND/OR/WITHOUT values, Unicode,
  reserved characters, builder forwarding and token redaction.
- Test runtime: Linux CPython 3.12 using a fake native builder. This is a pure
  Python diagnostic, not supported-runtime or wheel acceptance. The Python 3.14
  policy and package metadata remain unchanged.
- `git diff --check` passed for the focused change before the environment became
  unavailable. The source/test patch was then restored from the inspected base
  through the GitHub connector; the final hosted tree was not rerun locally.

## Outstanding evidence and ownership

Rust/Cargo was unavailable in this assessment environment, so the workflow's
format/clippy/test and native-wheel gates were not run here. Hosted hardening at
the inspected default head had a [failed run](https://github.com/edithatogo/dnz/actions/runs/44276233096);
older green records must not be read as a current passing gate. Independent
review, exact-head CI, supported Python 3.14 packaging, error/kwargs parity and
actual consumer inventory remain open. The change touches no workflow,
submodule, release configuration or existing PR-owned crate refactor.

Source provenance is independent synthetic behaviour testing and a small change
to the existing MIT facade. No GPL source is copied. Rollback is a normal revert
plus restoration of the old consumer environment/pin if a later trial occurs.
