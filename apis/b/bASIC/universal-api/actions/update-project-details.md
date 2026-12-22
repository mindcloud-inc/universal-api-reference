# BASIC: Update project details

Updates existing project details in BASIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/update-project-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BASIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/update-project-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/update-project-details/run', {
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
      "data": {
        "id": "string",
        "name": "Ava Chen",
        "profile": {},
        "slug": "string",
        "updated_at": "2026-05-07T12:00:00.000Z",
        "website": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.id` | string |  |
| `data.name` | string |  |
| `data.profile` | object |  |
| `data.slug` | string |  |
| `data.updated_at` | date |  |
| `data.website` | string |  |

## Native endpoint

Through the native BASIC API, this operation is `PATCH /project/{id}` (base URL `https://api.basic.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-project-details.md) for the provider-specific parameters and requirements.

