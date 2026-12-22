# Bitbucket: Get Workspace

Retrieves a workspace from Bitbucket.

```
POST https://connect.mindcloud.co/v2/universal/apps/bitbucket/actions/get-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bitbucket `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitbucket/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspace": "mindcloudbitbucket20260409"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bitbucket/actions/get-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspace": "mindcloudbitbucket20260409"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspace` | string | yes | Workspace slug, for example mindcloudbitbucket20260409. Default: `mindcloudbitbucket20260409`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "is_private": true,
      "name": "Ava Chen",
      "slug": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `is_private` | boolean |  |
| `name` | string |  |
| `slug` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Bitbucket API, this operation is `GET /workspaces/:workspace` (base URL `https://api.bitbucket.org/2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace.md) for the provider-specific parameters and requirements.

