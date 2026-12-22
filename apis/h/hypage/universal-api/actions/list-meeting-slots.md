# Hy.page: List Meeting Slots



```
POST https://connect.mindcloud.co/v2/universal/apps/hypage/actions/list-meeting-slots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hy.page `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hypage/actions/list-meeting-slots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hypage/actions/list-meeting-slots/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | string | yes | Meeting product ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "productId": "string",
      "productTitle": "string",
      "slots": [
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
| `productId` | string |  |
| `productTitle` | string |  |
| `slots` | array<object> |  |

## Native endpoint

Through the native Hy.page API, this operation is `GET /hyax-api/v1/meetings/slots` (base URL `https://platform.hyax.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-meeting-slots.md) for the provider-specific parameters and requirements.

