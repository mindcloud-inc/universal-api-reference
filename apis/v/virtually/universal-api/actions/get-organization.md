# Virtually: Get Organization

Retrieves organization details from your Virtually workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/virtually/actions/get-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Virtually `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/virtually/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/virtually/actions/get-organization/run', {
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
      "color": {},
      "createdAt": 1,
      "description": "string",
      "imageUri": {},
      "isSRM": true,
      "name": "Ava Chen",
      "orgId": "string",
      "ownerEmail": "ava@example.com",
      "ownerPhone": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | object |  |
| `createdAt` | number |  |
| `description` | string |  |
| `imageUri` | object |  |
| `isSRM` | boolean |  |
| `name` | string |  |
| `orgId` | string |  |
| `ownerEmail` | string |  |
| `ownerPhone` | object |  |

## Native endpoint

Through the native Virtually API, this operation is `GET /api/v2/orgs/:orgId` (base URL `https://app.tryvirtually.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization.md) for the provider-specific parameters and requirements.

