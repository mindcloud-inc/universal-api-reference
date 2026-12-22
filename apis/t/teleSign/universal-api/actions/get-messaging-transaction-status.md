# TeleSign: Get Messaging Transaction Status



```
POST https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/get-messaging-transaction-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TeleSign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/get-messaging-transaction-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/get-messaging-transaction-status/run', {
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
      "additional_info": {
        "mcc": "string",
        "mnc": "string"
      },
      "channel_status": [
        {}
      ],
      "currency": "string",
      "price": "string",
      "reference_id": "string",
      "status": {
        "code": 1,
        "description": "string",
        "last_channel": "string",
        "updated_on": "string"
      },
      "verify": {
        "code_entered": "string",
        "code_state": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additional_info.mcc` | string |  |
| `additional_info.mnc` | string |  |
| `channel_status` | array<object> |  |
| `currency` | string |  |
| `price` | string |  |
| `reference_id` | string |  |
| `status.code` | number |  |
| `status.description` | string |  |
| `status.last_channel` | string |  |
| `status.updated_on` | string |  |
| `verify.code_entered` | string |  |
| `verify.code_state` | string |  |

## Native endpoint

Through the native TeleSign API, this operation is `GET /v1/omnichannel/{reference_id}` (base URL `https://rest-ww.telesign.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-messaging-transaction-status.md) for the provider-specific parameters and requirements.

