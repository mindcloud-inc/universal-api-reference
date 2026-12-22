# Postbode: List Letters

Retrieves letters from a specific Postbode mailbox.

```
POST https://connect.mindcloud.co/v2/universal/apps/postbode/actions/list-letters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postbode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postbode/actions/list-letters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mailboxId": "155198"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postbode/actions/list-letters/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mailboxId": "155198"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mailboxId` | number | yes | The Postbode mailbox ID. Example: `155198`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "envelope_id": 1,
      "formatted_id": "string",
      "id": 1,
      "mailbox_id": 1,
      "metadata": {},
      "pages": 1,
      "printing": "string",
      "retour_envelope_id": 1,
      "retour_scan": "string",
      "service": "string",
      "sheets": 1,
      "shipping_id": 1,
      "shipping_method_id": 1,
      "status": "string",
      "tracking_code": "string",
      "uuid": "string",
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `envelope_id` | number |  |
| `formatted_id` | string |  |
| `id` | number |  |
| `mailbox_id` | number |  |
| `metadata` | object |  |
| `pages` | number |  |
| `printing` | string |  |
| `retour_envelope_id` | number |  |
| `retour_scan` | string |  |
| `service` | string |  |
| `sheets` | number |  |
| `shipping_id` | number |  |
| `shipping_method_id` | number |  |
| `status` | string |  |
| `tracking_code` | string |  |
| `uuid` | string |  |
| `weight` | number |  |

## Native endpoint

Through the native Postbode API, this operation is `GET /mailbox/:mailbox_id/letters` (base URL `https://app.postbode.nu/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-letters.md) for the provider-specific parameters and requirements.

