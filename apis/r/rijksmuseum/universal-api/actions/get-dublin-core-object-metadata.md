# Rijksmuseum: Get Dublin Core Object Metadata



```
POST https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/get-dublin-core-object-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rijksmuseum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/get-dublin-core-object-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "metadataObjectId": "200107928"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/get-dublin-core-object-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "metadataObjectId": "200107928"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `metadataObjectId` | string | yes | Numeric Rijksmuseum metadata object ID, such as 200107928 for The Night Watch. Default: `200107928`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@context": {},
      "@id": "string",
      "@type": "string",
      "creator": {},
      "date": "string",
      "description": "string",
      "identifier": "string",
      "relation": {},
      "rights": {},
      "subject": [
        {}
      ],
      "title": "string",
      "type": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@context` | object |  |
| `@id` | string |  |
| `@type` | string |  |
| `creator` | object |  |
| `date` | string |  |
| `description` | string |  |
| `identifier` | string |  |
| `relation` | object |  |
| `rights` | object |  |
| `subject` | array<object> |  |
| `title` | string |  |
| `type` | object |  |

## Native endpoint

Through the native Rijksmuseum API, this operation is `GET /{{metadataObjectId}}` (base URL `https://data.rijksmuseum.nl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-dublin-core-object-metadata.md) for the provider-specific parameters and requirements.

