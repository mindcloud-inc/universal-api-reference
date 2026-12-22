# mittwald: List App Versions

Retrieves app versions from mittwald API.

```
POST https://connect.mindcloud.co/v2/universal/apps/mittwaldAPI/actions/list-app-versions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a mittwald `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mittwaldAPI/actions/list-app-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mittwaldAPI/actions/list-app-versions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | The app ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appId": "string",
      "externalVersion": "string",
      "id": "string",
      "internalVersion": "string",
      "recommended": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appId` | string |  |
| `externalVersion` | string |  |
| `id` | string |  |
| `internalVersion` | string |  |
| `recommended` | boolean |  |

## Native endpoint

Through the native mittwald API, this operation is `GET /v2/apps/:appId/versions` (base URL `https://api.mittwald.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-app-versions.md) for the provider-specific parameters and requirements.

