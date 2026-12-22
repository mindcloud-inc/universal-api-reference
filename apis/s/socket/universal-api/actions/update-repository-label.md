# Socket: Update Repository Label

Updates an existing repository label in Socket.

```
POST https://connect.mindcloud.co/v2/universal/apps/socket/actions/update-repository-label/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socket `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socket/actions/update-repository-label/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "labelId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socket/actions/update-repository-label/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "labelId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `labelId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hasLicensePolicy": true,
      "hasSecurityPolicy": true,
      "id": "string",
      "name": "Ava Chen",
      "repositoryIds": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hasLicensePolicy` | boolean | Whether the label has a license policy |
| `hasSecurityPolicy` | boolean | Whether the label has a security policy |
| `id` | string | The ID of the label |
| `name` | string | The name of the label |
| `repositoryIds` | array<string> |  |

## Native endpoint

Through the native Socket API, this operation is `PUT /orgs/:org_slug/repos/labels/:label_id` (base URL `https://api.socket.dev/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-repository-label.md) for the provider-specific parameters and requirements.

