# HiDrive: Get Unique Identifier

Retrieves a unique identifier from HiDrive.

```
POST https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/get-unique-identifier/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HiDrive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/get-unique-identifier/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/get-unique-identifier/run', {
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
      "unique": "string",
      "unique_mac": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `unique` | string | Unique HiDrive identifier. |
| `unique_mac` | string | Unique MAC value. |

## Native endpoint

Through the native HiDrive API, this operation is `GET /unique` (base URL `https://api.hidrive.strato.com/2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-unique-identifier.md) for the provider-specific parameters and requirements.

