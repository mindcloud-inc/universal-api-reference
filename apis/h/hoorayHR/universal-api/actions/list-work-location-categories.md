# HoorayHR: List Work Location Categories

Retrieves work location categories from HoorayHR.

```
POST https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/list-work-location-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HoorayHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/list-work-location-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/list-work-location-categories/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "icon": "string",
      "id": 1,
      "name": "Ava Chen",
      "systemCategoryType": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `icon` | string |  |
| `id` | number |  |
| `name` | string |  |
| `systemCategoryType` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native HoorayHR API, this operation is `GET /work-location-categories` (base URL `https://api.hoorayhr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-work-location-categories.md) for the provider-specific parameters and requirements.

