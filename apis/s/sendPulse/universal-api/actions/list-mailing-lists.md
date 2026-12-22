# SendPulse: List Mailing Lists

Retrieves a list of mailing lists from SendPulse.

```
POST https://connect.mindcloud.co/v2/universal/apps/sendPulse/actions/list-mailing-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendPulse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendPulse/actions/list-mailing-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendPulse/actions/list-mailing-lists/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Maximum number of mailing lists to return. Example: `100`. |
| `offset` | number | no | Number of mailing lists to skip before returning results. Example: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active_email_qty": 1,
      "active_phones_quantity": 1,
      "all_email_qty": 1,
      "creationdate": "string",
      "exc_phones_quantity": 1,
      "id": 1,
      "inactive_email_qty": 1,
      "name": "Ava Chen",
      "new_phones_quantity": 1,
      "status": 1,
      "status_explain": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active_email_qty` | number |  |
| `active_phones_quantity` | number |  |
| `all_email_qty` | number |  |
| `creationdate` | string |  |
| `exc_phones_quantity` | number |  |
| `id` | number |  |
| `inactive_email_qty` | number |  |
| `name` | string |  |
| `new_phones_quantity` | number |  |
| `status` | number |  |
| `status_explain` | string |  |

## Native endpoint

Through the native SendPulse API, this operation is `GET /addressbooks` (base URL `https://api.sendpulse.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-mailing-lists.md) for the provider-specific parameters and requirements.

