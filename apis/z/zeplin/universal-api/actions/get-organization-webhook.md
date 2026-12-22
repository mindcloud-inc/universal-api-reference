# Zeplin: Get Organization Webhook

Retrieves an organization webhook from Zeplin.

```
POST https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/get-organization-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zeplin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/get-organization-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string",
    "webhookId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zeplin/actions/get-organization-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "string",
      "webhookId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | string | yes | Organization id |
| `webhookId` | string | yes | Webhook id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": 1,
      "created_by": {},
      "events": [
        "string"
      ],
      "id": "string",
      "name": "Ava Chen",
      "project_ids": [
        "string"
      ],
      "status": "string",
      "styleguide_ids": [
        "string"
      ],
      "updated": 1,
      "updated_by": {},
      "url": "https://example.com",
      "url_health": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | number |  |
| `created_by` | object |  |
| `events` | array<string> |  |
| `id` | string |  |
| `name` | string |  |
| `project_ids` | array<string> |  |
| `status` | string |  |
| `styleguide_ids` | array<string> |  |
| `updated` | number |  |
| `updated_by` | object |  |
| `url` | string |  |
| `url_health` | string |  |

## Native endpoint

Through the native Zeplin API, this operation is `GET /organizations/{organization_id}/webhooks/{webhook_id}` (base URL `https://api.zeplin.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-webhook.md) for the provider-specific parameters and requirements.

