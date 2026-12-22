# Zoho ZeptoMail: Get Email Log

Retrieves a specific email log from Zoho ZeptoMail.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoZeptoMail/actions/get-email-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho ZeptoMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoZeptoMail/actions/get-email-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailReference": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoZeptoMail/actions/get-email-log/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailReference": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailReference` | string | yes | Unique email reference returned by ZeptoMail. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "bcc": "string",
        "cc": "string",
        "client_reference": "string",
        "from": "string",
        "is_delivered": true,
        "is_hb": true,
        "is_mailfailure": true,
        "is_sb": true,
        "mailagent_key": "string",
        "request_id": "string",
        "status": "string",
        "subject": "string",
        "to": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.bcc` | string |  |
| `data.cc` | string |  |
| `data.client_reference` | string |  |
| `data.from` | string |  |
| `data.is_delivered` | boolean |  |
| `data.is_hb` | boolean |  |
| `data.is_mailfailure` | boolean |  |
| `data.is_sb` | boolean |  |
| `data.mailagent_key` | string |  |
| `data.request_id` | string |  |
| `data.status` | string |  |
| `data.subject` | string |  |
| `data.to` | string |  |

## Native endpoint

Through the native Zoho ZeptoMail API, this operation is `GET email/email-reference/:emailReference` (base URL `https://api.zeptomail.com/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-log.md) for the provider-specific parameters and requirements.

