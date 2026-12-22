# Handelsregister AI: Get Company With AI Search

Retrieves a company using AI search in Handelsregister AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/get-company-with-ai-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Handelsregister AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/get-company-with-ai-search/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/get-company-with-ai-search/run', {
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
      "contact_data": {},
      "entity_id": "string",
      "industry_classification": {},
      "keywords": [
        "string"
      ],
      "legal_form": "string",
      "meta": {},
      "name": "Ava Chen",
      "products_and_services": [
        "string"
      ],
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
| `contact_data` | object |  |
| `entity_id` | string |  |
| `industry_classification` | object |  |
| `keywords` | array<string> |  |
| `legal_form` | string |  |
| `meta` | object |  |
| `name` | string |  |
| `products_and_services` | array<string> |  |
| `purpose` | string |  |
| `registration` | object |  |
| `registration_date` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Handelsregister AI API, this operation is `GET /fetch-organization` (base URL `https://handelsregister.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-with-ai-search.md) for the provider-specific parameters and requirements.

