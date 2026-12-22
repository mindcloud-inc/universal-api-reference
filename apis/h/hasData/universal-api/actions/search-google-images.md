# HasData: Search Google Images

Retrieves Google Images results from HasData.

```
POST https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-google-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HasData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-google-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-google-images/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceType` | string | no | Device type for the image search, such as desktop. |
| `ijn` | number | no | Image result page number, where 0 is the first page. |
| `location` | string | no | Google canonical location for the image search. |
| `q` | string | yes | Search query for Google Images. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "imagesResults": [
        {}
      ],
      "requestMetadata": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `imagesResults` | array<object> |  |
| `requestMetadata` | object |  |

## Native endpoint

Through the native HasData API, this operation is `GET /scrape/google/images` (base URL `https://api.hasdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-google-images.md) for the provider-specific parameters and requirements.

