# Buzzlytics in the official MCP Registry

This repository holds the `server.json` that lists the hosted Buzzlytics MCP server (`https://api.buzzlytics.io/mcp`) in the official MCP Registry. Buzzlytics tracks public TikTok, Instagram Reels, YouTube Shorts, X and Facebook creator performance.

`server.json` publishes the hosted connector to the official MCP Registry (registry.modelcontextprotocol.io) as `io.buzzlytics/buzzlytics`. It validates against the 2025-12-11 schema (checked with `jsonschema` on 2026-09-30). Schema limits that matter: `description` max 100 characters (ours is 85), `name` must match `^[a-zA-Z0-9.-]+/[a-zA-Z0-9._-]+$`.

Downstream directories (Glama, PulseMCP and others) ingest from this registry, so publish here first.

Sources:
- Remote server format: https://modelcontextprotocol.io/registry/remote-servers
- Authentication and namespaces: https://modelcontextprotocol.io/registry/authentication
- Schema: https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json

The registry is in preview. Data resets are possible, so re-check the listing after publishing.

## Why domain verification

The `io.buzzlytics/*` namespace is the reverse-DNS form of `buzzlytics.io`. The registry only accepts it after you prove control of `buzzlytics.io`, by DNS TXT record or by an HTTP file. (The alternative, `io.github.<org>/buzzlytics`, needs only a GitHub login but looks less official.)

## Option A: DNS TXT (recommended, no deploy needed)

```bash
# 1. Install the publisher CLI (macOS)
brew install mcp-publisher        # or download from github.com/modelcontextprotocol/registry releases

# 2. Generate a key pair. Keep key.pem out of git (store it in 1Password or SSM).
openssl genpkey -algorithm Ed25519 -out key.pem
PUBLIC_KEY="$(openssl pkey -in key.pem -pubout -outform DER | tail -c 32 | base64)"
echo "buzzlytics.io. IN TXT \"v=MCPv1; k=ed25519; p=${PUBLIC_KEY}\""

# 3. Add that TXT record on buzzlytics.io at the DNS provider. Wait for it to propagate:
dig +short TXT buzzlytics.io

# 4. Log in and publish from the root of this repository
PRIVATE_KEY="$(openssl pkey -in key.pem -noout -text | grep -A3 "priv:" | tail -n +2 | tr -d ' :\n')"
mcp-publisher login dns --domain buzzlytics.io --private-key "${PRIVATE_KEY}"
mcp-publisher publish
```

## Option B: HTTP file

Host the single line `v=MCPv1; k=ed25519; p=<PUBLIC_KEY>` as plain text at `https://buzzlytics.io/.well-known/mcp-registry-auth`. On the Buzzlytics web app that means serving the file from the site's `public/.well-known/` folder and checking that rewrites do not swallow `/.well-known/*`. Then:

```bash
mcp-publisher login http --domain buzzlytics.io --private-key "${PRIVATE_KEY}"
mcp-publisher publish
```

## After publishing

```bash
curl -s "https://registry.modelcontextprotocol.io/v0/servers?search=io.buzzlytics" | jq .
```

Bump `version` in `server.json` whenever the tool surface changes, then `mcp-publisher publish` again. Keep it in step with the version the server reports in its MCP `initialize` response (currently `2.0.0`).

## Not included

- `packages` (the legacy stdio npm package `@buzzlytics/mcp-server`). It is not published on npm (checked 2026-09-30, `npm view` returns 404). If it is ever published, add a `packages` entry and set `"mcpName": "io.buzzlytics/buzzlytics"` in that package's `package.json`, which the registry uses to verify npm ownership.
- `headers`. Clients discover OAuth from the server's 401 response. API-key users add `Authorization: Bearer <key>` in their client config instead.

## Support

adrian@buzzlytics.io. Privacy policy: https://buzzlytics.io/privacy-policy

## License

MIT, see [LICENSE](LICENSE).
