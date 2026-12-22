# Assembly.com: List Companies

Retrieves companies from Assembly.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/assemblycom/actions/list-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Assembly.com `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assemblycom/actions/list-companies/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assemblycom/actions/list-companies/run', {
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
| `name` | string | no | The name of the company to query for. |
| `isPlaceholder` | boolean | no | If true, filter for all placeholder companies. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "fallbackColor": "string",
          "iconImageUrl": "https://example.com",
          "id": "string",
          "isPlaceholder": true,
          "name": "Ava Chen",
          "object": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].createdAt` | date |  |
| `data[].fallbackColor` | string |  |
| `data[].iconImageUrl` | string |  |
| `data[].id` | string |  |
| `data[].isPlaceholder` | boolean |  |
| `data[].name` | string |  |
| `data[].object` | string |  |

## Native endpoint

Through the native Assembly.com API, this operation is `GET /companies` (base URL `https://api.assembly.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-companies.md) for the provider-specific parameters and requirements.

