# RotaCloud: List Logbook Entries



```
POST https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/list-logbook-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RotaCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/list-logbook-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rotaCloud/actions/list-logbook-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | no | Filter entries by ISO 8601 date. |
| `userId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categoryId": 1,
      "createdAt": "string",
      "createdBy": 1,
      "date": "string",
      "description": "string",
      "id": 1,
      "name": "Ava Chen",
      "time": "string",
      "updatedAt": "string",
      "updatedBy": 1,
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categoryId` | number |  |
| `createdAt` | string |  |
| `createdBy` | number |  |
| `date` | string |  |
| `description` | string |  |
| `id` | number |  |
| `name` | string |  |
| `time` | string |  |
| `updatedAt` | string |  |
| `updatedBy` | number |  |
| `userId` | number |  |

## Native endpoint

Through the native RotaCloud API, this operation is `GET /v2/logbook/user/:userId` (base URL `https://api.rotacloud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-logbook-entries.md) for the provider-specific parameters and requirements.

