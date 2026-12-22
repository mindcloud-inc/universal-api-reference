# Webcrawler API: Get Organization Usage

Retrieves organization usage statistics from Webcrawler API.

```
POST https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/get-organization-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webcrawler API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/get-organization-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/get-organization-usage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | no | Start date in YYYY-MM-DD format. |
| `to` | string | no | End date in YYYY-MM-DD format. |
| `include_daily` | boolean | no | Include daily breakdown in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "costUsd": 1,
      "from": "string",
      "orgId": "string",
      "requests": 1,
      "to": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `costUsd` | number | Total usage cost in USD for the requested period. |
| `from` | string | Usage period start date. |
| `orgId` | string | Organization identifier. |
| `requests` | number | Total request count for the requested period. |
| `to` | string | Usage period end date. |

## Native endpoint

Through the native Webcrawler API API, this operation is `GET /v2/organization/usage` (base URL `https://api.webcrawlerapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-usage.md) for the provider-specific parameters and requirements.

