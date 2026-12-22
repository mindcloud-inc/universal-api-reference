# Calibre: Update Integration

Updates an existing integration in Calibre.

```
POST https://connect.mindcloud.co/v2/universal/apps/calibre/actions/update-integration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calibre `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calibre/actions/update-integration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.site": "string",
    "variables.uuid": "string",
    "variables.provider": "string",
    "variables.event": "new_snapshot"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calibre/actions/update-integration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.site": "string",
      "variables.uuid": "string",
      "variables.provider": "string",
      "variables.event": "new_snapshot"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.site` | string | yes |  |
| `variables.uuid` | string | yes |  |
| `variables.provider` | string | yes |  |
| `variables.url` | string | no | Example: `https://example.com/webhook`. |
| `variables.event` | string<string> | yes | Default: `new_snapshot`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.secret` | string | no |  |
| `variables.isDisabled` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "updateIntegration": {
        "events": [
          "string"
        ],
        "isDisabled": true,
        "provider": "string",
        "secret": "string",
        "url": "https://example.com",
        "uuid": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `updateIntegration.events[]` | string |  |
| `updateIntegration.isDisabled` | boolean |  |
| `updateIntegration.provider` | string |  |
| `updateIntegration.secret` | string |  |
| `updateIntegration.url` | string |  |
| `updateIntegration.uuid` | string |  |

## Native endpoint

Through the native Calibre API, this operation is `POST /graphql` (base URL `https://api.calibreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-integration.md) for the provider-specific parameters and requirements.

