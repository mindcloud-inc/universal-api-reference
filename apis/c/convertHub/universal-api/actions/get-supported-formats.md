# ConvertHub: Get Supported Formats

Retrieves supported file formats from ConvertHub.

```
POST https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/get-supported-formats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ConvertHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/get-supported-formats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/get-supported-formats/run', {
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
      "formats": {},
      "success": true,
      "total_formats": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `formats` | object |  |
| `success` | boolean |  |
| `total_formats` | number |  |

## Native endpoint

Through the native ConvertHub API, this operation is `GET /v2/formats` (base URL `https://api.converthub.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-supported-formats.md) for the provider-specific parameters and requirements.

