# Recruitee ATS: List Locations



```
POST https://connect.mindcloud.co/v2/universal/apps/recruiteeATS/actions/list-locations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recruitee ATS `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recruiteeATS/actions/list-locations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recruiteeATS/actions/list-locations/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | Search query for locations. |
| `scope` | string | no | Location scope filter. |
| `viewMode` | string | no | View mode filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archivedAt": {},
      "city": "string",
      "countryCode": "string",
      "createdAt": "string",
      "fullAddress": "string",
      "id": 1,
      "isValid": true,
      "langCode": "string",
      "name": "Ava Chen",
      "note": {},
      "postalCode": {},
      "stateCode": "string",
      "stateName": "Ava Chen",
      "street": {},
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archivedAt` | object |  |
| `city` | string |  |
| `countryCode` | string |  |
| `createdAt` | string |  |
| `fullAddress` | string |  |
| `id` | number |  |
| `isValid` | boolean |  |
| `langCode` | string |  |
| `name` | string |  |
| `note` | object |  |
| `postalCode` | object |  |
| `stateCode` | string |  |
| `stateName` | string |  |
| `street` | object |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Recruitee ATS API, this operation is `GET /c/:company_id/locations` (base URL `https://api.recruitee.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-locations.md) for the provider-specific parameters and requirements.

