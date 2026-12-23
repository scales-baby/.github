# SCALES Ventures

We make calm apps and a story about small dragons, and we share the tools we built along the way.

## Live now

### [Nest](https://nest.scales.baby)

Your weekly goals, focus sessions and promises, inside Claude. Nest is a remote MCP server with OAuth sign-in, so there is nothing to install. Free during beta.

Nest is live in Claude's official [Connectors Directory](https://claude.com/docs/connectors/directory), in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.scales-baby%2Fnest/versions/latest) as `io.github.scales-baby/nest`, and on [Glama](https://glama.ai/mcp/connectors/io.github.scales-baby/nest).

- [**Remote MCP OAuth leaderboard**](https://nest.scales.baby/mcp-leaderboard/): we asked 30 public MCP servers how to sign in. Of the 26 that ask for a login, 15 passed all five checks. Nest is on the list too.
- [**MCP checker**](https://nest.scales.baby/mcp-checker/): paste your server's address, get a score and a list of fixes. Free, no sign-up.
- [Connect Nest to Claude](https://nest.scales.baby/docs/)

### [Hoard](https://hoard.scales.baby)

Calm payday budgeting for iPhone. See what is still due, what is set aside and what is yours to spend. No account, and no bank login.

- [**13 free calculators**](https://hoard.scales.baby/#guides) that run in your browser. Nothing you type is saved or sent. Start with [Can I afford this?](https://hoard.scales.baby/can-i-afford-this)
- [Get Hoard on the App Store](https://apps.apple.com/app/id6787685706)

### [SCALES](https://scales.baby)

Home of the Keepers, four small guardians who teach you to spot a scam.

- [**The Keeper Chronicles**](https://scales.baby/read): an interactive novel, six chapters so far.
- [Scam Lab](https://scales.baby/#lab): meet four common tricks and learn the tell for each.

## Open source

Seven repos, all MIT licensed. Only the server starter has runtime dependencies, and it has two.

| Repo | Release | What it does |
| --- | --- | --- |
| [mcp-oauth-benchmark](https://github.com/scales-baby/mcp-oauth-benchmark) | [v1.1.0](https://github.com/scales-baby/mcp-oauth-benchmark/releases/tag/v1.1.0) | The 2026 dataset and report behind the leaderboard: OAuth discovery on 30 remote MCP servers, plus an automated readiness check for Claude's Connectors Directory. 21 of 30 came back ready, which [is not an approval prediction](https://github.com/scales-baby/mcp-oauth-benchmark#what-this-result-does-not-mean). [Submit a server](https://github.com/scales-baby/mcp-oauth-benchmark/issues/new?template=submit-server.yml) or [request a re-test](https://github.com/scales-baby/mcp-oauth-benchmark/issues/new?template=retest-server.yml) |
| [mcp-connector-certifier](https://github.com/scales-baby/mcp-connector-certifier) | [v1.2.0](https://github.com/scales-baby/mcp-connector-certifier/releases/tag/v1.2.0) | Runs 57 checks on your remote MCP server, scores it like the leaderboard and writes a README badge. `--directory-check` looks for problems before you submit to Claude's Connectors Directory |
| [remote-mcp-oauth-starter](https://github.com/scales-baby/remote-mcp-oauth-starter) | [v1.2.1](https://github.com/scales-baby/remote-mcp-oauth-starter/releases/tag/v1.2.1) | GitHub template for a remote MCP server with OAuth 2.1 sign-in. Accepts the exact sign-in addresses of Claude, Cursor, ChatGPT and Raycast, and tools marked `readOnlyHint` cannot write. Passes 57 of 57 checks. Its CI sets `directory-check: true`, which adds directory readiness to the job summary |
| [nest-cli](https://github.com/scales-baby/nest-cli) | [v1.2.0](https://github.com/scales-baby/nest-cli/releases/tag/v1.2.0) | Nest in your terminal. `nest init` connects an AI app, `nest doctor` checks your setup, and `nest handoff` writes the prompts that move a task to another AI app |
| [mcp-certify-action](https://github.com/scales-baby/mcp-certify-action) | [v1.2.0](https://github.com/scales-baby/mcp-certify-action/releases/tag/v1.2.0) (`@v1`) | GitHub Action that checks your MCP server on every pull request and deploy. `directory-check` adds directory readiness. Results go in the job summary, and in one updating pull request comment if you turn it on |
| [breathing-room-calc](https://github.com/scales-baby/breathing-room-calc) | [v1.2.0](https://github.com/scales-baby/breathing-room-calc/releases/tag/v1.2.0) | Am I okay until payday? TypeScript library and CLI with `--can-i-afford`, `--json` and weekly, fortnightly or monthly paydays with `--cadence` |
| [private-apple-pay-shortcuts](https://github.com/scales-baby/private-apple-pay-shortcuts) | [v1.2.0](https://github.com/scales-baby/private-apple-pay-shortcuts/releases/tag/v1.2.0) | Logs Apple Pay taps to a file you own, using only Apple's Shortcuts app. Has a [5-minute setup guide](https://github.com/scales-baby/private-apple-pay-shortcuts/blob/v1.2.0/guides/singapore-and-global-banks.md) for Singapore, the US, the UK and Australia, and a [PayNow guide](https://github.com/scales-baby/private-apple-pay-shortcuts/blob/v1.2.0/docs/singapore-paynow-setup.md) that logs payments from your bank's alert emails |

## Copy and run

**Check your MCP server before you submit it.** `--directory-check` looks for problems with Claude's Connectors Directory, and `--summary` adds the leaderboard score. Both stay signed out and only read public metadata.

```sh
npx --allow-remote=all https://github.com/scales-baby/mcp-connector-certifier/releases/download/v1.2.0/mcp-connector-certifier-1.2.0.tgz --url YOUR_MCP_URL --directory-check --summary
```

Leave out both flags to run all 57 checks. That run can register test clients and call read-only tools, so use it only on a server you are allowed to test.

**Start a new MCP server**

```sh
npx degit scales-baby/remote-mcp-oauth-starter my-mcp-server
cd my-mcp-server
npm install
npm run dev
```

**Check it on every pull request**

```yaml
- uses: scales-baby/mcp-certify-action@v1
  with:
    url: YOUR_MCP_URL
    directory-check: true
```

The job summary lists each result with a link to the rule behind it. To get the same report as a pull request comment, [turn on `comment-on-pr`](https://github.com/scales-baby/mcp-certify-action#comment-on-the-pull-request).

**Add Nest to Cursor, then check the setup**

```sh
npm install -g --allow-remote=all https://github.com/scales-baby/nest-cli/releases/download/v1.2.0/nest-cli-1.2.0.tgz
nest init --client cursor
nest doctor
```

**See what a purchase does to your days until payday**

```sh
npx --allow-remote=all https://github.com/scales-baby/breathing-room-calc/releases/download/v1.2.0/breathing-room-calc-1.2.0.tgz --cash 2400 --bills 1450,60,48 --days 11 --can-i-afford 700
```

**Log Apple Pay taps privately**: pick your country in the [5-minute setup guide](https://github.com/scales-baby/private-apple-pay-shortcuts/blob/v1.2.0/guides/singapore-and-global-banks.md), or go straight to the [iPhone recipes](https://github.com/scales-baby/private-apple-pay-shortcuts#pick-your-path).

The command line tools need Node 22 or later, and the server starter needs 22.18. npm 12 needs `--allow-remote=all` to install from a GitHub release, and npm 10 and 11 accept it too.

Questions? [hello@scales.baby](mailto:hello@scales.baby)

<sub>Independent projects, not made or endorsed by Anthropic or Apple.</sub>
