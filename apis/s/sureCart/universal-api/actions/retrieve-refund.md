# SureCart: Retrieve Refund



```
POST https://connect.mindcloud.co/v2/universal/apps/sureCart/actions/retrieve-refund/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SureCart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sureCart/actions/retrieve-refund/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "7df72bb5-d1c1-43fb-bbd0-81651c1f53b2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sureCart/actions/retrieve-refund/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "7df72bb5-d1c1-43fb-bbd0-81651c1f53b2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The refund ID to retrieve. Example: `7df72bb5-d1c1-43fb-bbd0-81651c1f53b2`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SureCart API returns.

## Native endpoint

Through the native SureCart API, this operation is `GET v1/refunds/:id` (base URL `https://api.surecart.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-refund.md) for the provider-specific parameters and requirements.

