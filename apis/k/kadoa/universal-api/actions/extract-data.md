# Kadoa: Extract Data



```
POST https://connect.mindcloud.co/v2/universal/apps/kadoa/actions/extract-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kadoa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kadoa/actions/extract-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "link": "https://example.com",
    "schemaId": "markdown"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kadoa/actions/extract-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "link": "https://example.com",
      "schemaId": "markdown"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `link` | string | yes | URL to extract from Default: `https://example.com`. |
| `schemaId` | string | yes | Schema ID or: html, body, markdown Default: `markdown`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string",
      "link": "https://example.com",
      "location": {
        "type": "string"
      },
      "requestTimeMs": 1,
      "screenshotUrl": "https://example.com",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string |  |
| `link` | string |  |
| `location.type` | string |  |
| `requestTimeMs` | number |  |
| `screenshotUrl` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Kadoa API, this operation is `POST /v4/adhoc/:schemaId` (base URL `https://api.kadoa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-data.md) for the provider-specific parameters and requirements.

