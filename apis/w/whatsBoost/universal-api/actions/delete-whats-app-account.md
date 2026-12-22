# WhatsBoost: Delete WhatsApp Account

Deletes a WhatsApp account from WhatsBoost.

```
POST https://connect.mindcloud.co/v2/universal/apps/whatsBoost/actions/delete-whats-app-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WhatsBoost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whatsBoost/actions/delete-whats-app-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "unique": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whatsBoost/actions/delete-whats-app-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "unique": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `unique` | string | yes | WhatsApp Unique ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": true,
      "message": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | boolean |  |
| `message` | string |  |
| `status` | number |  |

## Native endpoint

Through the native WhatsBoost API, this operation is `POST /delete/wa.account` (base URL `https://whatsboost.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-whats-app-account.md) for the provider-specific parameters and requirements.

