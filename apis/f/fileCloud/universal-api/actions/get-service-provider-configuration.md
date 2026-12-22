# FileCloud: Get Service Provider Configuration

Retrieves service provider configuration from FileCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/fileCloud/actions/get-service-provider-configuration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FileCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fileCloud/actions/get-service-provider-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fileCloud/actions/get-service-provider-configuration/run', {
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
      "authenticationSchemes": [
        {}
      ],
      "bulk": {},
      "changePassword": {},
      "etag": {},
      "filter": {},
      "meta": {},
      "patch": {},
      "schemas": [
        "string"
      ],
      "sort": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authenticationSchemes` | array<object> |  |
| `bulk` | object |  |
| `changePassword` | object |  |
| `etag` | object |  |
| `filter` | object |  |
| `meta` | object |  |
| `patch` | object |  |
| `schemas` | array<string> |  |
| `sort` | object |  |

## Native endpoint

Through the native FileCloud API, this operation is `GET /scim/ServiceProviderConfig` (base URL `https://mindcloud.filecloudtrial.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-service-provider-configuration.md) for the provider-specific parameters and requirements.

