# Atom.com — Premium Domains MCP Server

An [MCP](https://modelcontextprotocol.io) server that lets AI agents search,
appraise, trademark-screen, and buy premium brandable domain names from
[Atom.com](https://www.atom.com) — a curated premium domain marketplace and
accredited domain registrar.

**Remote endpoint:** `https://mcp.atom.com/mcp` (Streamable HTTP)

Domain search works anonymously — no account or API key needed to try it.
Account-linked tools use OAuth: your agent opens an Atom.com login page, you
approve, done. No client IDs or secrets to configure.

## What it's for

- **Naming a startup, product, or company** — get real, buyable names (with
  actual buy-now prices), not just ideas.
- **Checking a specific domain** — available, taken, or premium-listed, with
  curated alternatives when it's taken.
- **Valuing a domain** — appraisal with reasoning and comparable sales.
- **Screening trademarks** — a preliminary conflict screen against public
  USPTO records before you fall in love with a name.
- **Buying** — hand off a pre-filled Atom.com checkout link to complete the
  purchase on Atom.com.

## Tools

| Tool | Auth | Description |
|------|------|-------------|
| `search_brandable_domains` | none | Search Atom.com's curated marketplace of premium, brandable domains by concept, industry, or style. Every result is a real listing with a buy-now price. |
| `check_domain_availability` | Atom.com login | Check whether a specific domain is available, taken, or a premium listing; suggests curated alternatives when taken. |
| `generate_domain_names` | Atom.com login | Invent new brandable name candidates for a concept, grounded against live availability and Atom.com inventory — every result is actually obtainable. |
| `appraise_domain` | Atom.com login | Estimate the market value of a domain with reasoning and comparable sales. Always an estimate, not an offer. |
| `get_domain_details` | Atom.com login | Full detail record for a single Atom.com listing — the deep-dive after picking a name. |
| `screen_trademark_conflicts` | Atom.com login | Preliminary trademark-conflict screen against public USPTO records. Not legal advice. |
| `get_checkout_link` | Atom.com login | Pre-filled, authenticated Atom.com checkout URL so the user can complete payment on Atom.com. Charges nothing by itself. |

All tools are read-only (`readOnlyHint: true`) — nothing on this surface
spends money or mutates account state. Purchases always complete on
Atom.com's own checkout.

## Connect

### Claude (claude.ai / Claude Desktop)

Add a custom connector with the URL `https://mcp.atom.com/mcp`.

### Claude Code

```bash
claude mcp add --transport http atom https://mcp.atom.com/mcp
```

### Cursor / VS Code / other MCP clients

```json
{
  "mcpServers": {
    "atom": {
      "type": "http",
      "url": "https://mcp.atom.com/mcp"
    }
  }
}
```

When a tool needs authentication the client will open Atom.com's OAuth consent
page — log in with (or create) your Atom.com account and approve. Dynamic client
registration is supported, so no manual app setup is required.

## Protocol details

- **Transport:** Streamable HTTP (MCP spec 2025-03-26), JSON responses. SSE is
  not supported.
- **Auth:** OAuth 2.1 with PKCE; Atom.com is the authorization server.
  Protected-resource metadata at
  `https://mcp.atom.com/.well-known/oauth-protected-resource` (RFC 9728).
- **Rate limits:** anonymous search is IP-rate-limited; authenticated tools are
  per-token. Limit responses are `429` with `Retry-After`.

## Try it without a client

```bash
curl -s -X POST https://mcp.atom.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_brandable_domains","arguments":{"concept":"AI fitness coach"}}}'
```

## About this repository

This repository is the public home of the Atom.com MCP server for registry
listings. The server itself is a hosted remote service operated by Atom.com — it
runs at `mcp.atom.com` and its source lives in Atom.com's main (private)
application repository.

## Links

- Server info: <https://www.atom.com/atom-mcp-server>
- Atom.com marketplace: <https://www.atom.com>
- MCP Registry entry: [`com.atom/premium-domains`](https://registry.modelcontextprotocol.io/v0/servers?search=com.atom)
- Support: <https://helpdesk.atom.com>

## License

Documentation in this repository is MIT licensed. The hosted Atom.com service is
subject to [Atom.com's Terms of Service](https://www.atom.com/terms-of-service).
