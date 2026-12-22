# Freshdesk: Update Company

Updates an existing company in Freshdesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshdesk/actions/update-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshdesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshdesk/actions/update-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshdesk/actions/update-company/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | list<number> | yes | Freshdesk company ID. |
| `customFields` | object | no | Key-value pairs for custom company fields |
| `description` | string | no | Description of the company |
| `domains[]` | array<string> | no | Domains associated with the company |
| `name` | string | no | Name of the company |
| `note` | string | no | Specific note about the company |
| `healthScore` | string | no | Relationship strength with the company |
| `accountTier` | string | no | Business value classification tier |
| `renewalDate` | date | no | Contract or relationship renewal date |
| `industry` | string | no | Industry the company serves in |
| `lookupParameter` | string | no | Lookup field value for custom object linkage |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountTier": "string",
      "createdAt": "string",
      "description": "string",
      "domains": [
        "string"
      ],
      "id": 1,
      "industry": "string",
      "name": "Ava Chen",
      "note": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountTier` | string |  |
| `createdAt` | string |  |
| `description` | string |  |
| `domains` | array<string> |  |
| `id` | number |  |
| `industry` | string |  |
| `name` | string |  |
| `note` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Freshdesk API, this operation is `PUT /companies/:id` (base URL `https://{{credentials.subdomain}}.freshdesk.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-company.md) for the provider-specific parameters and requirements.

