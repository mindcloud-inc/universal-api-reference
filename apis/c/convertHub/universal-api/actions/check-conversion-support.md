# ConvertHub: Check Conversion Support

Checks whether ConvertHub supports a specific format conversion.

```
POST https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/check-conversion-support/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ConvertHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/check-conversion-support/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sourceFormat": "docx",
    "targetFormat": "pdf"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/check-conversion-support/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sourceFormat": "docx",
      "targetFormat": "pdf"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sourceFormat` | string | yes | Example: `docx`. |
| `targetFormat` | string | yes | Example: `pdf`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "source_format": {
        "extension": "string",
        "mime_type": "string",
        "type": "string"
      },
      "success": true,
      "supported": true,
      "target_format": {
        "extension": "string",
        "mime_type": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `source_format` | object |  |
| `source_format.extension` | string |  |
| `source_format.mime_type` | string |  |
| `source_format.type` | string |  |
| `success` | boolean |  |
| `supported` | boolean |  |
| `target_format` | object |  |
| `target_format.extension` | string |  |
| `target_format.mime_type` | string |  |
| `target_format.type` | string |  |

## Native endpoint

Through the native ConvertHub API, this operation is `GET /v2/formats/:sourceFormat/to/:targetFormat` (base URL `https://api.converthub.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-conversion-support.md) for the provider-specific parameters and requirements.

