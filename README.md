# @pipeworx/de-company-register

German company register lookups: find a company by name or register number, and read its register extract (legal form, seat, register court and number, share capital, representation rule) live from the Laender justice ministries' joint register portal.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5960+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `de_company_search(name?, match?, register_type?, register_number?, limit?)` - up to 25 matching entries with register court, register type and number, legal name, seat and status. One lookup per call.
- `de_company_get(name?, register_type?, register_number?, court?)` - one company's register extract: legal form, seat and address, register court and number, capital, business purpose and the representation rule as text, with the retrieval time and last register entry. No person is returned.

## Auth

Keyless.

## Usage limit

The portal's usage rules allow at most 60 searches or entity retrievals per hour. The pack counts one unit per search and one per retrieval (so `de_company_get` costs two) across all callers together, and refuses the 61st unit in any rolling hour with `retry_after_seconds`; a refusal sends nothing to the portal and is not an error. No result is stored. There is no paging, batch tool or list walking: the rules forbid systematic retrieval to build a parallel register.

## Data sources

- The German justice ministries of the Laender (operated by the Land North Rhine-Westphalia), Gemeinsames Registerportal der Laender: the commercial, cooperative, partnership and association register entries, and the structured register content published with them.

Terms read on 2026-12-20 (portal Nutzungsordnung): single retrievals for information are permitted; systematic retrieval to build or update a parallel register is not; more than 60 searches or entity retrievals per hour is not permitted; the portal blocks addresses and sessions it suspects of breaching this; a registered address can be applied for where a higher rate is justified. The portal's legal notice also forbids publishing or re-using its data under the register's statutory designation (section 8(2) HGB), so this pack and its output call themselves a company register extract.

What a caller should know:

- The session walk (a session cookie, the search form with its state token, the search, the hit list, then the structured content of one hit) is what a browser does; no login, CAPTCHA or acceptance step is involved today. If one appears the call stops with an error and the pack never tries to pass it.
- Structured content is not always served: the portal's own status notice said on 2026-12-20 that it was unavailable for Bavaria and Lower Saxony. For such an entry `de_company_get` answers with an error that says so, never a guessed value.
- No person is returned: the register's officers (board, managing directors, procurists) are not read out, and any listed person's name is removed from the representation-rule text (a rule that still addresses a person by title is dropped). This is deliberate: names of people are personal data.
- Share capital is returned for companies that have one in the register (AG, SE, GmbH); partnerships have none.
- `as_of` is the time of retrieval; `last_register_entry` is the date of the latest register entry.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "de-company-register": {
      "url": "https://gateway.pipeworx.io/de-company-register/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/de-company-register/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/de-company-register/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/de-company-register/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5960+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/de_company_search \
  -H 'Content-Type: application/json' \
  -d '{"name":"SAP SE","match":"exact_name"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/de_company_search`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-de-company-register` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/de-company-register/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "de-company-register": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-de-company-register"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about De Company Register data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
