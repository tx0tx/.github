# tx0tx

Small, well-tested building blocks for Go services and the pipelines that ship them. Each project does one job and documents its limits.

## Go libraries

**[retry](https://github.com/tx0tx/retry)** makes retries safe in Go services, so a short failure doesn't turn into a long outage. It covers backoff with jitter, shared retry budgets, a circuit breaker, a bulkhead, hedging and load shedding. The core uses only the standard library. Integrations for HTTP, gRPC, Connect, `database/sql`, slog and OpenTelemetry are included.

```sh
go get github.com/tx0tx/retry
```

**[slacker](https://github.com/tx0tx/slacker)** is a Slack library for Go. It has a Web API client, Block Kit builders, and Events API and slash-command listeners over HTTP or Socket Mode. It also generates your app manifest and requests only the OAuth scopes your features use.

```sh
go get github.com/tx0tx/slacker
```

## CI and release

**[github](https://github.com/tx0tx/github)** holds reusable GitHub Actions workflows and composite actions for Go, Node and Rust. They cover CI, linting, release-please, SBOMs, vulnerability scans and SLSA attestations. Reference a release train such as `@v2` and you get every fix without bumping hashes.

```yaml
jobs:
  go:
    uses: tx0tx/github/.github/workflows/go-ci.yaml@v2
```

## Interface

**[styles](https://github.com/tx0tx/styles)** is a React design system. It ships themeable components, design tokens, a brand book and an MCP server, so coding agents use the components correctly.

## Conventions

- Go modules require the current Go release and follow semantic versioning. Anything at v0 can still change its API.
- Releases are cut by release-please from conventional commits. retry releases also carry SLSA provenance.
- To report a vulnerability, open a private security advisory on the repository concerned.
