# DocMaker: Create Webpage PDF With Locale And Timezone Overrides

Creates a webpage PDF with locale and timezone overrides in DocMaker.

```
POST https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/create-webpage-pdf-with-locale-and-timezone-overrides/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocMaker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/create-webpage-pdf-with-locale-and-timezone-overrides/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "url": "https://example.com",
    "language": "string",
    "timeZone": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docMaker/actions/create-webpage-pdf-with-locale-and-timezone-overrides/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "url": "https://example.com",
      "language": "string",
      "timeZone": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes |  |
| `url` | string | yes |  |
| `language` | string | yes |  |
| `timeZone` | string | yes |  |
| `metadata` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jobId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `jobId` | string | DocMaker job identifier for the webpage PDF request |
| `status` | string | DocMaker job creation status |

## Native endpoint

Through the native DocMaker API, this operation is `POST /page_pdf` (base URL `https://api.v2.docmaker.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-webpage-pdf-with-locale-and-timezone-overrides.md) for the provider-specific parameters and requirements.

