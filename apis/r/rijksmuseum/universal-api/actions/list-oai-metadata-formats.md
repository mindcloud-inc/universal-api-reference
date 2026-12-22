# Rijksmuseum: List OAI Metadata Formats



```
POST https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/list-oai-metadata-formats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rijksmuseum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/list-oai-metadata-formats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/list-oai-metadata-formats/run', {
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
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string | Raw OAI-PMH ListMetadataFormats XML response. |

## Native endpoint

Through the native Rijksmuseum API, this operation is `GET /oai` (base URL `https://data.rijksmuseum.nl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-oai-metadata-formats.md) for the provider-specific parameters and requirements.

