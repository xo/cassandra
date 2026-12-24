# Plan

`cassandra` is a `database/sql` driver for Apache Cassandra and ScyllaDB. It
wraps the Apache Cassandra Go driver, which these documents call gocql (D6),
and it registers as `cassandra` (D27). The module is `github.com/xo/cassandra`.
`usql` and `dbmeta` use it, and `dburl` writes its DSN (D24).

## Architecture

The package is flat, with one root package named `cassandra` (D3). One
`Connector` owns one gocql session, and every connection of a `sql.DB` shares
it (D17). Only `session.go` calls gocql to run a statement, so the unit tests
replace gocql with a fake. [DESIGN.md](DESIGN.md) is the design that the code
follows, and every file is named in the layout table in [AGENTS.md](../AGENTS.md).

## What exists

The driver is written to [DESIGN.md](DESIGN.md) (D17, W16). It has the
`cassandra` registration, a DSN that is a URL (D31), query options (D23),
canonical column values (D25, D32) and the errors of D9 and D33. The first tag
is `v0.1.0`, of 2026-10-08, and the latest tag is `v0.3.0`, of 2026-12-09.
Every decision is a file in [decisions/](decisions/README.md), and the index is
there (D29). Every work item is in [BACKLOG.md](BACKLOG.md). Where the work
stands is in [PROGRESS.md](PROGRESS.md).

## Testing plan

A unit test needs no server (D11). It uses the fake in `fake_test.go`. A test
that needs a server reads `CASSANDRA_DSN` and skips when it is empty. CI starts
every Cassandra and ScyllaDB release that `dbmeta` tests, with `dbrun` from a
pinned `dbmeta` commit (D20, D21), and runs the integration tests against each.
`golangci-lint` runs at a pinned version (D13). `docs_test.go` and
`prose_test.go` check the documents, and `skills_test.go` checks the agent
skills (D15, D16).

## Open questions

Do not decide an open question yourself. Ask Ken. When one is answered, it
becomes a numbered decision in [decisions/](decisions/README.md) and leaves
this list.

Ken answered the first seven on 2026-09-27, as D17 to D23
record, and the questions of the move to `dbimp` on 2026-10-08, as D34 and D35
record. Questions 18 and 19 were work in other repositories, and that work is
done:

- Question 18: `dbmeta` has an ordinary Cassandra role, and the workflow runs
  a test as that role.
- Question 19: `dburl` has the scheme and the driver `cassandra`, and it names
  `github.com/xo/cassandra`.

The next question takes the next number, so that a number in an older entry
still means the same question.

20. Does Ken want a report to Apache about the tuple faults? Both are still in
    gocql `v2.2.0` (W18).
21. Does this module move to `dbimp` `v0.28.0` now, or when it needs a change
    from it? `usql` requires `v0.28.0`, and this module requires `v0.26.1`.
