# staysearch

Hotel search, live rates, demand calendar and best-value weekend reads, rebuilt. staysearch is a local forwarding client for the hosted MCP service at fostay.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_stays`** — Search hotels in Dubai, Abu Dhabi or Goa. Required: `city`.
- **`get_live_rates`** — Live bookable room offers for one hotel and stay dates: total all-in price (INR for Goa, AED for Dubai and Abu Dhabi, or the currency you pass), board (breakfast etc.), refundability and exact free-cancellation deadlines. Required: `hotel_id`, `checkin`, `checkout`.
- **`demand_calendar`** — Fostay's editorial demand calendar (UAE only — Dubai and Abu Dhabi; Goa has no event calendar yet): the upcoming date windows where Dubai and Abu Dhabi hotels predictably spike or sell out (GITEX, F1, NYE, Eid, school breaks...), each with a suggested book-by deadline.
- **`when_to_go`** — Prices upcoming weekends (Fri–Sun, 2 nights) to find the cheapest times to stay.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/staysearch mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "staysearch": {
      "command": "npx",
      "args": ["-y", "@reneturcios/staysearch", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/staysearch
docker run --rm ghcr.io/cloudcorprecords/staysearch search_stays '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
staysearch search_stays '{"city":"Dubai"}'
staysearch get_live_rates '{"hotel_id":"test hotel id","checkin":"test checkin","checkout":"test checkout"}'
staysearch --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `STAYSEARCH_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://fostay.com/api/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so staysearch sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `staysearch error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 4 tools.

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
