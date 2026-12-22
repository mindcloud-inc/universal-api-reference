# Rat Genome Database: Search Pathways



```
POST https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/search-pathways/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rat Genome Database `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/search-pathways/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchString": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ratGenomeDatabase/actions/search-pathways/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searchString": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `searchString` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "hasAlteredPath": "string",
      "id": "string",
      "name": "Ava Chen",
      "objectList": [
        {}
      ],
      "pathwayCategories": [
        "string"
      ],
      "referenceList": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Pathway description. |
| `hasAlteredPath` | string | Whether an altered pathway is available. |
| `id` | string | Pathway accession identifier. |
| `name` | string | Pathway name. |
| `objectList` | array<object> | Related object list when available. |
| `pathwayCategories` | array<string> | Pathway category labels. |
| `referenceList` | array<object> | Reference list when available. |

## Native endpoint

Through the native Rat Genome Database API, this operation is `GET /pathways/diagrams/search/:searchString` (base URL `https://rest.rgd.mcw.edu/rgdws`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-pathways.md) for the provider-specific parameters and requirements.

