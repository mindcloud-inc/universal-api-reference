# Blueink: Retrieve Bundle Data

Retrieves field data for a Blueink bundle.

```
POST https://connect.mindcloud.co/v2/universal/apps/blueink/actions/retrieve-bundle-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Blueink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueink/actions/retrieve-bundle-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bundleSlug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blueink/actions/retrieve-bundle-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bundleSlug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bundleSlug` | string | yes | Bundle slug to retrieve field data for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "docKey": "string",
      "fieldKey": "string",
      "filledBy": "string",
      "kind": "string",
      "label": "string",
      "packetId": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `docKey` | string |  |
| `fieldKey` | string |  |
| `filledBy` | string |  |
| `kind` | string |  |
| `label` | string |  |
| `packetId` | string |  |
| `value` | string |  |

## Native endpoint

Through the native Blueink API, this operation is `GET /bundles/:bundleSlug/data/` (base URL `https://api.blueink.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-bundle-data.md) for the provider-specific parameters and requirements.

