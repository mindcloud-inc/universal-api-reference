# Zakeke: Retrieve Composition By ID



```
POST https://connect.mindcloud.co/v2/universal/apps/zakeke/actions/retrieve-composition-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zakeke `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zakeke/actions/retrieve-composition-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "compositionId": "000-RE1olDzbT234viB6D11a10",
    "quantity": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zakeke/actions/retrieve-composition-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "compositionId": "000-RE1olDzbT234viB6D11a10",
      "quantity": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `compositionId` | string | yes | Unique configuration identifier provided by Zakeke. Example: `000-RE1olDzbT234viB6D11a10`. |
| `quantity` | number | yes | Quantity used to calculate composition pricing and totals. Example: `1`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Zakeke API returns.

## Native endpoint

Through the native Zakeke API, this operation is `GET /v2/compositions/{compositionID}/{quantity}` (base URL `https://api.zakeke.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-composition-by-id.md) for the provider-specific parameters and requirements.

