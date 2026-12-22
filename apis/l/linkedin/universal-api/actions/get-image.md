# LinkedIn: Get Image

Retrieves an image from LinkedIn.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkedin/actions/get-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkedIn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkedin/actions/get-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "imageUrn": "urn%3Ali%3Aimage%3AD4D10AQFS1_ExBi4C-w"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkedin/actions/get-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "imageUrn": "urn%3Ali%3Aimage%3AD4D10AQFS1_ExBi4C-w"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `imageUrn` | string | yes | Example: `urn%3Ali%3Aimage%3AD4D10AQFS1_ExBi4C-w`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "owner": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `owner` | string |  |
| `status` | string |  |

## Native endpoint

Through the native LinkedIn API, this operation is `GET /rest/images/:imageUrn` (base URL `https://api.linkedin.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-image.md) for the provider-specific parameters and requirements.

