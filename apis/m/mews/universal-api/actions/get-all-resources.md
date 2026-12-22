# Mews: Get All Resources

Retrieves resources from Mews.

```
POST https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-resources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mews `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-all-resources/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "createdUtc": "2026-05-07T12:00:00.000Z",
      "data": {},
      "descriptions": {},
      "directions": {},
      "enterpriseId": "string",
      "externalNames": {},
      "id": "string",
      "isActive": true,
      "name": "Ava Chen",
      "parentResourceId": "string",
      "state": "string",
      "updatedUtc": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdUtc` | date | Creation timestamp in UTC. |
| `data` | object | Resource type-specific payload. |
| `descriptions` | object | Localized descriptions. |
| `directions` | object | Localized directions payload. |
| `enterpriseId` | string | Enterprise identifier. |
| `externalNames` | object | External names payload. |
| `id` | string | Unique identifier of the resource. |
| `isActive` | boolean | Whether the resource is active. |
| `name` | string | Resource name. |
| `parentResourceId` | string | Parent resource identifier when present. |
| `state` | string | Resource state. |
| `updatedUtc` | date | Last update timestamp in UTC. |

## Native endpoint

Through the native Mews API, this operation is `POST /resources/getAll` (base URL `{{credentials.platformAddress}}/api/connector/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-all-resources.md) for the provider-specific parameters and requirements.

