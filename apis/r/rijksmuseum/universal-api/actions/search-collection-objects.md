# Rijksmuseum: Search Collection Objects



```
POST https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/search-collection-objects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rijksmuseum `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/search-collection-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/search-collection-objects/run', {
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
| `title` | string | no | Search for objects by title, such as Night Watch. |
| `creator` | string | no | Search for objects by creator name, such as Rembrandt van Rijn. |
| `objectNumber` | string | no | Search by Rijksmuseum object number. Supports wildcards, such as SK-C-5*. |
| `type` | string | no | Search by object type, such as painting. |
| `material` | string | no | Search by material, such as canvas or oil paint. |
| `technique` | string | no | Search by technique used to create the object. |
| `description` | string | no | Search keywords present in object descriptions. |
| `imageAvailable` | boolean | no | Filter objects by whether a digital reproduction is available. |
| `creationDate` | string | no | Search by year or wildcard period, such as 1642 or 16??. |
| `aboutActor` | string | no | Search for objects depicting or about a person or group by name. |
| `memberOfSetId` | string | no | Search for objects that are part of a Rijksmuseum set identifier URL. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageToken` | string | no | Token from the previous search response next.id URL for pagination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@context": "string",
      "id": "string",
      "next": {},
      "orderedItems": [
        {}
      ],
      "partOf": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@context` | string |  |
| `id` | string |  |
| `next` | object |  |
| `orderedItems` | array<object> |  |
| `partOf` | object |  |
| `type` | string |  |

## Native endpoint

Through the native Rijksmuseum API, this operation is `GET /search/collection` (base URL `https://data.rijksmuseum.nl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-collection-objects.md) for the provider-specific parameters and requirements.

