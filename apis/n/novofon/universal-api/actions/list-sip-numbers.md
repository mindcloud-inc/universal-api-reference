# Novofon: List SIP Numbers

Retrieves SIP numbers from Novofon.

```
POST https://connect.mindcloud.co/v2/universal/apps/novofon/actions/list-sip-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Novofon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/novofon/actions/list-sip-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/novofon/actions/list-sip-numbers/run', {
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
      "left": 1,
      "sips": [
        {
          "displayName": "Ava Chen",
          "id": "string",
          "lines": 1
        }
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `left` | number |  |
| `sips[].displayName` | string |  |
| `sips[].id` | string |  |
| `sips[].lines` | number |  |
| `status` | string |  |

## Native endpoint

Through the native Novofon API, this operation is `GET /v1/sip/` (base URL `https://api.novofon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sip-numbers.md) for the provider-specific parameters and requirements.

