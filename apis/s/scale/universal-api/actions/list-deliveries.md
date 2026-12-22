# Scale: List Deliveries



```
POST https://connect.mindcloud.co/v2/universal/apps/scale/actions/list-deliveries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scale/actions/list-deliveries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scale/actions/list-deliveries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deliveredAfter` | string | no | Only return deliveries delivered after this timestamp. |
| `deliveredBefore` | string | no | Only return deliveries delivered before this timestamp. |
| `expand` | string | no | Comma-separated fields to expand in the response. |
| `projectId` | string | yes | Scale project identifier. Required in MindCloud for this action. |
| `projectName` | string | no | Optional alternative to Project ID when you want to scope by project name instead. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deliveries": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deliveries` | array<object> | Array of delivery objects. |

## Native endpoint

Through the native Scale API, this operation is `GET /v2/deliveries` (base URL `https://api.scale.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-deliveries.md) for the provider-specific parameters and requirements.

