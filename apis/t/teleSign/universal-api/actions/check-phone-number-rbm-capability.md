# TeleSign: Check Phone Number RBM Capability



```
POST https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/check-phone-number-rbm-capability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TeleSign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/check-phone-number-rbm-capability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teleSign/actions/check-phone-number-rbm-capability/run', {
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
      "reference_id": "string",
      "status": {
        "code": 1,
        "description": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `reference_id` | string |  |
| `status.code` | number |  |
| `status.description` | string |  |

## Native endpoint

Through the native TeleSign API, this operation is `GET /capability/rcs/{phone_number}/{agent_id}` (base URL `https://rest-ww.telesign.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-phone-number-rbm-capability.md) for the provider-specific parameters and requirements.

