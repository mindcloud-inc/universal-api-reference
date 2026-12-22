# SendSafely: Delete Recipients



```
POST https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/delete-recipients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendSafely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/delete-recipients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/delete-recipients/run', {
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
      "packageId": "string",
      "response": "string",
      "results": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `packageId` | string |  |
| `response` | string |  |
| `results` | object |  |

## Native endpoint

Through the native SendSafely API, this operation is `DELETE /package/:packageId/recipients/` (base URL `https://app.sendsafely.com/api/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-recipients.md) for the provider-specific parameters and requirements.

