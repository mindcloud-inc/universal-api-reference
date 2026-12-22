# DecisionVault: Get Matter

Retrieves a matter from DecisionVault by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/get-matter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DecisionVault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/get-matter/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/get-matter/run', {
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
      "client_may_edit": true,
      "client_type": "string",
      "close_date": "2026-05-07T12:00:00.000Z",
      "contact_main": {},
      "contact_main_marital_status": "string",
      "contact_main_status": "string",
      "contact_representative": {},
      "contact_spouse": {},
      "id": "string",
      "is_submitted": true,
      "name": "Ava Chen",
      "number_of_children": 1,
      "number_of_contacts": 1,
      "open_date": "2026-05-07T12:00:00.000Z",
      "questionnaire": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `client_may_edit` | boolean |  |
| `client_type` | string |  |
| `close_date` | date |  |
| `contact_main` | object |  |
| `contact_main_marital_status` | string |  |
| `contact_main_status` | string |  |
| `contact_representative` | object |  |
| `contact_spouse` | object |  |
| `id` | string |  |
| `is_submitted` | boolean |  |
| `name` | string |  |
| `number_of_children` | number |  |
| `number_of_contacts` | number |  |
| `open_date` | date |  |
| `questionnaire` | object |  |

## Native endpoint

Through the native DecisionVault API, this operation is `GET /matters/:matter_id` (base URL `https://api.decisionvault.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-matter.md) for the provider-specific parameters and requirements.

