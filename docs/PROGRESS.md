# Progress

This file says where the work stands, so that a session that ends can resume
from it. Update it at the end of each step.

## Where the work stands

On 2026-12-25, `main` is at `e5f04e8`, which is the tag `v0.3.0`. On that commit,
CI passed the unit tests, the lint, and the integration tests on
`cassandra-3.11`, `cassandra-5.0`, `scylla-2025.1` and `scylla-2026.3`.

`usql`, `dbtpl` and the tests of `dbmeta` require `v0.3.0`. `dburl` has the scheme
and the driver `cassandra`. W20 and W21 are done.

## Releases

| Tag | Date of the commit | Change |
| --- | --- | --- |
| `v0.1.0` | 2026-10-08 | The rename to `cassandra` (D27) and the move to the drivers of `dbimp` (D30 to D33) |
| `v0.1.1` | 2026-10-08 | A new README, and a test as the ordinary user |
| `v0.2.0` | 2026-11-02 | An error for a refused credential has the method `AuthenticationRefused` |
| `v0.2.1` | 2026-11-02 | A missing password counts as a refused credential |
| `v0.2.2` | 2026-11-04 | `dbimp` `v0.24.3`, which scans a decimal into a type that has the method `Compose` |
| `v0.2.3` | 2026-11-08 | An error that holds a reply of the server has the method `ErrVerbose` |
| `v0.2.4` | 2026-11-08 | `ErrVerbose` has the form of `psql` |
| `v0.2.5` | 2026-11-08 | Badges and the link bar in the README |
| `v0.2.6` | 2026-11-26 | The documents name Discussions as the place to report and to propose |
| `v0.3.0` | 2026-12-09 | `dbimp.ErrAuthentication` replaces `ErrAuthentication`, which breaks a caller that used it. A decimal that has the method `Decompose` binds. gocql `v2.2.0` and `dbimp` `v0.26.1` |

## Next

1. Find out why the nightly run of the workflow stopped. The last scheduled run
   was on 2026-10-14. GitHub reports the workflow as active, and a push still
   starts a run.
2. Measure the tuple faults of W18 against gocql `v2.2.0`. The documents name
   `v2.1.2`, because that is the release that the tests measured.

## Open for Ken

Open questions 20 and 21 in [PLAN.md](PLAN.md) wait for Ken: a report to Apache
about tuples (W18), and the move to `dbimp` `v0.28.0`.
