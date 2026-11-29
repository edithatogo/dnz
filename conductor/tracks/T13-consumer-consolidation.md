# T13 — Consumer consolidation and GUI-to-CLI acceptance

Status: in_progress

Definitions and status remain in `../manifest.yaml` and `../state.yaml`.
Evidence: [2026-11-29 record](../evidence/2026-11-29-t13-consumer-consolidation.md).

## Decision

Prefer `edithatogo/dnz` as the maintained implementation, with a clean-room
compatibility facade for consumers that can meet its supported runtime and
behaviour contract. Retain the GPL upstream fork as a separately licensed
reference. The completed T05 facade is implementation evidence, not proof that
all consumers can uninstall `pydnz` or that the two distributions can coexist.

| Option | Assessment |
|---|---|
| Full merge | Reject as the first step: mixes GPL reference history with MIT implementation and does not resolve Python/runtime/package compatibility. |
| Shared dependency | Use the existing Rust core and thin adapters; avoid introducing another cross-language package. |
| Keep separate | Required while legacy runtime and error/output contracts have unverified consumers. |
| Retire only duplicate maintenance | Preferred eventual saving, conditional on consumer acceptance, provenance, release ownership and an approved rollback. |

## Bounded first increment

`Request.url` previously overwrote repeated AND/OR/WITHOUT values while the
native builder received the complete lists. Preserve the full sequences using
the existing `urlencode(..., doseq=True)` path. The regression fixture uses
independently written synthetic Unicode and special-character values; it does
not copy GPL implementation or fixtures.

## Remaining acceptance

- [ ] Inventory actual consumers and their installed versions, Python runtime,
  kwargs, exception/error behaviour and result fields; planning references alone
  do not prove installed use.
- [ ] Test the supported Python 3.14 native wheel in isolated consumer
  environments. Both projects use the `dnz` distribution/import identity, so
  avoid installing both in one environment or silently replacing either.
- [ ] Document accepted differences: HTTPS, redacted requests, optional public
  authentication and rejection of unsafe `wild`/auth injection. Do not present
  these security decisions as identical legacy behaviour.
- [ ] Preserve GPL upstream/source attribution separately. Record source heads,
  submodule pin, artifact contents and licences before any redistribution.
- [ ] For any owned GUI, map every configuration, read, edit, approval, export,
  cancellation and recovery operation to a real CLI invocation with matching
  results/errors. API/MCP availability alone is insufficient. No first-party GUI
  was found in the inspected sources; future GUI work must satisfy this gate.
- [ ] Obtain independent review, native/Rust/packaging checks and current hosted
  evidence on the proposed head; assign release and deprecation ownership.
- [ ] Trial a reversible consumer migration using separate old/new environments
  and recorded lockfiles/configuration. Reverting this increment restores the
  previous facade; consumer rollback restores the previous environment and pin.

No release, consumer repin, upstream fork mutation, repository retirement or
visibility change follows automatically from these tests. T11 external registry
acceptance retains its existing owner and blocked status.
