# LionWheel Delivery: Get Visit

Retrieves a visit from LionWheel Delivery.

```
POST https://connect.mindcloud.co/v2/universal/apps/lionWheelDelivery/actions/get-visit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LionWheel Delivery `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lionWheelDelivery/actions/get-visit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "visitId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lionWheelDelivery/actions/get-visit/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "visitId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `visitId` | string | yes | The LionWheel visit ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "visit": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `visit` | object | The requested LionWheel visit. |

## Native endpoint

Through the native LionWheel Delivery API, this operation is `GET /visits/:visit_id` (base URL `https://test.lionwheel.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-visit.md) for the provider-specific parameters and requirements.

