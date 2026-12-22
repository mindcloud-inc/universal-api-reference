# LOBSTR.IO: Update Squid

Updates an existing squid in LOBSTR.IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/update-squid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LOBSTR.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/update-squid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "squidHash": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/update-squid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "squidHash": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `isActive` | boolean | no | Enable (true) or disable (false) the squid. |
| `name` | string | no | Display name for the squid. |
| `squidHash` | string | yes | The unique identifier (hash) of the squid. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": [
        {}
      ],
      "concurrency": 1,
      "crawler": "string",
      "createdAt": "string",
      "id": "string",
      "isActive": true,
      "name": "Ava Chen",
      "params": {},
      "schedule": {},
      "toComplete": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | array<object> |  |
| `concurrency` | number |  |
| `crawler` | string |  |
| `createdAt` | string |  |
| `id` | string |  |
| `isActive` | boolean |  |
| `name` | string |  |
| `params` | object |  |
| `schedule` | object |  |
| `toComplete` | boolean |  |

## Native endpoint

Through the native LOBSTR.IO API, this operation is `POST /v1/squids/:squid_hash` (base URL `https://api.lobstr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-squid.md) for the provider-specific parameters and requirements.

