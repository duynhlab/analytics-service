# AGENTS.md

`analytics-service` owns the read-only staff commerce overview. It reads
reviewed ClickHouse serving views as a restricted identity and exposes one
protected endpoint. It owns no transactional data, migrations, gRPC service or
UI. This file holds what is true of this repository; the shared Go rules live
in the [duynhlab plugin](https://github.com/duynhlab/skills) (`go-*` skills).

## Contract

- **Canonical contract:** [`homelab/docs/api/analytics.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/analytics.md);
  shared rules in [`api.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/api.md).
- **Telemetry contract:** [`homelab/docs/observability/analytics/`](https://github.com/duynhlab/homelab/blob/main/docs/observability/analytics/README.md)
  owns signal names and alert semantics.
- This repository implements the contract and does not define it. When the two
  disagree, classify the mismatch with
  [Resolving a mismatch](https://github.com/duynhlab/homelab/blob/main/docs/api/README.md#resolving-a-mismatch)
  before changing either side. An implementation that violates the intended
  contract blocks the release tag.
- The contract and this code change together, in one change set or a PR pair;
  designed but undeployed behaviour is marked `Planned` in the contract.
- No route, RPC, payload or error inventory belongs here. Manifests, gateway
  routing, NetworkPolicy, ClickHouse schema, CDC and platform observability
  live in [homelab](https://github.com/duynhlab/homelab).

## Build, test, lint

Use Go 1.27.2. CI runs these commands.

```bash
go build ./...
go vet ./...
go test -race ./...
bash scripts/test-integration.sh     # needs Docker: disposable ClickHouse 26.9
go -C tools build -o ../.bin/golangci-lint github.com/golangci/golangci-lint/v2/cmd/golangci-lint
./.bin/golangci-lint run ./...
```

`tools/go.mod` pins golangci-lint; CI builds the same binary, so local and CI
findings cannot drift.

Sonar new-code coverage must be ≥80%. The shared Sonar workflow excludes
`**/cmd/**`, `**/internal/core/database.go`, `**/db/migrations/**` and mocks;
repository code counts through the merged integration coverage, so a new
repository method needs an integration test.

Run the local-stack e2e audit in homelab when the change affects the request
path or the telemetry it emits.

## Architecture

Three layers, dependencies one way: transport (`internal/web/v1/`, HTTP with
gin) → logic (`internal/logic/v1/`, freshness certification, exact money
arithmetic with `math/big` and response assembly) → core
(`internal/core/domain/` for types, sentinel errors and bounded failure
reasons, `internal/core/repository/` for the ClickHouse adapter and its SQL).

Staff JWT verification and the `backoffice_admin` role gate come from
`pkg/authmw`; the handler only parses filters and maps domain errors to the
shared envelope. `internal/telemetry/` runs the idle freshness sampler and
the observable gauges; it never queries during metric collection.

One binary, one mode: serve. There is no migrate, worker or seed: the service
owns no data.

## Invariants

- **Read only, serving views only.** The ClickHouse identity is
  `analytics_reader` (`config` refuses any other user) and the SQL names only
  `analytics.*_live` views. Raw tables, other databases and any write are
  grant failures by design; a test asserts the negatives.
- **Freshness is certified per request from the three target-observed
  heartbeats.** Age ≤120 s is healthy, >120 s to ≤300 s is `stale=true`, and
  >300 s, missing, duplicate, zero or future is `503 ANALYTICS_UNAVAILABLE`.
  The heartbeats read before the data queries are the ones that certify the
  response; a later heartbeat never certifies earlier data.
- **Money is a canonical decimal integer JSON string**, never a JSON number.
  Counts above JavaScript's safe integer bound make the response unavailable
  rather than lossy.
- **Failures are sanitized.** Public errors are the shared envelope with a
  stable `code`; the bounded `analytics.unavailable.reason` goes on the span.
  No SQL, parameters, driver error text or customer identifiers reach logs,
  spans or metrics.
- **Query budgets are server-side and client-side.** Every query carries
  `max_execution_time 5`, `max_memory_usage 512MiB`, `max_threads 2`,
  `max_result_rows 1000` and a 5 s context; the overview has a 10 s budget.
  Exceeded limits fail the whole response, never a partial aggregate.
- **Shutdown ordering is load-bearing:** HTTP drain → sampler join → pool
  close → `process.stopped` → telemetry flush, each step with its own bounded
  context, so an exhausted drain cannot starve the final export.
- **`CLICKHOUSE_TLS=false` is an explicit deployment decision**, logged at
  start. A CA file without TLS is a configuration error.

## Repository map

- `cmd/main.go`, `cmd/lifecycle.go` — wiring, cleanup stack, graceful shutdown
- `config/config.go` — env config and validation
- `internal/web/v1/` — router, handler, filter parsing
- `internal/logic/v1/` — freshness, assembly, exact arithmetic
- `internal/core/domain/` — types, errors, bounded reasons
- `internal/core/repository/` — ClickHouse adapter, SQL, integration test
- `internal/telemetry/` — freshness sampler and gauges
- `scripts/test-integration.sh` — the disposable ClickHouse gate CI runs

## Gotchas

- The `analytics.*` metric and attribute names are registered in
  `pkg/semconv`; a new name needs the registry change first or the C22 gate
  rejects it.
- `OIDC_STAFF_ISSUER` is an identity claim (public https host);
  `OIDC_STAFF_JWKS_URL` is a network path and may be plain http only for
  `*.svc.cluster.local`, loopback or a bare Compose service name.

## Contribution workflow

- **Integrate on `dev`.** Branch from `dev`, open the PR into `dev`, and
  squash-merge it once CI is green. `main` only takes release promotions
  ([branching and release](https://github.com/duynhlab/homelab/blob/main/docs/platform/ci-cd/branching-and-release.md)).
  Never push to `dev` or `main` directly.
- **One logical change per PR.** Branch names are `<type>/<short-desc>`
  with a prefix CI accepts: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`,
  `perf/`, `test/`, `ci/`, `build/`.
- **Commits follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)**
  with the `@commitlint/config-conventional` types: `build`, `chore`, `ci`,
  `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`.
  The header is `type(scope): description`: an optional scope, a lower-case
  imperative description, no trailing period, at most 72 characters. Mark a
  breaking change with `!` after the type or scope. The body explains what
  and why, wrapped at 72 characters.
- **Author every commit** as
  `duynhne <108656040+duynhne@users.noreply.github.com>` (pass `--author`;
  agent machines default to the bot) and end the message with exactly one
  trailer, `Co-Authored-By: duynhbot <bot@duynh.me>`. No other attribution
  trailer, issue reference or `@`-mention goes in a commit; put issue links
  in the PR description.
- Agents with the [duynhlab plugin](https://github.com/duynhlab/skills)
  follow its `git-pr` skill and Ship runbook for the rest.
