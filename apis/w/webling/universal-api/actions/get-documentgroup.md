# Webling: Get Documentgroup



```
POST https://connect.mindcloud.co/v2/universal/apps/webling/actions/get-documentgroup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webling/actions/get-documentgroup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "259"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webling/actions/get-documentgroup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "259"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Document group ID to retrieve. Example: `259`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "children": {},
      "links": {},
      "meta": {},
      "parents": [
        1
      ],
      "properties": {},
      "readonly": true,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `children` | object |  |
| `links` | object |  |
| `meta` | object |  |
| `parents` | array<number> |  |
| `properties` | object |  |
| `readonly` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native Webling API, this operation is `GET /documentgroup/:id` (base URL `https://{{credentials.instanceDomain}}/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-documentgroup.md) for the provider-specific parameters and requirements.

