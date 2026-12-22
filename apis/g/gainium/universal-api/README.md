# <img src="https://images.mindcloud.co/apps/icons/gainium_1777305648269.png" alt="Gainium logo" width="28" height="28"> Gainium: Universal API

Create, run, and analyze crypto trading bots

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gainium/latest
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gainium.io
- **Vendor API docs:** https://api.gainium.io/api/docs/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Exchanges](actions/list-exchanges.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gainium/actions/list-exchanges/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [List Balances](actions/list-balances.md) | read |  |

### Bot Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bot Schema Definition](actions/get-bot-schema-definition.md) | read |  |
| [List Bot Schema Definitions](actions/list-bot-schema-definitions.md) | read |  |

### Bot Section

| Action | Operation | Description |
| --- | --- | --- |
| [List Bot Sections](actions/list-bot-sections.md) | read |  |

### Combo Backtest Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Combo Backtest Requests](actions/list-combo-backtest-requests.md) | read |  |

### Combo Bot

| Action | Operation | Description |
| --- | --- | --- |
| [List Combo Bots](actions/list-combo-bots.md) | read |  |

### Combo Deal

| Action | Operation | Description |
| --- | --- | --- |
| [List Combo Deals](actions/list-combo-deals.md) | read |  |

### Dca Backtest Request

| Action | Operation | Description |
| --- | --- | --- |
| [List DCA Backtest Requests](actions/list-dca-backtest-requests.md) | read |  |

### Dca Bot

| Action | Operation | Description |
| --- | --- | --- |
| [List DCA Bots](actions/list-dca-bots.md) | read |  |

### Dca Deal

| Action | Operation | Description |
| --- | --- | --- |
| [List DCA Deals](actions/list-dca-deals.md) | read |  |

### Exchange

| Action | Operation | Description |
| --- | --- | --- |
| [List Exchanges](actions/list-exchanges.md) | read |  |

### Global Variable

| Action | Operation | Description |
| --- | --- | --- |
| [List Global Variables](actions/list-global-variables.md) | read |  |

### Grid Backtest Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Grid Backtest Requests](actions/list-grid-backtest-requests.md) | read |  |

### Grid Bot

| Action | Operation | Description |
| --- | --- | --- |
| [List Grid Bots](actions/list-grid-bots.md) | read |  |

### Indicator

| Action | Operation | Description |
| --- | --- | --- |
| [Get Indicator Definition](actions/get-indicator-definition.md) | read |  |
| [List Indicator Types](actions/list-indicator-types.md) | read |  |

### Supported Exchange

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Exchanges](actions/list-supported-exchanges.md) | read |  |

### Terminal Deal

| Action | Operation | Description |
| --- | --- | --- |
| [List Terminal Deals](actions/list-terminal-deals.md) | read |  |

