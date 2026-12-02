# tx0tx

**Code for the parts everyone gets wrong by hand.**

---

### [retry](https://github.com/tx0tx/retry): retries that don't cause the outage

A plain retry loop turns a 30-second blip into a 30-minute outage: every client hits the recovering service at once, and then hits it again. retry spends from a shared budget, trips a breaker, sheds load and hedges slow calls, so your fleet backs off together instead of piling on.

```go
user, err := retry.Do(ctx, policy, func(ctx context.Context) (User, error) {
	return client.GetUser(ctx, id)
})
```

The core uses only the standard library, and HTTP, gRPC, Connect, SQL and OpenTelemetry are covered. It's fuzzed nightly and released with SLSA level 3 provenance.

### [slacker](https://github.com/tx0tx/slacker): stop guessing Slack scopes

Describe what your app does. slacker writes the manifest with exactly the OAuth scopes Slack's own spec requires for those features, and nothing more.

```go
a := app.New("Deploy Bot",
	app.OnEvent("app_mention", onMention),
	app.WithSlashCommand(app.SlashCommand{Command: "/deploy"}, onDeploy),
	app.UsesMethods("chat.postMessage"),
)
// → app_mentions:read, chat:write, commands
```

It also includes the Web API client, Block Kit builders, and HTTP and Socket Mode listeners you'd need to run the app.

### [github](https://github.com/tx0tx/github): CI in five lines

```yaml
jobs:
  go:
    uses: tx0tx/github/.github/workflows/go-ci.yaml@v2
```

These are reusable workflows for Go, Node and Rust that cover tests, lint, releases, SBOMs, vulnerability scans and attestations. You stay on `@v2`, get every fix, and never bump a hash again.

### [template-go](https://github.com/tx0tx/template-go): a Go repo that passes CI on day one

Choose **Use this template**, run `make init`, and you start with strict golangci-lint, race tests behind a 90% coverage gate, govulncheck, release-please and the shared workflows above. The project layout and the rules agents follow are written down in `AGENTS.md`.

```sh
make init NAME=my-service && make ci
```

### [styles](https://github.com/tx0tx/styles): a design system your agent actually reads

It ships React components and tokens with an MCP server, so Claude, Cursor and friends look up the real props instead of making them up.

---

<sub>Everything is v0 until it isn't. Found a security bug? Open a private advisory on the repo.</sub>
