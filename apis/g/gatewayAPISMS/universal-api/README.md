# <img src="https://images.mindcloud.co/apps/icons/gateway-api-sms_1782742987991.png" alt="GatewayAPI SMS logo" width="28" height="28"> GatewayAPI SMS: Universal API

Send and track SMS messages with GatewayAPI

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gatewayAPISMS/latest
- **Category:** Support / Contact Center
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gatewayapi.com
- **Vendor API docs:** https://gatewayapi.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Balance](actions/get-account-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gatewayAPISMS/actions/get-account-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Account Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Balance](actions/get-account-balance.md) | read | Retrieves your GatewayAPI SMS account balance and currency. |

### Keyword

| Action | Operation | Description |
| --- | --- | --- |
| [List Keywords](actions/list-keywords.md) | read | Retrieves configured keywords from GatewayAPI SMS. |

### Keyword Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Check Keyword Availability](actions/check-keyword-availability.md) | read | Checks whether a keyword is available in GatewayAPI SMS. |

### Label Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage by Label](actions/get-usage-by-label.md) | read | Retrieves GatewayAPI SMS usage by label and country. |

### Sms Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Prices](actions/get-sms-prices.md) | read | Retrieves GatewayAPI SMS prices by country and prefix. |

