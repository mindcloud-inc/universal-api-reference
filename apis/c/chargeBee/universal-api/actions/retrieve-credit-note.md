# ChargeBee: Retrieve Credit Note

Retrieves a credit note from ChargeBee.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/retrieve-credit-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChargeBee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/retrieve-credit-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "credit_note_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/retrieve-credit-note/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "credit_note_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `credit_note_id` | string | yes | The Chargebee credit note identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency_code": "string",
      "customer_id": "string",
      "date": 1,
      "id": "string",
      "object": "string",
      "reason_code": "string",
      "status": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency_code` | string |  |
| `customer_id` | string |  |
| `date` | number |  |
| `id` | string |  |
| `object` | string |  |
| `reason_code` | string |  |
| `status` | string |  |
| `total` | number |  |

## Native endpoint

Through the native ChargeBee API, this operation is `GET credit_notes/:credit_note_id` (base URL `https://{{credentials.baseUrl}}.chargebee.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-credit-note.md) for the provider-specific parameters and requirements.

