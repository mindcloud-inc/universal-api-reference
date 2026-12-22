# MRPeasy: Create Manufacturing Order

Creates a new manufacturing order in MRPeasy.

```
POST https://connect.mindcloud.co/v2/universal/apps/mrpeasy/actions/create-manufacturing-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MRPeasy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mrpeasy/actions/create-manufacturing-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "articleId": 1,
    "quantity": 1,
    "bomId": 1,
    "routingId": 1,
    "assignedId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mrpeasy/actions/create-manufacturing-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "articleId": 1,
      "quantity": 1,
      "bomId": 1,
      "routingId": 1,
      "assignedId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `articleId` | number | yes | MRPeasy article ID to manufacture. |
| `quantity` | number | yes | Manufacturing quantity. |
| `bomId` | number | yes | MRPeasy BOM ID. |
| `routingId` | number | yes | MRPeasy routing ID. |
| `assignedId` | number | yes | MRPeasy assigned user ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MRPeasy API returns.

## Native endpoint

Through the native MRPeasy API, this operation is `POST /manufacturing-orders` (base URL `https://api.mrpeasy.com/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-manufacturing-order.md) for the provider-specific parameters and requirements.

