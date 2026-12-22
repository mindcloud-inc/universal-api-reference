# DecisionVault: List Financial Documents for Matter

Retrieves financial documents for a matter in DecisionVault.

```
POST https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/list-financial-documents-for-matter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DecisionVault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/list-financial-documents-for-matter/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/list-financial-documents-for-matter/run', {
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
| `uploadedSince` | date | no | Only include financial documents uploaded on or after this date. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "document_id": "string",
      "download_url": "https://example.com",
      "expires_in": 1,
      "filename": "Ava Chen",
      "fin_category": {},
      "fin_item": {},
      "size": 1,
      "uploaded_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `document_id` | string |  |
| `download_url` | string |  |
| `expires_in` | number |  |
| `filename` | string |  |
| `fin_category` | object |  |
| `fin_item` | object |  |
| `size` | number |  |
| `uploaded_at` | date |  |

## Native endpoint

Through the native DecisionVault API, this operation is `GET /matters/:matter_id/financial-documents` (base URL `https://api.decisionvault.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-financial-documents-for-matter.md) for the provider-specific parameters and requirements.

