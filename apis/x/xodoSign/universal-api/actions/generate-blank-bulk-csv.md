# Xodo Sign: Generate Blank Bulk CSV

Retrieves a blank bulk sending CSV for a template in Xodo Sign.

```
POST https://connect.mindcloud.co/v2/universal/apps/xodoSign/actions/generate-blank-bulk-csv/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xodo Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xodoSign/actions/generate-blank-bulk-csv/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "business_id": "string",
    "templateHash": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xodoSign/actions/generate-blank-bulk-csv/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "business_id": "string",
      "templateHash": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `business_id` | string | yes | The Xodo Sign business ID that owns the template. |
| `templateHash` | string | yes | The template hash to use for bulk sending CSV generation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "csv_content": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `csv_content` | string | Blank CSV structure in text format for the selected bulk-send template. |

## Native endpoint

Through the native Xodo Sign API, this operation is `GET /template/:templateHash/bulk/csv/blank` (base URL `https://api.eversign.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-blank-bulk-csv.md) for the provider-specific parameters and requirements.

