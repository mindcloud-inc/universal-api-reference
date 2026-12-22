# SendSafely: Get Directory



```
POST https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/get-directory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendSafely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/get-directory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/get-directory/run', {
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
      "directoryId": "string",
      "directoryName": "Ava Chen",
      "files": [
        "string"
      ],
      "response": "string",
      "subDirectories": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `directoryId` | string |  |
| `directoryName` | string |  |
| `files` | array<string> |  |
| `response` | string |  |
| `subDirectories` | array<string> |  |

## Native endpoint

Through the native SendSafely API, this operation is `GET /package/:packageId/directory/:directoryId` (base URL `https://app.sendsafely.com/api/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-directory.md) for the provider-specific parameters and requirements.

