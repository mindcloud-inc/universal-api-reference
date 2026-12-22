# Veryfi: Get âDocs

Retrieves AnyDocs from Veryfi.

```
POST https://connect.mindcloud.co/v2/universal/apps/veryfi/actions/get-api-v8-partner-any-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Veryfi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veryfi/actions/get-api-v8-partner-any-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/veryfi/actions/get-api-v8-partner-any-documents/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `metaTags[]` | array<string> | no | Return documents containing these tags. |
| `metaExternalId` | string | no | Return documents with this meta.external_id. |
| `createdDateGt` | string | no | Return documents created after this date and time in ISO 8601 format . |
| `createdDateLt` | string | no | Return documents created before this date and time in ISO 8601 format . |
| `createdDateGte` | string | no | Return documents created beginning at this date and time in ISO 8601 format . |
| `createdDateLte` | string | no | Return documents created on and before this date and time in ISO 8601 format . |
| `updatedDateGt` | string | no | Return documents updated after this date and time in ISO 8601 format . |
| `updatedDateLt` | string | no | Return documents updated before this date and time in ISO 8601 format . |
| `updatedDateGte` | string | no | Return documents updated beginning at this date and time in ISO 8601 format . |
| `updatedDateLte` | string | no | Return documents updated on and before this date and time in ISO 8601 format . |
| `page` | number | no | Default value: 1 The page number. The response is capped to maximum of 50 results per page. |
| `pageSize` | number | no | Default value: 50 The number of Documents per page. |
| `boundingBoxes` | boolean | no | A field used to determine whether or not to return bounding_box and bounding_region for extracted fields in the Document response. |
| `confidenceDetails` | boolean | no | A field used to determine whether or not to return the score and ocr_score fields in the Document response. |
| `q` | string | no | Case sensitive. Return documents with this text or any extracted fields matching the value. Use asterisk for partial matches, e.g. q=Walmart* will return documents with either Walmart in ocr text or any extracted field containing Walmart. |
| `trackTotalResults` | boolean | no | Whether to always return accurate count of results, true makes it slower. |
| `blueprintName` | string | no | The name of the extraction blueprints. |
| `templateName` | string | no | Deprecated.The name of the extraction blueprints. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Veryfi API returns.

## Native endpoint

Through the native Veryfi API, this operation is `GET /api/v8/partner/any-documents` (base URL `https://api.veryfi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-v8-partner-any-documents.md) for the provider-specific parameters and requirements.

