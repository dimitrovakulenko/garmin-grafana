# Connect Pulseboard to an AI assistant via MCP

Pulseboard uses the official [Grafana MCP server](https://github.com/grafana/mcp-grafana). One connection can query Garmin and Oura through the `pulseboard_postgres` data source.

## 1. Create a Grafana service account

Start [Pulseboard](pulseboard.md#start-locally) and sign in to [Grafana](https://localhost:8443) as an administrator. Go to **Administration → Users and access → Service accounts**, create a **Viewer** service account and generate a token with an expiration. [Grafana service-account guide](https://grafana.com/docs/grafana/latest/administration/service-accounts/)

From the Pulseboard repository root, create a private token file. Paste the token on a single line using a local editor.

```sh
mkdir -p pulseboard/secrets
chmod 700 pulseboard/secrets
(umask 077; touch pulseboard/secrets/grafana-token)
chmod 600 pulseboard/secrets/grafana-token
```

## 2. Configure a local desktop or CLI client

Download the `mcp-grafana` binary for your OS and architecture. The examples below use [v2.7.0](https://github.com/grafana/mcp-grafana/releases/tag/v2.7.0).

Add the following entry to your client's MCP settings. Replace all three paths with absolute paths on your machine. Use the Caddy CA certificate exported during [Pulseboard setup](pulseboard.md#start-locally).

```json
{
  "mcpServers": {
    "pulseboard": {
      "command": "/absolute/path/to/mcp-grafana",
      "args": [
        "--transport", "stdio",
        "--tls-ca-file", "/absolute/path/to/pulseboard/pulseboard/secrets/caddy-root.crt",
        "--disable-write", "--enable-write-tools", "query_sql",
        "--enabled-tools", "sql,datasource"
      ],
      "env": {
        "GRAFANA_URL": "https://localhost:8443",
        "GRAFANA_SERVICE_ACCOUNT_TOKEN_FILE": "/absolute/path/to/pulseboard/pulseboard/secrets/grafana-token"
      }
    }
  }
}
```

For clients with a different settings format, use the same command, arguments and environment variables. The client starts the server over standard input and output, so no MCP port is opened.

The MCP tool list is limited to data source discovery and SQL. The `query_sql` exception is needed because Grafana MCP can send arbitrary SQL. PostgreSQL enforces the privilege boundary through `pulseboard_reader`, which can read collected records and measurements but can neither change them nor read the private Oura OAuth schema.

## 3. Optional local Streamable HTTP

For a local client that requires HTTP and supports custom headers, run this from the Pulseboard repository root:

```sh
export GRAFANA_URL=https://localhost:8443
export GRAFANA_SERVICE_ACCOUNT_TOKEN_FILE="$PWD/pulseboard/secrets/grafana-token"
export MCP_GRAFANA_SERVER_TOKEN="$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')"
mcp-grafana --transport streamable-http --address 127.0.0.1:8000 --endpoint-path /mcp \
  --tls-ca-file "$PWD/pulseboard/secrets/caddy-root.crt" \
  --disable-write --enable-write-tools query_sql --enabled-tools sql,datasource
```

Set the client URL to `http://127.0.0.1:8000/mcp` and its `Authorization` header to `Bearer <MCP_GRAFANA_SERVER_TOKEN>`. Use the generated value from the same shell and update the client whenever you generate a new one. Keep the listener bound to loopback.

Cloud-hosted clients need a separately secured HTTPS deployment with authentication supported by the client. This local setup is for clients running on the Pulseboard machine.

## 4. Query your measurements

Ask the assistant to discover the datasource and inspect `pulseboard.both_sources` using the SQL tools. For example:

```sql
SELECT source, measured_at, value, unit
FROM pulseboard.both_sources
WHERE metric = 'heart_rate' AND kind = 'measurement'
ORDER BY measured_at DESC NULLS LAST
LIMIT 20;
```

Ask for explicit sources, timestamps and units. Do not treat missing values as zeros or add overlapping Garmin and Oura daily totals. For additional views and data semantics, see [the data model](pulseboard.md#data-and-merge-rules).

## Privacy and validation

The dashboard itself needs no AI service. An assistant can read original provider records, which can include personal details, and may send query results to its AI provider. Connect only clients you trust with that data. Keep tokens out of Git and revoke the Grafana token when you stop using MCP. Use a separate installation for each person.
