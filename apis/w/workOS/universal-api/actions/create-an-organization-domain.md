# WorkOS: Create an Organization Domain

Creates an organization domain in your WorkOS environment.

```
POST https://connect.mindcloud.co/v2/universal/apps/workOS/actions/create-an-organization-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WorkOS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workOS/actions/create-an-organization-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string",
    "organization_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workOS/actions/create-an-organization-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string",
      "organization_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | The domain to add to the organization. |
| `organization_id` | string | yes | The ID of the organization to add the domain to. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "domain": "string",
      "id": "string",
      "message": "string",
      "object": "string",
      "organization_id": "string",
      "state": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "verification_prefix": "string",
      "verification_strategy": "string",
      "verification_token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date | An ISO 8601 timestamp. |
| `domain` | string | Domain for the organization domain. |
| `id` | string | Unique identifier of the organization domain. |
| `message` | string | WorkOS response field message. |
| `object` | string | Distinguishes the organization domain object. |
| `organization_id` | string | ID of the parent Organization. |
| `state` | string | Verification state of the domain. |
| `updated_at` | date | An ISO 8601 timestamp. |
| `verification_prefix` | string | The prefix used in DNS verification. |
| `verification_strategy` | string | Strategy used to verify the domain. |
| `verification_token` | string | Validation token to be used in DNS TXT record. |

## Native endpoint

Through the native WorkOS API, this operation is `POST /organization_domains` (base URL `https://api.workos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-an-organization-domain.md) for the provider-specific parameters and requirements.

