# Jaicob: Retrieve Client



```
POST https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/retrieve-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jaicob `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/retrieve-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/retrieve-client/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Client identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatar": "string",
      "bannerImage": "string",
      "companyName": "Ava Chen",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "details": {},
      "id": "string",
      "locations": [
        {}
      ],
      "ownerLocations": [
        {}
      ],
      "slug": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | string |  |
| `bannerImage` | string |  |
| `companyName` | string |  |
| `createdAt` | date |  |
| `details` | object |  |
| `id` | string |  |
| `locations` | array<object> |  |
| `ownerLocations` | array<object> |  |
| `slug` | string |  |
| `updatedAt` | date |  |
| `website` | string |  |

## Native endpoint

Through the native Jaicob API, this operation is `GET /clients/public/[:id]` (base URL `https://api.jaicob.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-client.md) for the provider-specific parameters and requirements.

