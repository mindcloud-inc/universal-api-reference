# api4ai: Get Image Anonymization API Version

Retrieves the image anonymization API version from api4ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/api4ai/actions/get-image-anonymization-api-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a api4ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/api4ai/actions/get-image-anonymization-api-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/api4ai/actions/get-image-anonymization-api-version/run', {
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
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `version` | string | Provider API version string. |

## Native endpoint

Through the native api4ai API, this operation is `GET /img-anonymization/v1/version` (base URL `https://api4ai.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-image-anonymization-api-version.md) for the provider-specific parameters and requirements.

