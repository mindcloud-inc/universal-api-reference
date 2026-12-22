# Coresignal: Preview Base Companies By DSL

Previews base companies in Coresignal from an Elasticsearch DSL query.

```
POST https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/preview-base-companies-by-dsl/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coresignal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/preview-base-companies-by-dsl/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/preview-base-companies-by-dsl/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | object | yes | Elasticsearch DSL query object for Base Company preview. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_score": 1,
      "canonical_url": "https://example.com",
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
| `_score` | number |  |
| `canonical_url` | string |  |
| `headquarters_country_parsed` | string |  |
| `id` | number |  |
| `industry` | string |  |
| `name` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Coresignal API, this operation is `POST /company_base/search/es_dsl/preview` (base URL `https://api.coresignal.com/cdapi/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/preview-base-companies-by-dsl.md) for the provider-specific parameters and requirements.

