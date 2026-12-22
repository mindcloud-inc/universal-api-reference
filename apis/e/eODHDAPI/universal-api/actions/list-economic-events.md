# EODHD: List Economic Events

Retrieves economic events from EODHD API.

```
POST https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-economic-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EODHD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-economic-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eODHDAPI/actions/list-economic-events/run', {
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
| `from` | date | no | Start date in YYYY-MM-DD format. Example: `2025-01-01`. |
| `to` | date | no | End date in YYYY-MM-DD format. Example: `2025-12-31`. |
| `country` | string | no | Country code filter, for example US. Example: `US`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `comparison` | string | no | Optional economic-event comparison filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actual": 1,
      "change": 1,
      "changePercentage": 1,
      "country": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "estimate": 1,
      "event": "string",
      "impact": "string",
      "previous": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actual` | number | Actual value. |
| `change` | number | Absolute change. |
| `changePercentage` | number | Change percentage. |
| `country` | string | Country code. |
| `date` | date | Event date. |
| `estimate` | number | Estimated value. |
| `event` | string | Economic event name. |
| `impact` | string | Impact value. |
| `previous` | number | Previous value. |

## Native endpoint

Through the native EODHD API, this operation is `GET /economic-events` (base URL `https://eodhd.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-economic-events.md) for the provider-specific parameters and requirements.

