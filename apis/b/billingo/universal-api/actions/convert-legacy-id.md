# Billingo: Convert Legacy ID

Retrieves a Billingo v3 ID from legacy ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/billingo/actions/convert-legacy-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billingo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billingo/actions/convert-legacy-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "317377"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billingo/actions/convert-legacy-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "317377"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Legacy Billingo ID to convert to a v3 ID. Default: `317377`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "legacy_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `legacy_id` | number |  |

## Native endpoint

Through the native Billingo API, this operation is `GET /utils/convert-legacy-id/:id` (base URL `https://api.billingo.hu/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-legacy-id.md) for the provider-specific parameters and requirements.

