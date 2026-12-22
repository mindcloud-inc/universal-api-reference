# DecisionVault: List Contacts for Matter

Retrieves contacts for a matter in DecisionVault.

```
POST https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/list-contacts-for-matter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DecisionVault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/list-contacts-for-matter/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "matterId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/list-contacts-for-matter/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "matterId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `matterId` | string | yes | The matter ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addresses": [
        {}
      ],
      "also_known_as": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "date_of_birth": "2026-05-07T12:00:00.000Z",
      "date_of_death": "2026-05-07T12:00:00.000Z",
      "email_addresses": [
        {}
      ],
      "first_name": "Ava",
      "for_matter": "string",
      "full_name": "Ava Chen",
      "gender_binary": "string",
      "id": "string",
      "is_client": true,
      "last_name": "Chen",
      "middle_name": "Ava Chen",
      "phone_numbers": [
        {}
      ],
      "preferred_name": "Ava Chen",
      "relationship": {},
      "suffix": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addresses` | array<object> |  |
| `also_known_as` | string |  |
| `created_at` | date |  |
| `date_of_birth` | date |  |
| `date_of_death` | date |  |
| `email_addresses` | array<object> |  |
| `first_name` | string |  |
| `for_matter` | string |  |
| `full_name` | string |  |
| `gender_binary` | string |  |
| `id` | string |  |
| `is_client` | boolean |  |
| `last_name` | string |  |
| `middle_name` | string |  |
| `phone_numbers` | array<object> |  |
| `preferred_name` | string |  |
| `relationship` | object |  |
| `suffix` | string |  |

## Native endpoint

Through the native DecisionVault API, this operation is `GET /matters/:matter_id/contacts` (base URL `https://api.decisionvault.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts-for-matter.md) for the provider-specific parameters and requirements.

