# Coresignal: Collect Base Company By ID

Collects a base company from Coresignal by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/collect-base-company-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coresignal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/collect-base-company-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "95737800"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/collect-base-company-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "95737800"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | number | yes | Coresignal company identifier returned by preview or bulk search results. Example: `95737800`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canonical_url": "https://example.com",
      "employees_count": 1,
      "headquarters_country_parsed": "string",
      "id": 1,
      "industry": "string",
      "name": "Ava Chen",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canonical_url` | string |  |
| `employees_count` | number |  |
| `headquarters_country_parsed` | string |  |
| `id` | number |  |
| `industry` | string |  |
| `name` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Coresignal API, this operation is `GET /company_base/collect/:companyId` (base URL `https://api.coresignal.com/cdapi/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/collect-base-company-by-id.md) for the provider-specific parameters and requirements.

