# Merit: Get Recurring Invoice Details



```
POST https://connect.mindcloud.co/v2/universal/apps/merit/actions/get-recurring-invoice-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Merit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merit/actions/get-recurring-invoice-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "2757a822-be01-4564-530d-08de9fd83d73"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merit/actions/get-recurring-invoice-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "2757a822-be01-4564-530d-08de9fd83d73"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Recurring invoice ID. Example: `2757a822-be01-4564-530d-08de9fd83d73`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Merit API returns.

## Native endpoint

Through the native Merit API, this operation is `POST v2/getperinvoice` (base URL `https://aktiva.merit.ee/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recurring-invoice-details.md) for the provider-specific parameters and requirements.

