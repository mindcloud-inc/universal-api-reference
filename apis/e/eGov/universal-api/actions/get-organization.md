# e-Gov: Get Organization

Retrieves an organization from e-Gov.

```
POST https://connect.mindcloud.co/v2/universal/apps/eGov/actions/get-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a e-Gov `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGov/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "org_2000"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eGov/actions/get-organization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "org_2000"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Default: `org_2000`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `include_dataset_count` | boolean | no |  |
| `include_tags` | boolean | no |  |
| `include_groups` | boolean | no |  |
| `include_users` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approval_status": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "display_name": "Ava Chen",
      "extras": [
        {}
      ],
      "groups": [
        "string"
      ],
      "id": "string",
      "image_display_url": "https://example.com",
      "image_url": "https://example.com",
      "is_organization": true,
      "name": "Ava Chen",
      "num_followers": 1,
      "package_count": 1,
      "state": "string",
      "tags": [
        "string"
      ],
      "title": "string",
      "type": "string",
      "users": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approval_status` | string |  |
| `created` | date |  |
| `description` | string |  |
| `display_name` | string |  |
| `extras` | array<object> |  |
| `groups` | array<string> |  |
| `id` | string |  |
| `image_display_url` | string |  |
| `image_url` | string |  |
| `is_organization` | boolean |  |
| `name` | string |  |
| `num_followers` | number |  |
| `package_count` | number |  |
| `state` | string |  |
| `tags` | array<string> |  |
| `title` | string |  |
| `type` | string |  |
| `users` | array<object> |  |

## Native endpoint

Through the native e-Gov API, this operation is `GET /organization_show` (base URL `https://data.e-gov.go.jp/data/api/action`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization.md) for the provider-specific parameters and requirements.

