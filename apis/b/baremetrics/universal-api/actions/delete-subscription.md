# Baremetrics: Delete Subscription

Deletes a subscription from Baremetrics.

```
POST https://connect.mindcloud.co/v2/universal/apps/baremetrics/actions/delete-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Baremetrics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/baremetrics/actions/delete-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "oid": "resource_1",
    "sourceId": "source_1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/baremetrics/actions/delete-subscription/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "oid": "resource_1",
      "sourceId": "source_1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `oid` | string | yes | Example: `resource_1`. |
| `sourceId` | string | yes | Please see [Sources](ref:sources) Example: `source_1`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Baremetrics API returns.

## Native endpoint

Through the native Baremetrics API, this operation is `DELETE /v1/:source_id/subscriptions/:oid` (base URL `https://sandbox.baremetrics.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-subscription.md) for the provider-specific parameters and requirements.

