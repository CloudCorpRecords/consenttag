# consenttag

Install, scan and verify a keyless GDPR cookie-consent banner on any public site. consenttag is a local forwarding client for the hosted MCP service at kindnod.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`get_snippet`** — Returns the keyless install snippet (works for any public domain with no setup) and the npm usage for React/Next.js.
- **`scan_site`** — Fetches the homepage and a few internal pages, detects the platform, the current consent banner (Cookiebot, CookieYes, OneTrust…), tracking tools, and drafts a cookie declaration. Required: `url`.
- **`compare_cookiebot_cost`** — Scans the site, detects its consent tool (Cookiebot, iubenda, CookieYes, Termly, Cookie Script, Complianz, or others), maps the page count to that vendor's list tier, and returns the annual cost next to Shortbread's flat price. Required: `url`.
- **`check_install`** — Fetches the live homepage and reports whether the Shortbread tag is present, whether a Cookiebot tag is still there, and whether the site is claimed. Required: `domain`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/consenttag mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "consenttag": {
      "command": "npx",
      "args": ["-y", "@reneturcios/consenttag", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/consenttag
docker run --rm ghcr.io/cloudcorprecords/consenttag get_snippet '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
consenttag get_snippet '{}'
consenttag scan_site '{"url":"example.com"}'
consenttag --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `CONSENTTAG_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://kindnod.com/api/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so consenttag sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `consenttag error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 4 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
