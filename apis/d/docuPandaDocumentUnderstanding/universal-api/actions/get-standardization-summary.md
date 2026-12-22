# DocuPanda - Document Understanding: Get Standardization Count

Retrieves standardization counts from DocuPanda.

```
POST https://connect.mindcloud.co/v2/universal/apps/docuPandaDocumentUnderstanding/actions/get-standardization-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocuPanda - Document Understanding `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuPandaDocumentUnderstanding/actions/get-standardization-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docuPandaDocumentUnderstanding/actions/get-standardization-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "schemaNames": [
        "Ava Chen"
      ],
      "totalStandardizations": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `schemaNames` | array<string> | List of schema names. |
| `totalStandardizations` | number | Total number of standardizations. |

## Native endpoint

Through the native DocuPanda - Document Understanding API, this operation is `GET /standardizations/summary` (base URL `https://app.docupipe.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-standardization-summary.md) for the provider-specific parameters and requirements.

