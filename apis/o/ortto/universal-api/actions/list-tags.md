# Ortto: List Tags



```
POST https://connect.mindcloud.co/v2/universal/apps/ortto/actions/list-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ortto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ortto/actions/list-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ortto/actions/list-tags/run', {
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
| `q` | string | no | Search tag names. Ortto splits the value into tokens and matches all tokens. Default: ` `. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "createdAt": "string",
      "createdByEmail": "ava@example.com",
      "createdById": "string",
      "createdByName": "Ava Chen",
      "id": 1,
      "instanceId": "string",
      "lastUsed": "string",
      "name": "Ava Chen",
      "subscribers": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `createdAt` | string |  |
| `createdByEmail` | string |  |
| `createdById` | string |  |
| `createdByName` | string |  |
| `id` | number |  |
| `instanceId` | string |  |
| `lastUsed` | string |  |
| `name` | string |  |
| `subscribers` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Ortto API, this operation is `POST /tags/get` (base URL `{{credentials.apiBaseUrl}}/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tags.md) for the provider-specific parameters and requirements.

