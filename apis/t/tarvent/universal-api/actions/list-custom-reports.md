# Tarvent: List Custom Reports

Retrieves custom reports from Tarvent.

```
POST https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/list-custom-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tarvent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/list-custom-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/list-custom-reports/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": "string",
      "isEnabled": true,
      "isInitialized": true,
      "lastRunUtc": "2026-05-07T12:00:00.000Z",
      "modifiedUtc": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `id` | string |  |
| `isEnabled` | boolean |  |
| `isInitialized` | boolean |  |
| `lastRunUtc` | date |  |
| `modifiedUtc` | date |  |
| `name` | string |  |

## Native endpoint

Through the native Tarvent API, this operation is `POST /graphql` (base URL `https://api.tarvent.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-custom-reports.md) for the provider-specific parameters and requirements.

