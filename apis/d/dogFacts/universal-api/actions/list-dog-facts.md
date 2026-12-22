# Dog Facts: List Dog Facts



```
POST https://connect.mindcloud.co/v2/universal/apps/dogFacts/actions/list-dog-facts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dog Facts `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dogFacts/actions/list-dog-facts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dogFacts/actions/list-dog-facts/run', {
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
| `limit` | number | no | Maximum number of random dog facts to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[]` | array<object> | Array of returned dog-fact resources. |
| `data[].attributes` | object | Dog-fact resource attributes. |
| `data[].attributes.body` | string | Dog fact text. |
| `data[].id` | string | Dog-fact resource identifier. |
| `data[].type` | string | JSON:API resource type. |

## Native endpoint

Through the native Dog Facts API, this operation is `GET /facts` (base URL `https://dogapi.dog/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-dog-facts.md) for the provider-specific parameters and requirements.

