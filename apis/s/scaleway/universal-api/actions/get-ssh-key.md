# Scaleway: Get SSH Key

Retrieves an SSH key from Scaleway.

```
POST https://connect.mindcloud.co/v2/universal/apps/scaleway/actions/get-ssh-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scaleway `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scaleway/actions/get-ssh-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sshKeyId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scaleway/actions/get-ssh-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sshKeyId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sshKeyId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "disabled": true,
      "fingerprint": "string",
      "id": "string",
      "name": "Ava Chen",
      "organization_id": "string",
      "project_id": "string",
      "public_key": "string",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `disabled` | boolean |  |
| `fingerprint` | string |  |
| `id` | string |  |
| `name` | string |  |
| `organization_id` | string |  |
| `project_id` | string |  |
| `public_key` | string |  |
| `updated_at` | date |  |

## Native endpoint

Through the native Scaleway API, this operation is `GET /iam/v1alpha1/ssh-keys/:ssh_key_id` (base URL `https://api.scaleway.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ssh-key.md) for the provider-specific parameters and requirements.

