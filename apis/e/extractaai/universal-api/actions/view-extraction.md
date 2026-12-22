# Extracta.ai: View Extraction

Retrieves an extraction from Extracta.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/extractaai/actions/view-extraction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extracta.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extractaai/actions/view-extraction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "extractionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extractaai/actions/view-extraction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "extractionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `extractionId` | string | yes | Unique identifier for the extraction. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "extractionDetails": {},
      "extractionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `extractionDetails` | object |  |
| `extractionId` | string |  |

## Native endpoint

Through the native Extracta.ai API, this operation is `POST /viewExtraction` (base URL `https://api.extracta.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-extraction.md) for the provider-specific parameters and requirements.

