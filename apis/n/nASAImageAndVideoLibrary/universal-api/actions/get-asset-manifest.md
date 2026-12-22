# NASA Image and Video Library: Get Asset Manifest

Retrieves an asset manifest from NASA Image and Video Library.

```
POST https://connect.mindcloud.co/v2/universal/apps/nASAImageAndVideoLibrary/actions/get-asset-manifest/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NASA Image and Video Library `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nASAImageAndVideoLibrary/actions/get-asset-manifest/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nasaId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nASAImageAndVideoLibrary/actions/get-asset-manifest/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "nasaId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `nasaId` | string | yes | The NASA media asset ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "collection": {
        "href": "string",
        "items": [
          {
            "href": "string"
          }
        ],
        "version": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `collection.href` | string | Canonical NASA URL for this asset manifest. |
| `collection.items` | array<object> | File and metadata resources available for the asset. |
| `collection.items[].href` | string | One downloadable file or metadata URL from the asset manifest. |
| `collection.version` | string | Collection+JSON version returned by NASA. |

## Native endpoint

Through the native NASA Image and Video Library API, this operation is `GET /asset/:nasa_id` (base URL `https://images-api.nasa.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-asset-manifest.md) for the provider-specific parameters and requirements.

