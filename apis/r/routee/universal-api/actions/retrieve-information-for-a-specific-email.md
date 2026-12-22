# Routee: Retrieve information for a specific email

Retrieves information for a specific email from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-information-for-a-specific-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-information-for-a-specific-email/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-information-for-a-specific-email/run', {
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
| `id` | string | yes | Email ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "recipient": "string",
      "send_date": "string",
      "sender": "string",
      "sender_ip": "string",
      "smtp_answer_code": "string",
      "smtp_answer_data": "string",
      "smtp_answer_subcode": "string",
      "subject": "string",
      "total_size": "string",
      "tracking": {
        "click": 1,
        "client_info": [
          [
            {}
          ]
        ],
        "link": [
          [
            {}
          ]
        ],
        "open": 1
      },
      "used_ip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `recipient` | string |  |
| `send_date` | string |  |
| `sender` | string |  |
| `sender_ip` | string |  |
| `smtp_answer_code` | string |  |
| `smtp_answer_data` | string |  |
| `smtp_answer_subcode` | string |  |
| `subject` | string |  |
| `total_size` | string |  |
| `tracking` | object |  |
| `tracking.click` | number |  |
| `tracking.client_info[]` | array<object> |  |
| `tracking.client_info[].action_date` | string |  |
| `tracking.client_info[].browser` | string |  |
| `tracking.client_info[].country` | string |  |
| `tracking.client_info[].ip` | string |  |
| `tracking.client_info[].os` | string |  |
| `tracking.link[]` | array<object> |  |
| `tracking.link[].action_date` | string |  |
| `tracking.link[].browser` | string |  |
| `tracking.link[].country` | string |  |
| `tracking.link[].ip` | string |  |
| `tracking.link[].os` | string |  |
| `tracking.link[].screen_resolution` | string |  |
| `tracking.link[].url` | string |  |
| `tracking.open` | number |  |
| `used_ip` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /smtp/emails/:id` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-information-for-a-specific-email.md) for the provider-specific parameters and requirements.

