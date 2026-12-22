# Prospeo: Enrich Company by Search Result ID

Retrieves enriched company data from Prospeo by search result ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/enrich-company-by-search-result-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prospeo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/enrich-company-by-search-result-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data": {
      "company_website": "microsoft.com"
    }
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/enrich-company-by-search-result-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data": {"company_website":"microsoft.com"}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data` | object | yes | Company identifier payload from a Prospeo search or enriched company object. Default: `{"company_website":"microsoft.com"}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": {},
      "freeEnrichment": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | object |  |
| `freeEnrichment` | boolean |  |

## Native endpoint

Through the native Prospeo API, this operation is `POST /enrich-company` (base URL `https://api.prospeo.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enrich-company-by-search-result-id.md) for the provider-specific parameters and requirements.

