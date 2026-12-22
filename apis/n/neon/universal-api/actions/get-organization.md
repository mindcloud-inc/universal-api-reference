# Neon: Retrieve organization details

Retrieves organization details from Neon.

```
POST https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Neon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "org_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neon/actions/get-organization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "org_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `org_id` | string | yes | Neon API parameter org_id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allow_hipaa_projects": true,
      "created_at": "2026-05-07T12:00:00.000Z",
      "handle": "string",
      "id": "string",
      "managed_by": "string",
      "name": "Ava Chen",
      "plan": "string",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allow_hipaa_projects` | boolean |  |
| `created_at` | date |  |
| `handle` | string |  |
| `id` | string |  |
| `managed_by` | string |  |
| `name` | string |  |
| `plan` | string |  |
| `updated_at` | date |  |

## Native endpoint

Through the native Neon API, this operation is `GET /organizations/:org_id` (base URL `https://console.neon.tech/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization.md) for the provider-specific parameters and requirements.

