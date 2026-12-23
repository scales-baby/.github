# SCALES Ventures

We make two calm apps, and share the tools we built along the way.

## Apps

**[Hoard](https://hoard.scales.baby)** is calm payday budgeting for iPhone. See what is still due, what is set aside and what is yours to spend. No account, and no bank login.<br>
[Get it on the App Store](https://apps.apple.com/app/id6787685706) · [Try the 10 free web calculators](https://hoard.scales.baby)

**[Nest](https://nest.scales.baby)** keeps your weekly goals, focus sessions and promises inside Claude. It is a remote MCP server with OAuth sign-in, so there is nothing to install. Free during beta.<br>
[Connect it to Claude](https://nest.scales.baby/docs/) · [Check your own MCP server, free](https://nest.scales.baby/mcp-checker)

## Open-source tools

All six are MIT licensed. Five have zero runtime dependencies. The server starter has two.

| Tool | What it does |
| --- | --- |
| [mcp-connector-certifier](https://github.com/scales-baby/mcp-connector-certifier) | Runs 57 checks on your remote MCP server before you submit it to Claude's Connectors Directory |
| [remote-mcp-oauth-starter](https://github.com/scales-baby/remote-mcp-oauth-starter) | Template for a remote MCP server with OAuth 2.1 sign-in, ready for Claude |
| [mcp-certify-action](https://github.com/scales-baby/mcp-certify-action) | Runs the same checks in GitHub Actions, on every pull request and deploy |
| [nest-cli](https://github.com/scales-baby/nest-cli) | Your Nest morning brief, focus timer and promises in the terminal |
| [private-apple-pay-shortcuts](https://github.com/scales-baby/private-apple-pay-shortcuts) | Logs Apple Pay taps on your own iPhone, with a bank alert parser that rejects one-time codes |
| [breathing-room-calc](https://github.com/scales-baby/breathing-room-calc) | Am I okay until payday? Cash, bills and days in, Roomy, Snug or Tight out |

## Copy and run

**Check an MCP server**

```sh
npx --allow-remote=all https://github.com/scales-baby/mcp-connector-certifier/releases/download/v1.0.0/mcp-connector-certifier-1.0.0.tgz --url https://your-mcp.example.com/mcp
```

**Start a new MCP server**, or [use the template on GitHub](https://github.com/new?template_owner=scales-baby&template_name=remote-mcp-oauth-starter)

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
    url: https://your-mcp.example.com/mcp
```

**See your Nest morning brief**

```sh
npm install -g --allow-remote=all https://github.com/scales-baby/nest-cli/releases/download/v1.0.0/nest-cli-1.0.0.tgz
nest login
nest morning
```

**Log Apple Pay taps privately**: follow the [iPhone recipes](https://github.com/scales-baby/private-apple-pay-shortcuts#pick-your-path), or get the parser

```sh
git clone https://github.com/scales-baby/private-apple-pay-shortcuts.git
```

**Find your breathing room**

```sh
npx --allow-remote=all https://github.com/scales-baby/breathing-room-calc/releases/download/v1.0.0/breathing-room-calc-1.0.0.tgz --cash 2400 --bills 1450,60,48 --days 11
```

The command line tools need Node 22 or later, and the server starter needs 22.18. npm 12 needs `--allow-remote=all` to install from a GitHub release, and npm 10 and 11 accept it too.

Questions? [hello@scales.baby](mailto:hello@scales.baby)

<sub>Independent projects, not made or endorsed by Anthropic or Apple.</sub>
