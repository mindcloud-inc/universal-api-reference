# OKSign: Update Organization Token Info

Updates organization token info in OKSign.

```
POST https://connect.mindcloud.co/v2/universal/apps/oKSign/actions/update-organization-token-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OKSign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oKSign/actions/update-organization-token-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oKSign/actions/update-organization-token-info/run', {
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
      "reason": [
        "string"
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
| `reason` | array<string> | Validation errors when the update fails. |
| `status` | string |  |

## Native endpoint

Through the native OKSign API, this operation is `POST /orgtokeninfo/update` (base URL `https://www.oksign.be/services/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-organization-token-info.md) for the provider-specific parameters and requirements.

