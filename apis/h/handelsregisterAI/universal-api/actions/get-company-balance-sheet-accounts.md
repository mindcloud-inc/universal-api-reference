# Handelsregister AI: Get Company Balance Sheet Accounts

Retrieves company balance sheet accounts from Handelsregister AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/get-company-balance-sheet-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Handelsregister AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/get-company-balance-sheet-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "BMW AG"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/get-company-balance-sheet-accounts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "BMW AG"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Company name, registration number, or search query. Example: `BMW AG`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "balance_sheet_accounts": [
        {}
      ],
      "contact_data": {},
      "entity_id": "string",
      "legal_form": "string",
      "meta": {},
      "name": "Ava Chen",
      "purpose": "string",
      "registration": {},
      "registration_date": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `balance_sheet_accounts` | array<object> |  |
| `contact_data` | object |  |
| `entity_id` | string |  |
| `legal_form` | string |  |
| `meta` | object |  |
| `name` | string |  |
| `purpose` | string |  |
| `registration` | object |  |
| `registration_date` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Handelsregister AI API, this operation is `GET /fetch-organization` (base URL `https://handelsregister.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-balance-sheet-accounts.md) for the provider-specific parameters and requirements.

