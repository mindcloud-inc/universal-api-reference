# Dropmark: Get Activity XML



```
POST https://connect.mindcloud.co/v2/universal/apps/dropmark/actions/get-activity-xml/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dropmark `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropmark/actions/get-activity-xml/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dropmark/actions/get-activity-xml/run', {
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
      "content": "string",
      "format": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Raw XML document returned by the activity feed. |
| `format` | string | Feed format identifier. |

## Native endpoint

Through the native Dropmark API, this operation is `GET /activity.xml` (base URL `https://{{credentials.subdomain}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-activity-xml.md) for the provider-specific parameters and requirements.

