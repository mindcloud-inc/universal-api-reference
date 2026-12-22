# EasyContent: Check API Key

Checks an EasyContent API key and returns its project.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyContent/actions/check-api-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyContent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyContent/actions/check-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyContent/actions/check-api-key/run', {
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
      "projectId": 1,
      "projectTitle": "string",
      "projectUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `projectId` | number |  |
| `projectTitle` | string |  |
| `projectUrl` | string |  |

## Native endpoint

Through the native EasyContent API, this operation is `GET /v2/content/auth` (base URL `https://easycontent.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-api-key.md) for the provider-specific parameters and requirements.

