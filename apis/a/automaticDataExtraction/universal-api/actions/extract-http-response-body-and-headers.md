# Automatic Data Extraction: Extract HTTP Response Body And Headers

Extracts HTTP response body and headers in Automatic Data Extraction.

```
POST https://connect.mindcloud.co/v2/universal/apps/automaticDataExtraction/actions/extract-http-response-body-and-headers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Automatic Data Extraction `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/automaticDataExtraction/actions/extract-http-response-body-and-headers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/automaticDataExtraction/actions/extract-http-response-body-and-headers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Absolute URL to extract data from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "httpResponseBody": "string",
      "httpResponseHeaders": [
        {}
      ],
      "statusCode": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `httpResponseBody` | string |  |
| `httpResponseHeaders` | array<object> |  |
| `statusCode` | number |  |
| `url` | string |  |

## Native endpoint

Through the native Automatic Data Extraction API, this operation is `POST /extract` (base URL `https://api.zyte.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-http-response-body-and-headers.md) for the provider-specific parameters and requirements.

