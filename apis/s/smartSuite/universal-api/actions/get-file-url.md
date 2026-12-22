# SmartSuite: Get File URL

Retrieves a shared file URL from SmartSuite.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartSuite/actions/get-file-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartSuite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSuite/actions/get-file-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileHandle": "56dTssb4TA6wAZWFVhqg"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSuite/actions/get-file-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileHandle": "56dTssb4TA6wAZWFVhqg"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileHandle` | string | yes | The SmartSuite file handle to exchange for a temporary download URL. Example: `56dTssb4TA6wAZWFVhqg`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `url` | string |  |

## Native endpoint

Through the native SmartSuite API, this operation is `GET /shared-files/:fileHandle/url/` (base URL `https://app.smartsuite.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-file-url.md) for the provider-specific parameters and requirements.

