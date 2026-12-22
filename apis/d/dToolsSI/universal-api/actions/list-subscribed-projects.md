# D-Tools SI: List Subscribed Projects



```
POST https://connect.mindcloud.co/v2/universal/apps/dToolsSI/actions/list-subscribed-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a D-Tools SI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dToolsSI/actions/list-subscribed-projects/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dToolsSI/actions/list-subscribed-projects/run', {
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
| `projects` | string | no |  |
| `totalCount` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "name": "Ava Chen",
      "client": "string",
      "number": "string",
      "progress": "string",
      "id": "string",
      "price": 1,
      "approved": true,
      "currencyCode": "string",
      "clientId": "string",
      "clientNumber": "string",
      "messageId": "string",
      "integrationProjectId": "string",
      "cONumber": "string",
      "importedOn": "string",
      "publishedOn": "string",
      "publishedOnUnixTimeMs": 1,
      "deleted": true,
      "archived": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string |  |
| `client` | string |  |
| `number` | string |  |
| `progress` | string |  |
| `id` | string |  |
| `price` | number |  |
| `approved` | boolean |  |
| `currencyCode` | string |  |
| `clientId` | string |  |
| `clientNumber` | string |  |
| `messageId` | string |  |
| `integrationProjectId` | string |  |
| `cONumber` | string |  |
| `importedOn` | string |  |
| `publishedOn` | string |  |
| `publishedOnUnixTimeMs` | number |  |
| `deleted` | boolean |  |
| `archived` | boolean |  |

## Native endpoint

Through the native D-Tools SI API, this operation is `GET Subscribe/Projects` (base URL `https://api.d-tools.com/SI/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-subscribed-projects.md) for the provider-specific parameters and requirements.

