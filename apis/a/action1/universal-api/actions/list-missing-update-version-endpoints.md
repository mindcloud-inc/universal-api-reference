# Action1: List Missing Update Version Endpoints

Retrieves endpoints missing a specific update version in Action1.

```
POST https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-missing-update-version-endpoints/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Action1 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-missing-update-version-endpoints/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "string",
    "packageId": "package-123",
    "versionId": "version-1"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-missing-update-version-endpoints/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": "string",
      "packageId": "package-123",
      "versionId": "version-1"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgId` | string | yes | Action1 organization ID. |
| `packageId` | string | yes | Missing update package ID. Example: `package-123`. |
| `versionId` | string | yes | Update version ID. Example: `version-1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "installed_version": "string",
      "name": "Ava Chen",
      "self": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `installed_version` | string |  |
| `name` | string |  |
| `self` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Action1 API, this operation is `GET /updates/:orgId/:packageId/versions/:versionId/endpoints` (base URL `https://app.action1.com/api/3.0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-missing-update-version-endpoints.md) for the provider-specific parameters and requirements.

