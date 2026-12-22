# Selzy: Get Message

Retrieves a message from Selzy.

```
POST https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Selzy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/selzy/actions/get-message/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "result": [
        {
          "active_version_id": 1,
          "body": "string",
          "created": "string",
          "id": 1,
          "images_behavior": "string",
          "lang_code": "string",
          "last_update": "string",
          "list_id": 1,
          "message_format": "string",
          "sender_email": "ava@example.com",
          "sender_name": "Ava Chen",
          "service_type": "string",
          "sub_user_login": "string",
          "subject": "string",
          "text_body": "string",
          "wrap_type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result[].active_version_id` | number |  |
| `result[].body` | string |  |
| `result[].created` | string |  |
| `result[].id` | number |  |
| `result[].images_behavior` | string |  |
| `result[].lang_code` | string |  |
| `result[].last_update` | string |  |
| `result[].list_id` | number |  |
| `result[].message_format` | string |  |
| `result[].sender_email` | string |  |
| `result[].sender_name` | string |  |
| `result[].service_type` | string |  |
| `result[].sub_user_login` | string |  |
| `result[].subject` | string |  |
| `result[].text_body` | string |  |
| `result[].wrap_type` | string |  |

## Native endpoint

Through the native Selzy API, this operation is `POST getMessage` (base URL `https://api.selzy.com/en/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-message.md) for the provider-specific parameters and requirements.

