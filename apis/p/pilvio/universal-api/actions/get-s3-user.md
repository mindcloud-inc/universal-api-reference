# Pilvio: Get S3 User



```
POST https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-s3-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pilvio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-s3-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pilvio/actions/get-s3-user/run', {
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
      "caps": [
        "string"
      ],
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "maxBuckets": 1,
      "s3Credentials": [
        {
          "accessKey": "string"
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
| `caps` | array<string> |  |
| `displayName` | string |  |
| `email` | string |  |
| `maxBuckets` | number |  |
| `s3Credentials[].accessKey` | string |  |

## Native endpoint

Through the native Pilvio API, this operation is `GET /storage/user` (base URL `https://api.pilvio.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-s3-user.md) for the provider-specific parameters and requirements.

