# Clio Grow: List Matters



```
POST https://connect.mindcloud.co/v2/universal/apps/clioGrow/actions/list-matters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clio Grow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clioGrow/actions/list-matters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clioGrow/actions/list-matters/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `createdSince` | date | no | Only include matters created on or after this ISO-8601 timestamp. |
| `updatedSince` | date | no | Only include matters updated on or after this ISO-8601 timestamp. |
| `inboxLeadId` | string | no | Only include matters associated with this inbox lead ID. |
| `submittedOnly` | boolean | no | Only include submitted matters when true. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "client": {},
      "clioId": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "globalId": "string",
      "hiredDate": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "inboxLeadId": 1,
      "isLocked": true,
      "location": "string",
      "primaryContact": {},
      "projectedValue": 1,
      "status": "string",
      "statusCategory": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `client` | object |  |
| `clioId` | number |  |
| `createdAt` | date |  |
| `description` | string |  |
| `globalId` | string |  |
| `hiredDate` | date |  |
| `id` | number |  |
| `inboxLeadId` | number |  |
| `isLocked` | boolean |  |
| `location` | string |  |
| `primaryContact` | object |  |
| `projectedValue` | number |  |
| `status` | string |  |
| `statusCategory` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Clio Grow API, this operation is `GET /matters` (base URL `https://api.clio.com/grow`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-matters.md) for the provider-specific parameters and requirements.

