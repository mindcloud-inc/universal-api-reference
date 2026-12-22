# LOBSTR.IO: Get Squid Details

Retrieves squid details from LOBSTR.IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-squid-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LOBSTR.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-squid-details/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/get-squid-details/run', {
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
| `squidHash` | string | yes | The unique identifier (hash) of the squid. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "concurrency": 1,
      "crawler": "string",
      "crawlerName": "Ava Chen",
      "createdAt": "string",
      "icon": "string",
      "id": "string",
      "isActive": true,
      "isReady": true,
      "message": "string",
      "name": "Ava Chen",
      "params": {},
      "toComplete": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `concurrency` | number |  |
| `crawler` | string |  |
| `crawlerName` | string |  |
| `createdAt` | string |  |
| `icon` | string |  |
| `id` | string |  |
| `isActive` | boolean |  |
| `isReady` | boolean |  |
| `message` | string |  |
| `name` | string |  |
| `params` | object |  |
| `toComplete` | boolean |  |

## Native endpoint

Through the native LOBSTR.IO API, this operation is `GET /v1/squids/:squid_hash` (base URL `https://api.lobstr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-squid-details.md) for the provider-specific parameters and requirements.

