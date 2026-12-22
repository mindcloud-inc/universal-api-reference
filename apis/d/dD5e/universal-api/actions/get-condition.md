# D&D 5e: Get Condition



```
POST https://connect.mindcloud.co/v2/universal/apps/dD5e/actions/get-condition/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a D&D 5e `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dD5e/actions/get-condition/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "index": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dD5e/actions/get-condition/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "index": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `index` | string | yes | Condition index. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "desc": [
        "string"
      ],
      "index": "string",
      "name": "Ava Chen",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `desc` | array<string> |  |
| `index` | string |  |
| `name` | string |  |
| `url` | string |  |

## Native endpoint

Through the native D&D 5e API, this operation is `GET /conditions/:index` (base URL `https://www.dnd5eapi.co/api/2014`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-condition.md) for the provider-specific parameters and requirements.

