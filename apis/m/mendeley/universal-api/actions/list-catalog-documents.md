# Mendeley: List Catalog Documents



```
POST https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/list-catalog-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mendeley `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/list-catalog-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "doi": "10.1016/j.molcel.2009.09.013"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/list-catalog-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "doi": "10.1016/j.molcel.2009.09.013"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `doi` | string | yes | Digital Object Identifier. Example: `10.1016/j.molcel.2009.09.013`. |
| `view` | string | no | Includes core document fields plus additional fields. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authors": [
        {}
      ],
      "hasPdf": true,
      "id": "string",
      "identifiers": {},
      "link": "https://example.com",
      "source": "string",
      "title": "string",
      "type": "string",
      "year": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authors` | array<object> |  |
| `hasPdf` | boolean |  |
| `id` | string |  |
| `identifiers` | object |  |
| `link` | string |  |
| `source` | string |  |
| `title` | string |  |
| `type` | string |  |
| `year` | number |  |

## Native endpoint

Through the native Mendeley API, this operation is `GET /catalog` (base URL `https://api.mendeley.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-catalog-documents.md) for the provider-specific parameters and requirements.

