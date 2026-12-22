# Payfunnels: Update Setup Fee

Updates an existing setup fee in Payfunnels.

```
POST https://connect.mindcloud.co/v2/universal/apps/payfunnels/actions/update-setup-fee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Payfunnels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payfunnels/actions/update-setup-fee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/payfunnels/actions/update-setup-fee/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique identifier of the setup fee to update. |
| `name` | string | no | Updated name for the setup fee. |
| `setAsDefault` | boolean | no | Set true to mark this setup fee as default for the business. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "currency": "string",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `currency` | string |  |
| `id` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Payfunnels API, this operation is `PUT /v1/fees/setup/{id}` (base URL `https://api.payfunnels.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-setup-fee.md) for the provider-specific parameters and requirements.

