# HTTP Dogs: Get HTTP Status Dog JSON



```
POST https://connect.mindcloud.co/v2/universal/apps/hTTPDogs/actions/get-http-status-dog-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HTTP Dogs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hTTPDogs/actions/get-http-status-dog-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "statusCode": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hTTPDogs/actions/get-http-status-dog-json/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "statusCode": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `statusCode` | number | yes | Required three-digit HTTP response status code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "image": "string",
      "status_code": 1,
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `image` | string | Dog image URL. |
| `status_code` | number | HTTP status code. |
| `title` | string | Status title. |
| `url` | string | Status documentation URL. |

## Native endpoint

Through the native HTTP Dogs API, this operation is `GET /:statusCode.json` (base URL `https://http.dog`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-http-status-dog-json.md) for the provider-specific parameters and requirements.

