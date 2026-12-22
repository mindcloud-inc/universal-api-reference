# Xodo Sign: List Businesses

Retrieves businesses from Xodo Sign.

```
POST https://connect.mindcloud.co/v2/universal/apps/xodoSign/actions/list-businesses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xodo Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xodoSign/actions/list-businesses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xodoSign/actions/list-businesses/run', {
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
      "business_connection_id": "string",
      "business_id": 1,
      "business_identifier": "string",
      "business_name": "Ava Chen",
      "business_status": 1,
      "creation_time_stamp": 1,
      "is_primary": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `business_connection_id` | string | Business connection identifier returned by the API. |
| `business_id` | number | Business ID returned by Xodo Sign. |
| `business_identifier` | string | Workspace subdomain identifier for the business. |
| `business_name` | string | Display name of the business. |
| `business_status` | number | Business status code for the business. |
| `creation_time_stamp` | number | Business creation time as a Unix timestamp. |
| `is_primary` | number | Whether the business is the primary business (1) or not (0). |

## Native endpoint

Through the native Xodo Sign API, this operation is `GET /business` (base URL `https://api.eversign.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-businesses.md) for the provider-specific parameters and requirements.

