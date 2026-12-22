# imgix: Get Source

Retrieves a source from imgix.

```
POST https://connect.mindcloud.co/v2/universal/apps/imgix/actions/get-source/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a imgix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imgix/actions/get-source/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sourceId": "69de49d580720625c04f9162"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imgix/actions/get-source/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sourceId": "69de49d580720625c04f9162"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sourceId` | string | yes | The imgix source_id. Default: `69de49d580720625c04f9162`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "attributes": {
          "deployment": {
            "type": "string"
          },
          "deploymentStatus": "string",
          "enabled": true,
          "name": "Ava Chen",
          "secureUrlToken": "https://example.com"
        },
        "id": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.attributes.deployment.type` | string |  |
| `data.attributes.deploymentStatus` | string |  |
| `data.attributes.enabled` | boolean |  |
| `data.attributes.name` | string |  |
| `data.attributes.secureUrlToken` | string |  |
| `data.id` | string |  |
| `data.type` | string |  |

## Native endpoint

Through the native imgix API, this operation is `GET sources/:sourceId` (base URL `https://api.imgix.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-source.md) for the provider-specific parameters and requirements.

