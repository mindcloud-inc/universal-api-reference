# Channels: List Phone Numbers

Retrieves phone numbers from Channels.

```
POST https://connect.mindcloud.co/v2/universal/apps/channels/actions/list-phone-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Channels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/channels/actions/list-phone-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/channels/actions/list-phone-numbers/run', {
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
      "": [
        {
          "availableForSms": true,
          "eea": true,
          "id": 1,
          "initial": true,
          "isoCountry": "string",
          "label": "string",
          "msisdn": "string"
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
| `[].availableForSms` | boolean |  |
| `[].eea` | boolean |  |
| `[].id` | number |  |
| `[].initial` | boolean |  |
| `[].isoCountry` | string |  |
| `[].label` | string |  |
| `[].msisdn` | string |  |

## Native endpoint

Through the native Channels API, this operation is `GET /api/v1/msisdns` (base URL `https://api.channels.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-phone-numbers.md) for the provider-specific parameters and requirements.

