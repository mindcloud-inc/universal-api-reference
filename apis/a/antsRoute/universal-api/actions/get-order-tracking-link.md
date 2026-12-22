# AntsRoute: Get Order Tracking Link

Retrieves an order tracking link from AntsRoute by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/antsRoute/actions/get-order-tracking-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AntsRoute `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/antsRoute/actions/get-order-tracking-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "language": "en_GB"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/antsRoute/actions/get-order-tracking-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "language": "en_GB"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes |  |
| `language` | string | yes | Required language enum for the tracking page. Use one of `en_GB`, `fr_FR`, `es_ES`, `de_DE`, `it_IT`, or `nl_NL`. Default: `en_GB`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AntsRoute API returns.

## Native endpoint

Through the native AntsRoute API, this operation is `GET /capi/order/id/:id/tracking-link` (base URL `https://app.antsroute.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-tracking-link.md) for the provider-specific parameters and requirements.

