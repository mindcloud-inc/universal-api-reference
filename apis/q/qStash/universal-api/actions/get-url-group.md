# QStash: Get URL Group

Retrieves a URL Group from QStash by name.

```
POST https://connect.mindcloud.co/v2/universal/apps/qStash/actions/get-url-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QStash `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qStash/actions/get-url-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "urlGroupName": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qStash/actions/get-url-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "urlGroupName": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `urlGroupName` | string | yes | Name of the URL Group to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "endpoints": [
        {}
      ],
      "forwardAllHeaders": true,
      "method": "string",
      "name": "Ava Chen",
      "retries": 1,
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number |  |
| `endpoints` | array<object> |  |
| `forwardAllHeaders` | boolean |  |
| `method` | string |  |
| `name` | string |  |
| `retries` | number |  |
| `updatedAt` | number |  |

## Native endpoint

Through the native QStash API, this operation is `GET /v2/topics/:urlGroupName` (base URL `https://qstash-eu-central-1.upstash.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-url-group.md) for the provider-specific parameters and requirements.

