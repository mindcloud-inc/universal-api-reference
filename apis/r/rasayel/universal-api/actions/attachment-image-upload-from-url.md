# Rasayel: Attachment Image Upload From URL

Creates an image attachment in Rasayel from a URL.

```
POST https://connect.mindcloud.co/v2/universal/apps/rasayel/actions/attachment-image-upload-from-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rasayel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rasayel/actions/attachment-image-upload-from-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rasayel/actions/attachment-image-upload-from-url/run', {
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
      "attachment": {},
      "clientMutationId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachment` | object |  |
| `clientMutationId` | string |  |

## Native endpoint

Through the native Rasayel API, this operation is `POST /` (base URL `https://api.rasayel.io/api/graphql`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/attachment-image-upload-from-url.md) for the provider-specific parameters and requirements.

