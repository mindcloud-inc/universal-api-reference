# Rijksmuseum: List Metadata Representations



```
POST https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/list-metadata-representations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rijksmuseum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/list-metadata-representations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/list-metadata-representations/run', {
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
      "profiles": [
        {}
      ],
      "resource": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `profiles` | array<object> |  |
| `resource` | string |  |

## Native endpoint

Through the native Rijksmuseum API, this operation is `GET /{{metadataObjectId}}` (base URL `https://data.rijksmuseum.nl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-metadata-representations.md) for the provider-specific parameters and requirements.

