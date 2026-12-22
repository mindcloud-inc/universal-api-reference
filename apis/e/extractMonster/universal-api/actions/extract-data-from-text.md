# Extract Monster: Extract Data From Text

Extracts structured data from text in Extract Monster.

```
POST https://connect.mindcloud.co/v2/universal/apps/extractMonster/actions/extract-data-from-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extract Monster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extractMonster/actions/extract-data-from-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "Enter the text to extract structured data from."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extractMonster/actions/extract-data-from-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "Enter the text to extract structured data from."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | Text content to analyze and extract data from. Example: `Enter the text to extract structured data from.`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `schemaJson` | string | no | Optional JSON schema string used to structure the extraction result. Example: `Optional JSON schema string.`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "extractedData": {},
      "status": "string",
      "textLength": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `extractedData` | object | Structured extraction payload returned for the text input. |
| `status` | string | Extraction request status. |
| `textLength` | number | Length of the analyzed text input. |

## Native endpoint

Through the native Extract Monster API, this operation is `POST /v1/extract/text` (base URL `https://api.extract.monster`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-data-from-text.md) for the provider-specific parameters and requirements.

