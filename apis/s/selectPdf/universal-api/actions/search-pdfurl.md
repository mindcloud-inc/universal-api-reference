# SelectPdf: Search PDF URL



```
POST https://connect.mindcloud.co/v2/universal/apps/selectPdf/actions/search-pdfurl/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SelectPdf `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/selectPdf/actions/search-pdfurl/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com",
    "searchText": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/selectPdf/actions/search-pdfurl/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com",
      "searchText": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | The public PDF URL to search. |
| `searchText` | string | yes | Text to search for inside the PDF. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "height": 1,
      "pageNumber": 1,
      "width": 1,
      "x": 1,
      "y": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `height` | number | Height of the matched text region. |
| `pageNumber` | number | Page number where the search match was found. |
| `width` | number | Width of the matched text region. |
| `x` | number | Horizontal coordinate of the search match. |
| `y` | number | Vertical coordinate of the search match. |

## Native endpoint

Through the native SelectPdf API, this operation is `POST /pdftotext/` (base URL `https://selectpdf.com/api2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-pdfurl.md) for the provider-specific parameters and requirements.

