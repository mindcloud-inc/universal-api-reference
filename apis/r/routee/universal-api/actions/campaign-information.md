# Routee: Campaign information

Retrieves detailed campaign information from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/campaign-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/campaign-information/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/campaign-information/run', {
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
| `id` | string | yes | Campaign ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "all_email_qty": 1,
      "id": "string",
      "message": {
        "attachments": "string",
        "list_id": "string",
        "sender_email": "ava@example.com",
        "sender_name": "Ava Chen",
        "subject": "string"
      },
      "name": "Ava Chen",
      "overdraft_currency": "string",
      "overdraft_price": 1,
      "paid_email_qty": "ava@example.com",
      "statistics": [
        [
          {}
        ]
      ],
      "status": "string",
      "tariff_email_qty": "ava@example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `all_email_qty` | number |  |
| `id` | string |  |
| `message` | object |  |
| `message.attachments` | string |  |
| `message.list_id` | string |  |
| `message.sender_email` | string |  |
| `message.sender_name` | string |  |
| `message.subject` | string |  |
| `name` | string |  |
| `overdraft_currency` | string |  |
| `overdraft_price` | number |  |
| `paid_email_qty` | string |  |
| `statistics[]` | array<object> |  |
| `statistics[].code` | number |  |
| `statistics[].count` | number |  |
| `statistics[].explain` | string |  |
| `status` | string |  |
| `tariff_email_qty` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /campaigns/:id` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/campaign-information.md) for the provider-specific parameters and requirements.

