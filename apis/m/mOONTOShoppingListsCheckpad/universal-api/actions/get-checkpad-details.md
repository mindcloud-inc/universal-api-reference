# MOONTO Shopping Lists - Checkpad: Get Checkpad Details

Retrieves current checkpad details from Checkpad.

```
POST https://connect.mindcloud.co/v2/universal/apps/mOONTOShoppingListsCheckpad/actions/get-checkpad-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MOONTO Shopping Lists - Checkpad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mOONTOShoppingListsCheckpad/actions/get-checkpad-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "checkpad_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mOONTOShoppingListsCheckpad/actions/get-checkpad-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "checkpad_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `checkpad_id` | string | yes | The ID of the MOONTO checkpad. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batch_no": "string",
      "battery_percent": 1,
      "checkpad_id": "string",
      "custom_name": "Ava Chen",
      "energy_mode": 1,
      "firmware": "string",
      "last_contact": 1,
      "model_code": "string",
      "model_name": "Ava Chen",
      "sound_volume": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batch_no` | string |  |
| `battery_percent` | number |  |
| `checkpad_id` | string |  |
| `custom_name` | string |  |
| `energy_mode` | number |  |
| `firmware` | string |  |
| `last_contact` | number |  |
| `model_code` | string |  |
| `model_name` | string |  |
| `sound_volume` | number |  |

## Native endpoint

Through the native MOONTO Shopping Lists - Checkpad API, this operation is `GET /checkpads/{checkpad_id}` (base URL `https://api.moonto.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-checkpad-details.md) for the provider-specific parameters and requirements.

