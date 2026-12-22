# Mendeley: Get Catalog Document



```
POST https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/get-catalog-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mendeley `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/get-catalog-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "eaede082-7d8b-3f0c-be3a-fb7be685fbe6"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/get-catalog-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "eaede082-7d8b-3f0c-be3a-fb7be685fbe6"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The catalog id (UUID). Example: `eaede082-7d8b-3f0c-be3a-fb7be685fbe6`. |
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
      "groupCount": 1,
      "hasPdf": true,
      "id": "string",
      "identifiers": {},
      "link": "https://example.com",
      "readerCount": 1,
      "readerCountByAcademicStatus": {},
      "readerCountByCountry": {},
      "readerCountBySubdiscipline": {},
      "readerCountBySubjectArea": {},
      "readerCountByUserRole": {},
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
| `groupCount` | number |  |
| `hasPdf` | boolean |  |
| `id` | string |  |
| `identifiers` | object |  |
| `link` | string |  |
| `readerCount` | number |  |
| `readerCountByAcademicStatus` | object |  |
| `readerCountByCountry` | object |  |
| `readerCountBySubdiscipline` | object |  |
| `readerCountBySubjectArea` | object |  |
| `readerCountByUserRole` | object |  |
| `source` | string |  |
| `title` | string |  |
| `type` | string |  |
| `year` | number |  |

## Native endpoint

Through the native Mendeley API, this operation is `GET /catalog/:id` (base URL `https://api.mendeley.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-catalog-document.md) for the provider-specific parameters and requirements.

