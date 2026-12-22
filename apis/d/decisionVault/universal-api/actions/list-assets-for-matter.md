# DecisionVault: List Assets for Matter

Retrieves assets for a matter in DecisionVault.

```
POST https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/list-assets-for-matter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DecisionVault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/list-assets-for-matter/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/list-assets-for-matter/run', {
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
      "additional_fields": [
        {}
      ],
      "beneficiaries": [
        {}
      ],
      "credit_label": "string",
      "credit_value": "string",
      "debit_label": "string",
      "debit_value": "string",
      "for_fin_category": "string",
      "for_matter": "string",
      "general_category": {},
      "id": "string",
      "identifier_label": "string",
      "identifier_value": "string",
      "net_value": "string",
      "owner_label": "string",
      "owner_value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additional_fields` | array<object> |  |
| `beneficiaries` | array<object> |  |
| `credit_label` | string |  |
| `credit_value` | string |  |
| `debit_label` | string |  |
| `debit_value` | string |  |
| `for_fin_category` | string |  |
| `for_matter` | string |  |
| `general_category` | object |  |
| `id` | string |  |
| `identifier_label` | string |  |
| `identifier_value` | string |  |
| `net_value` | string |  |
| `owner_label` | string |  |
| `owner_value` | string |  |

## Native endpoint

Through the native DecisionVault API, this operation is `GET /matters/:matter_id/assets` (base URL `https://api.decisionvault.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-assets-for-matter.md) for the provider-specific parameters and requirements.

