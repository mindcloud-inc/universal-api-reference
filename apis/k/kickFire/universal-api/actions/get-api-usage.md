# KickFire: Get API Usage

Retrieves API usage information from KickFire.

```
POST https://connect.mindcloud.co/v2/universal/apps/kickFire/actions/get-api-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KickFire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kickFire/actions/get-api-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "edate": "2026-04-02",
    "sdate": "2026-04-01"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kickFire/actions/get-api-usage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "edate": "2026-04-02",
      "sdate": "2026-04-01"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `edate` | string | yes | Inclusive usage report end date in YYYY-MM-DD format. Example: `2026-04-02`. |
| `sdate` | string | yes | Inclusive usage report start date in YYYY-MM-DD format. Example: `2026-04-01`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        [
          {}
        ]
      ],
      "endpoint": "string",
      "endpointName": "Ava Chen",
      "status": "string",
      "totalQueries": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[]` | array<object> |  |
| `data[].dailyQueries` | string |  |
| `data[].queryDate` | string |  |
| `endpoint` | string |  |
| `endpointName` | string |  |
| `status` | string |  |
| `totalQueries` | string |  |

## Native endpoint

Through the native KickFire API, this operation is `GET /usage` (base URL `https://api.kickfire.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-usage.md) for the provider-specific parameters and requirements.

