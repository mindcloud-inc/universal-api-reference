# Mural: Get Export URL

Retrieves a mural export URL from Mural.

```
POST https://connect.mindcloud.co/v2/universal/apps/mural/actions/get-export-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mural `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mural/actions/get-export-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "muralId": "string",
    "exportId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mural/actions/get-export-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "muralId": "string",
      "exportId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `muralId` | string | yes |  |
| `exportId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdOn": 1,
      "expireOn": 1,
      "exportId": "string",
      "muralId": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdOn` | number |  |
| `expireOn` | number |  |
| `exportId` | string |  |
| `muralId` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Mural API, this operation is `GET /murals/:muralId/exports/:exportId` (base URL `https://app.mural.co/api/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-export-url.md) for the provider-specific parameters and requirements.

