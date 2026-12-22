# Loopy Loyalty: Push Latest Campaign Changes



```
POST https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/push-latest-campaign-changes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loopy Loyalty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/push-latest-campaign-changes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "5fcDywPejwj9QszwngBTKg"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/push-latest-campaign-changes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "5fcDywPejwj9QszwngBTKg"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Campaign ID to push updated changes to. Example: `5fcDywPejwj9QszwngBTKg`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the campaign changes were pushed successfully. |

## Native endpoint

Through the native Loopy Loyalty API, this operation is `POST /campaign/:id/push` (base URL `https://api.loopyloyalty.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/push-latest-campaign-changes.md) for the provider-specific parameters and requirements.

