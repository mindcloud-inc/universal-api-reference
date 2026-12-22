# Ziflow: Get Contact

Retrieves a contact from Ziflow by ID or email.

```
POST https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ziflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ziflow/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | Contact identifier (ID or email). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blocked": true,
      "company": "string",
      "email": "ava@example.com",
      "first_name": "Ava",
      "id": "string",
      "language": "string",
      "last_name": "Chen",
      "phone": "string",
      "proofing_defaults": {
        "comment": true,
        "decision": true,
        "manage": true,
        "notification": "string",
        "share": true,
        "view": true
      },
      "roles": [
        "string"
      ],
      "tenant": {
        "company_name": "Ava Chen",
        "subdomain": "string",
        "tenant_id": "string"
      },
      "timezone": "string",
      "type": "string",
      "verified": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blocked` | boolean |  |
| `company` | string |  |
| `email` | string |  |
| `first_name` | string |  |
| `id` | string |  |
| `language` | string |  |
| `last_name` | string |  |
| `phone` | string |  |
| `proofing_defaults.comment` | boolean |  |
| `proofing_defaults.decision` | boolean |  |
| `proofing_defaults.manage` | boolean |  |
| `proofing_defaults.notification` | string |  |
| `proofing_defaults.share` | boolean |  |
| `proofing_defaults.view` | boolean |  |
| `roles[]` | string |  |
| `tenant.company_name` | string |  |
| `tenant.subdomain` | string |  |
| `tenant.tenant_id` | string |  |
| `timezone` | string |  |
| `type` | string |  |
| `verified` | boolean |  |

## Native endpoint

Through the native Ziflow API, this operation is `GET /contacts/:identifier` (base URL `https://api.ziflow.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

