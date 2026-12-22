# Teletype App: Get Project Details

Retrieves project details from Teletype App.

```
POST https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/get-project-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teletype App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/get-project-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/get-project-details/run', {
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
      "createdAt": {},
      "domain": "string",
      "id": "string",
      "name": "Ava Chen",
      "ownerId": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | object |  |
| `domain` | string |  |
| `id` | string |  |
| `name` | string |  |
| `ownerId` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Teletype App API, this operation is `GET /project/details` (base URL `https://api.teletype.app/public/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-details.md) for the provider-specific parameters and requirements.

