# Extruct AI: Find Similar Companies

Finds similar companies in Extruct AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/find-similar-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extruct AI `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/find-similar-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "company_identifier": "trustpayments.com"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/find-similar-companies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "company_identifier": "trustpayments.com"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `company_identifier` | string | yes | Reference company UUID or domain. Example: `trustpayments.com`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters` | string | no | JSON string of SearchFilters. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "facetCounts": [
        {}
      ],
      "referenceCompany": {},
      "request": {},
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `facetCounts` | array<object> |  |
| `referenceCompany` | object |  |
| `request` | object |  |
| `results` | array<object> |  |

## Native endpoint

Through the native Extruct AI API, this operation is `GET /v1/companies/:company_identifier/similar` (base URL `https://api.extruct.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/find-similar-companies.md) for the provider-specific parameters and requirements.

