# Pilvio: List Billing Account Resources



```
POST https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/list-billing-account-resources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pilvio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/list-billing-account-resources/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/list-billing-account-resources/run', {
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
| `id` | string | yes | Billing account ID whose resources should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "backup": true,
      "billingAccount": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "hostname": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `backup` | boolean |  |
| `billingAccount` | number |  |
| `createdAt` | date |  |
| `description` | string |  |
| `hostname` | string |  |

## Native endpoint

Through the native Pilvio API, this operation is `GET /user-resource/billing_resources` (base URL `https://api.pilvio.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-billing-account-resources.md) for the provider-specific parameters and requirements.

