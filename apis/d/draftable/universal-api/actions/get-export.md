# Draftable: Get Export

Retrieves a comparison export job from Draftable.

```
POST https://connect.mindcloud.co/v2/universal/apps/draftable/actions/get-export/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Draftable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/draftable/actions/get-export/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/draftable/actions/get-export/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | The export identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comparison": "string",
      "errorMessage": "string",
      "failed": true,
      "identifier": "string",
      "includeCoverPage": true,
      "kind": "string",
      "ready": true,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comparison` | string |  |
| `errorMessage` | string |  |
| `failed` | boolean |  |
| `identifier` | string |  |
| `includeCoverPage` | boolean |  |
| `kind` | string |  |
| `ready` | boolean |  |
| `url` | string |  |

## Native endpoint

Through the native Draftable API, this operation is `GET /exports/{{identifier}}` (base URL `https://api.draftable.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-export.md) for the provider-specific parameters and requirements.

