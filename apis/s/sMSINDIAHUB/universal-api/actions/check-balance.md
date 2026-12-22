# SMSINDIAHUB: Check Balance

Retrieves your SMS credit balance from SMSINDIAHUB.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSINDIAHUB/actions/check-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSINDIAHUB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSINDIAHUB/actions/check-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSINDIAHUB/actions/check-balance/run', {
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
      "rawResponse": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `rawResponse` | string | Plain-text balance summary returned by SMSINDIAHUB. |

## Native endpoint

Through the native SMSINDIAHUB API, this operation is `GET /vendorsms/CheckBalance.aspx` (base URL `https://cloud.smsindiahub.in`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-balance.md) for the provider-specific parameters and requirements.

